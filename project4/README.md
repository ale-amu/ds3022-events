# Badge -> API

**Author:** Alessia Amuzu
**DS 3022 Data Project 4, Fall 2026**


## How to run

Start with a fresh clone and open 4 terminals in `ds3022-events` before you begin. You must also create a virtual environment and use `source .venv/bin/activate`  to activate your virtual environment as well.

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

In the work terminal (in `project4`):

```bash
python kit/doors.py normal          # 5 reader files
python kit/check_project.py         # every live check OK
cd access-events && pytest -q       # 14 passed
```

Browse the API at `http://127.0.0.1:8000`, for example `/files`.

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

1. **Keys.** I designed the keys in Session 1 before we were to utilize the code pack (commit `6dfae3e`), and soon after I realized the given design turned out to be the same. I focused on having each access pattern get its own partition key: P1 is one Query on `BLDG#<code>#<date>`, P2 is one Query on `USER#<user>` with `ScanIndexForward=False` and a `Limit`, and P3 is one GetItem on `EVENT#<event_id>`, so nothing needs a Scan. The cost of this is 3 writes per event instead of 1, which makes every read become one cheap Query or GetItem. Because the starting key (`event_key` + `access_time`) did not mention the building or user, P1 and P2 needed a Scan, and two swipes in the same second got the same `event_key`, leading to the second overwriting the first.
3. **Idempotency.** This is when two events are the same: they have the same `event_id` and `access_time`, because every key is built only from those fields, and this occurs in `model.items_for()`. A re-uploaded file and a reader retry both write the same 3 items onto the same keys, leading to overwriting instead of adding (C1: B02 count 17 → 17). Because an event repeated inside one file would break the batch, `batch_writer(overwrite_by_pkeys=["PK", "SK"])` keeps only the last copy.
4. **Data errors vs infrastructure errors.** Bad data (an event that would break R1 to R6, or a file that is not JSON) is recorded in `file_log` as `partial` or `rejected` and the function returns normally, because retrying can never fix bad data. An infrastructure problem (S3 or DynamoDB failing) is allowed to raise, so Lambda retries and the event can still be saved later. In my chaos round (C4) the table name was wrong, so each file failed 3 times and went to the dead-letter queue, and after the fix `redrive.py --go` saved all 17 events. Also, for bad data, in C3 a file with 6 bad events (A01-20) was logged as `partial` (10 stored, 6 rejected), and a file that is not JSON (B02-57) was logged as `rejected` after attempt 1, with no retry.4), and it was logged as `rejected` after 1 attempt, with no retry.
5. **Time.** I stored `access_time` in UTC so that "day D" and "after hours" would mean the same thing for every reader, despite whatever its time zone was. So, a swipe at `2026-11-16T00:30:00+01:00` woud be stored as `2026-11-15T23:30:00Z`, so it would go into the 15 November partition. Late events (C6) end up on the right day because the date in the P1 key comes from the event's `access_time`, not from when the file arrived.


## Chaos round

| Card | Prediction | What I did | Numbers before → after | Explanation |
|---|---|---|---|---|
| C1 Same file twice | Count unchanged, one row in `/files` for that file | Uploaded `B02-14/20261130T154535-305d.json`, then `doors.py again` | B02 count 17 → 17; `/files` 11 → 11 | Keys come from the event in `model.items_for()` (`access_time#event_id`), so the second write overwrote the same items. `file_log` is keyed by file name, so the row was replaced. |
| C4 Broken config, DLQ, redrive | 3 tries per file, then the events go to the dead-letter queue | `ACCESS_TABLE` → `"acess"`, 2 files, redrive, fixed, restarted, `redrive.py --go` | 3 errors per file, 2 files in DLQ → 0 in DLQ, 2 REPORTs ok | A missing table raises in the batch write in `on_file()`, so Lambda retries 3 times, then the DLQ keeps the events. After the fix, the redrive processed them and nothing was lost. |

![Lambda terminal during card C4](docs/c4-lambda.png)

