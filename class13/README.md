# Class 13 — Count the tries (brute force and rate limiting)

Haitian Gao (2023903116)

```
RATE LIMIT — NotesApp flaw #5 closed

Attack 1:  admin password found after 147 tries, in 4.6 seconds
Attack 2:  4 accounts opened with the one password "teach123"
Fix 1:     counter per account   -> guess.py answers: 200 x 5, 429 x 195
Fix 2:     counter per address   -> spray.py: FOUND 0 accounts
Proof:     real alice login                 -> 302 (expect: 302)
           alice, right password, blocked   -> 429 (expect: 429)
The price: Eve can still lock alice out — five wrong passwords keep the account
           blocked, so a fast attacker can deny alice the service. That is why
           the wait is one minute, not forever.
```

## What I found

The login answered every guess, as fast as it could. Two attacks worked on the
unfixed app, from my own machine, against my own NotesApp:

- **Brute force.** `guess.py` sent the 200-password list to `admin` one after
  another. The password was `admin123`, found after **147 tries in 4.6
  seconds** (Argon2 makes each check slower, but not slow enough).
  The app log had 146 `login failure username='admin'` lines from that run: it
  saw everything, wrote everything down, and did nothing.
- **Password spraying.** The class 12 backup leaked `prof.turing:teach123`.
  One password, tried on each of the 35 accounts: **4 accounts opened**
  (`prof.hopper`, `prof.knuth`, `prof.lovelace`, `prof.turing`) in 0.3 seconds,
  with at most one wrong try per account.

## The fix

In `web/app.py` I added an in-memory notebook of wrong tries. It keeps the time
of each wrong try, forgets tries older than 60 seconds, and blocks the login —
`429 Too Many Requests` — before the password is even checked when a limit is
reached:

- `MAX_TRIES = 5` per account: a brute-force run gets five wrong tries per
  minute, then the door stops answering. `guess.py` now reads `200 x 5,
  429 x 195` and does **not** find the password — try 147 was right, and the
  server never looked at it.
- `MAX_TRIES_IP = 20` per address: a sprayer who walks from door to door is
  stopped at the twenty-first door. `spray.py` now finds **0 accounts** (the
  teachers come after position 20 in the list).
- Why 20 and not 5: a whole school can sit behind one address; the per-address
  limit must be higher than the per-account limit.

The counters live in memory, so a restart forgets them. The wait is one
minute: slow is not stopped, a weak password is still weak — the counter makes
guessing slow and visible.

## Verification

| Check | Result |
| --- | --- |
| Real alice login, right password, after a restart | HTTP 302 |
| Eve sends 200 wrong passwords to alice | 5 x 200, then 195 x 429 |
| alice comes back with the right password | HTTP 429 — Eve locked her out |
| bob, right password, same moment | HTTP 302 — the counter is per key |
| Log during the attack | `login blocked username='alice'` |
| alice, right password, one minute later | HTTP 302 — the lock opens by itself |
| Existing unit tests | 40 passed |
