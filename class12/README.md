# Class 12 — Secrets, permissions and Docker

Haitian Gao (2023903116)

## What I found

The file named in the brief, `web/config.py`, is still present in commit
`9f1e9fe`. I counted six lines across three active files before the fix. Compose
had three literal secret settings, `app.py` had two fallbacks, and the
Dockerfile had one line that wrote a config copy. The credential values are
redacted.
The old web container ran as `root`. Its config copy was mode `0666`, its log was
`0777`, and it could see the backup, Docker socket and project mount.

## Changes

- Compose reads the database password, Flask session key and JWT key from the
  local `.env`. The three required names are listed without values in
  `.env.example`. The settings in `app.py` fail if an entry is missing.
- The image runs as `notesapp`. It owns the log directory (`0750`) and the log
  file (`0640`). The app source is still owned by root.
- I removed the image's config copy and backup, and the web service no longer
  mounts `/host` or the Docker socket.

## Verification

I tested the new image with a disposable PostgreSQL database loaded from the
class seed file. Over the Docker network, the old database password was refused
and the replacement worked. The container identified itself as `notesapp`.
The four removed paths were absent, and the app could still write to its log.

| Check | Result |
| --- | --- |
| Student signs in and opens their grades | HTTP 200 on the dashboard |
| Teacher saves a grade in the test database | HTTP 302, then the comment appears on both pages |
| Administrator pings the local loopback address | One reply, and the result is logged |
| Existing unit tests | 40 passed |

I then rotated all three runtime values on my local stack. The retired database
password was refused there too. `/healthz` returned HTTP 200 after the restart.
I compared a fingerprint of all rows in `users`, `classes`, `enrollments`, and
`notes` before and after the restart. All four matched.

[Teacher's Class 12 lab](https://kristenpire.github.io/epita-security-labs/class12/secrets-permissions-docker/#what-you-hand-in)