## API

**P1, a building on one day, oldest first**
`GET /buildings/D04/access?date=2026-12-02`
```json
{"building_code": "D04", "date": "2026-12-02", "count": 18, "events": [{"event_id": "D04-66-20261202111302-97f4", "building_code": "D04", "building_door_id": "66", "user_identity": "nv1u", "access_time": "2026-12-02T11:13:02Z", "result": "granted"}, ...]}
```

**After hours (granted, 22:00 to 06:00 UTC)**
`GET /buildings/D04/after-hours?date=2026-12-02`
```json
{"building_code": "D04", "date": "2026-12-02", "count": 0, "events": []}
```

**P2, a user's latest accesses, newest first**
`GET /users/feo2e/access?limit=3`
```json
{"user_identity": "feo2e", "count": 3, "events": [{"event_id": "D04-31-20261202115411-5409", "building_code": "D04", "access_time": "2026-12-02T11:54:11Z", ...}, {"event_id": "I09-23-20261202115133-eece", "building_code": "I09", "access_time": "2026-12-02T11:51:33Z", ...}, {"event_id": "D04-31-20261202111558-187d", "building_code": "D04", "access_time": "2026-12-02T11:15:58Z", ...}]}
```

**P3, one event**
`GET /events/D04-31-20261202111352-81f4`
```json
{"event_id": "D04-31-20261202111352-81f4", "building_code": "D04", "building_door_id": "31", "user_identity": "gc7og", "access_time": "2026-12-02T11:13:52Z", "result": "granted"}
```

**Files, one row per file**
`GET /files`
```json
[{"file_key": "uploads/D04-31/20261202T121137-6690.json", "processed_at": "2026-12-02T12:11:37+00:00", "status": "ok", "valid": 11, "rejected": 0, "reasons": []}, ...]
```

## Tests

Tests are run through the `project4/access-events` folder using `pytest -q`. There are 14 tests to be run: seven are dependent on a rule (there exists R1 to R6, with two cases for R5), while there is also idempotency: which is when the same file occurs twice or an event is repeated inside one of the files, there is also a non JSON file being rejected without a retry, four of the five routes (P1 by building and day, after-hours, P2 newest first, P3 with a 404 for an unknown id) and HTTP 400 for a missing date. To prove these can fail, I commented out the two existing R3 lines in `chalicelib/validate.py`; `pytest -q` and by doing this saw an output of `1 failed, 13 passed` (the failing test was `test_rules[change2-R3]`, message `AttributeError: 'NoneType' object has no attribute 'startswith'`). This failed because door number `"7"` was accepted as valid and returned no reason. I found that after removing the `#`, all 14 tests passed again.

![check_project.py output](docs/check.png)

## Reflection

This project enabled me to realize that a pipeline does not always need a program running in a loop, unlike the Kafka consumer in Project 3, because in this project nothing runs until a file lands in the S3 bucket. Then the trigger calls `on_file()`, and the service handles the retries. This project also enabled me to learn how DynamoDB keys are designed around the questions I ask, which taught me about Query and GetItem, and the importance of idempotent keys, which make duplicates harmless. Moreover, I learned a good bit in the chaos round as well, which taught me how a broken setting does not lose data, even when failures raise and land in the dead-letter queue, and that fixes only work once the function is restarted. I would choose this event-driven style when work comes in separate bursts, Project 3's streaming style when data never stops and order matters, and Project 2's scheduled style when processing at set times is good enough.

## Acknowledgements

The code in `access-events/` (app.py, model.py, validate.py, tests) is from the course's code pack and the kit scripts in `kit/` are from the course. 

I used Claude AI as a tool to understand the code and break down topics when going through the lab, to make sure I understood it, and as a structuring agent to express and draft ideas when writing my responses. 

I checked the results by utilizing my terminal and browser information when running everything and going thorugh the project instructiosn. I also used `check_project.py` which showed me every live check OK, and `pytest` showed 14 passed.