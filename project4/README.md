# TODO: Badge -> API

**Author:** Alessia Amuzu
**DS 3022 Data Project 4, Fall 2026**


## How to run

From a fresh clone. Every terminal opens in `ds3022-events` and needs `source .venv/bin/activate` first.

```bash
git clone https://github.com/ale-amu/ds3022-events.git
cd ds3022-events
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

| Terminal | Commands | Leave running? |
|---|---|---|
| 1 Emulator | `moto_server -p 9324` | Yes |
| 2 Work | `cd project4` then `python kit/stack.py create` | |
| 3 Lambda (after the stack) | `cd project4` then `python kit/local_lambda.py` | Yes |
| 4 API | `cd project4/access-events` then `chalice local --stage local --port 8000` | Yes |

Then in the work terminal (in `project4`):

```bash
python kit/doors.py normal          # 5 reader files
python kit/check_project.py         # every live check OK
cd access-events && pytest -q       # 14 passed
```

Browse the API at `http://127.0.0.1:8000`, for example `/files`.
```bash
cd project4
python kit/check_project.py
```

## Architecture

```
kit/doors.py ──► S3 bucket ds3022-access-events (uploads/<reader>/<file>.json)
                   │  ObjectCreated trigger, *.json only
                   ▼
                 Lambda on_file()  (app.py)
                   │  validate.split(): R1 to R6, times to UTC
                   ├──► DynamoDB access     3 items per valid event (BLDG#, USER#, EVENT#)
                   └──► DynamoDB file_log   1 row per file (ok / partial / rejected)
                                  │
                 Chalice API ◄────┘   /buildings/{code}/access, /buildings/{code}/after-hours,
                                      /users/{user}/access, /events/{event_id}, /files

Error path:  on_file() raises (e.g. table missing) ──► retried 3 times, ~10 s apart
             ──► SQS dead-letter queue access-file-dlq ──► kit/redrive.py --go after the fix
Bad data (rule broken, not JSON) is not an error: logged in file_log, no retry.
```
## Data model

One table, `access`, with a generic partition key `PK` and sort key `SK` (both strings). Each valid event is written as three items, one per access pattern.

| Pattern | Table | Partition key | Sort key | Operation |
|---|---|---|---|---|
| P1 building + day | access | `BLDG#<building_code>#<YYYY-MM-DD>` | `<access_time>#<event_id>` | Query, oldest first |
| P2 user, newest first | access | `USER#<user_identity>` | `<access_time>#<event_id>` | Query, ScanIndexForward=False, Limit |
| P3 one event | access | `EVENT#<event_id>` | `EVENT` | GetItem |

Example: the brief's event `A01-23-20261201081523-7f3a` (mst3k at A01 door 23, 2026-12-01T08:15:23Z, granted) becomes these keys. Each item also holds the six fields.

| Pattern | PK | SK |
|---|---|---|
| P1 | `BLDG#A01#2026-12-01` | `2026-12-01T08:15:23Z#A01-23-20261201081523-7f3a` |
| P2 | `USER#mst3k` | `2026-12-01T08:15:23Z#A01-23-20261201081523-7f3a` |
| P3 | `EVENT#A01-23-20261201081523-7f3a` | `EVENT` |

Session 1 design per model.py:
```
My design (one table, `access`, three items per event):
  P1  PK = BLDG#<building_code>#<YYYY-MM-DD>   SK = <access_time>#<event_id>   Query, oldest first
  P2  PK = USER#<user_identity>                SK = <access_time>#<event_id>   Query, ScanIndexForward=False, Limit
  P3  PK = EVENT#<event_id>                    SK = EVENT                      GetItem
```

## Design decisions

Answer each in 2-4 sentences, in your own words, with your own numbers.

1. **Keys.** _(replace: why these keys answer P1, P2 and P3 without a Scan. What does a write cost (how many items per event), and why is that worth it? Why was the starting key (event_key + access_time) not enough?)_
2. **Hot partitions.** _(replace: which partition gets the most writes at 08:30 on a Monday? What would you change if the university had 100 times more readers?)_
3. **Idempotency.** _(replace: what makes two events "the same"? What happens, item by item, on a re-uploaded file, a reader retry and an event repeated inside one file?)_
4. **Data errors vs infrastructure errors.** _(replace: which problems you record and return, which you let raise, and why. Give one example of each from your chaos round.)_
5. **Time.** _(replace: why you store UTC, what happens to an event at 00:30+01:00, and how late events (card C6) end up on the right day.)_
6. **Cost and limits.** _(replace: at 1 million events a day in files of 50 events, about how many Lambda invocations a month, and what they cost (use the AWS pricing page; cite it). How many DynamoDB writes does your design make, and what do they cost on demand? When would you stop using Lambda for this?)_

## Chaos round

| Card | Prediction | What I did | Numbers before → after | Explanation |
|---|---|---|---|---|
| C1 Same file twice | Count unchanged, one row in `/files` for that file | Uploaded `B02-14/20261130T154535-305d.json`, then `doors.py again` | B02 count 17 → 17; `/files` 11 → 11 | Keys come from the event (`access_time#event_id`), so the second write overwrote the same items. `file_log` is keyed by file name, so the row was replaced. |
| C4 Broken config, DLQ, redrive | 3 tries per file, then the events go to the dead-letter queue | `ACCESS_TABLE` → `"acess"`, 2 files, redrive, fixed, restarted, `redrive.py --go` | 3 errors per file, 2 files in DLQ → 0 in DLQ, 2 REPORTs ok | A missing table raises, so Lambda retries 3 times, then the DLQ keeps the events. After the fix, the redrive processed them and nothing was lost. |

![Lambda terminal during card C4](docs/c4-lambda.png)

## API

_(replace: one example call and a shortened response for each of the five routes, taken from your own running API.)_

## Tests

Tests are run through the `project4/access-events` folder using `pytest -q`. There are 14 tests to be run: seven are dependent on a rule (there exists R1 to R6, with two cases for R5), while there is also idempotency: which is when the same file occurs twice or an event is repeated inside one of the files, there is also a non JSON file being rejected without a retry, four of the five routes (P1 by building and day, after-hours, P2 newest first, P3 with a 404 for an unknown id) and HTTP 400 for a missing date. To prove these can fail, I commented out the two existing R3 lines in `chalicelib/validate.py`; `pytest -q` and by doing this saw an output of `1 failed, 13 passed`. This failed because door number `"7"` was accepted as valid and returned no reason. I found that after removing the `#`, all 14 tests passed again.

![check_project.py output](docs/check.png)

## Reflection

_(replace: about 150 words, first person. What did you learn about event-driven and serverless systems that you did not know before Thu 19 Nov? Compare this pipeline with Project 2 or Project 3: when would you choose each style?)_

## Acknowledgements

_(replace: everyone who helped you and how (classmates, instructor, online sources), code you reused (for example from s3_lambda/ in this repository), and any AI assistance: what for, and how you checked the result. Write "None" if there is nothing to declare.)_
