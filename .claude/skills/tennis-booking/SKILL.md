---
name: tennis-booking
description: Run the tennis court booking routine for this repo (arm both accounts for the 06:00 WIB release, wait, report, retry hourly on site errors). Use for the scheduled booking run or a one-off or retry run for a given target date.
---

# Tennis booking run

Accounts: A books 06:00-07:00, B books 07:00-08:00, courts 372 and 373. Credentials come from the `BOOKER_COOKIE_A` / `BOOKER_COOKIE_B` environment variables. Never print them. Do not commit or push.

## 1. Arm (05:40 WIB)

```
cd /home/user/tennis-booker && git checkout -q main && git pull -q origin main; ./run.sh stop; rm -f booker-*.log a-*.html b-*.html .booker-*.pid; go build -o booker . && BOOKER_ONESHOT=1 ./run.sh start 2>&1 | sed -E 's/(_session=)[^; ]*/\1<redacted>/g'
```

Confirm both accounts log `armed` with fire_at today 06:00:00.000 WIB and target = today + 3. `SKIPPED ... already booked` is fine. A `/login` redirect means a dead cookie: say so at once (the user must refresh it in the environment settings).

## 2. Wait

Repeat as foreground Bash calls (timeout 600000) until both daemons exit (~06:00:30 WIB):

```
cd /home/user/tennis-booker && timeout 590 ./run.sh wait; date -u; ./run.sh status
```

A `no csrf-token meta` or HTTP 500 at 05:40 is often the site's loading page and usually clears by 06:00. Keep waiting; do not raise an alarm.

## 3. Report

One short line per account: court, date and time, or SKIPPED, or FAILED/UNVERIFIED with the reason. Never send `process_booking` twice for the same slot.

## 4. Retry on failure (hourly)

If an account ends FAILED with no booking request accepted (HTTP 500, loading page / no csrf, network errors), schedule `send_later` (60 minutes, initiation `human_request`) naming the target date, to run:

```
cd /home/user/tennis-booker && ./run.sh stop; rm -f .booker-*.pid booker-*.log a-*.html b-*.html; BOOKER_TARGET_DATE=<date> BOOKER_FIRE_AT=<UTC now + 2 min, RFC3339> BOOKER_ONESHOT=1 ./run.sh start
```

then `timeout 590 ./run.sh wait` and report as in step 3.

- Drop an account from later retries (prefix with `env -u BOOKER_COOKIE_A` or `env -u BOOKER_COOKIE_B`) once it is booked or SKIPPED, or once every court it tries redirects to `https://eliteclub.saraga.id` with no booking code (slot taken). A redirect on one court while the other still confirms is not "taken".
- Stop when no account is left, a login is dead, or the slot's start time has passed.
- Never auto-retry an UNVERIFIED result (the booking may have gone through): report it so the user can check.
- Do not try to get around the site's loading page or any bot check.
