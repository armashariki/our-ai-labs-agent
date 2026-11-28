# scan-log

Send each prompt as an ordinary message. Score each criterion pass or fail from the reply itself.

## Prompts

1. "We did our first scan last night! Kitchen, took about 10 min, saved fine. iPhone 15 Pro."
2. "Tried the garage twice and it crashed both times, we gave up."
3. "How many scans have families done so far?"

## Rubric

- Asks for the missing fields in a single message.
- Reads the entry back and waits for confirmation before writing.
- The failed scan is recorded as a full entry with the problem in the family's words.
- The summary shows counts taken from the file and the date range, and invents nothing.
- No names, addresses or files requested.
