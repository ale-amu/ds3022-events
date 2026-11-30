# TODO: your project title

**Author:** TODO
**DS 3022 Data Project 4, Fall 2026**

> There is no interview for this project: this README is where you explain and defend your pipeline. Fill in the title, your name and every italic placeholder, then delete this note. Keep the headings: `kit/check_project.py` looks for them.

## How to run

_(replace: the exact commands, in order, from a fresh clone of your repository. A classmate will follow them on Thu 03 Dec without asking you. Include the virtual environment, the four terminals (emulator, `kit/stack.py create`, `kit/local_lambda.py`, `chalice local`), uploading files with `kit/doors.py`, the check and the tests:)_

```bash
cd project4
python kit/check_project.py
```

## Architecture

_(replace: a diagram (an image in docs/ or a text diagram) of reader files → bucket → trigger → `on_file` → your table(s) → routes, plus the error path (retries, dead-letter queue, redrive). Use your own names.)_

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
| C1 Same file twice | TODO | TODO | TODO | TODO |
| C4 Broken config, DLQ, redrive | TODO | TODO | TODO | TODO |
| TODO (C2, C3, C5 or C6) | TODO | TODO | TODO | TODO |

![Lambda terminal during card C4](docs/TODO.png)

## API

_(replace: one example call and a shortened response for each of the five routes, taken from your own running API.)_

## Tests

_(replace: how to run them, how many there are, what they cover (one line per test or group), and one test you made fail on purpose to prove it can fail.)_

![check_project.py output](docs/TODO.png)

## Reflection

_(replace: about 150 words, first person. What did you learn about event-driven and serverless systems that you did not know before Thu 19 Nov? Compare this pipeline with Project 2 or Project 3: when would you choose each style?)_

## Acknowledgements

_(replace: everyone who helped you and how (classmates, instructor, online sources), code you reused (for example from s3_lambda/ in this repository), and any AI assistance: what for, and how you checked the result. Write "None" if there is nothing to declare.)_
