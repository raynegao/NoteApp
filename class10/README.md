# Class 10 — Stored XSS lab

**Name:** Haitian Gao (2023903116)

**Date:** 1 December 2026

We used our local NotesApp at `http://localhost:8080` (HTTP mode). One note: since
Class 11 closed the CSRF flaw, every state-changing POST now has to carry the
session's CSRF token, so all the `curl` writes below first fetch `/teacher` and
send its token — the lab commands from the teacher's page work unchanged if you
add `--data-urlencode "csrf_token=$TOKEN"`.

The one idea of the hour: a browser does not just **show** a page — it **obeys**
it. Normally the template library is safe by default: it turns `<` into `&lt;`,
so a script tag is **displayed as text**, never run. Two templates switched that
safety off for the grade comment with `{% autoescape false %}`, so whatever a
teacher stored was handed to every reader's browser as **live code**. One
teacher writes it once; it runs for every student who opens the page, with the
attacker not even present. That is stored XSS, NotesApp flaw #10.

## 1. Break — a comment that is not a comment

Logged in as a teacher and saved a grade comment on note 1 (alice's note) —
except the "comment" is a script:

```text
comment=<script>alert('XSS by Eve')</script>
```

The server stored it and sent it back **unescaped**. Alice's dashboard page
literally contained:

```html
<script>alert('XSS by Eve')</script>
```

as live code inside the page (`grep -o "<script>.*</script>"` on her dashboard
returns it verbatim).

To prove it actually **runs** — not just appears in the HTML — we opened the
dashboard in a real browser logged in as `alice / alicepw`. The alert popped
immediately: the browser showed the dialog **"XSS by Eve"** before the page
could finish rendering (screenshot: `xss-alert-browser.png`; the automation
session also recorded `["alert" dialog with message "XSS by Eve"]` as blocking
the page). The teacher typed it once; it now executes in whoever opens that
note, with that reader's own session.

## 2. Fix — put the glass back

The bug is one flag in **two** templates, `web/templates/dashboard.html` and
`web/templates/teacher.html`. Both rendered the comment like this:

```html
<td>{% autoescape false %}{{ n.comment }}{% endautoescape %}</td>
```

The fix is **not** "ban the word script" — you can never list every dangerous
payload. It is to **stop turning off the safety**. Delete the
`autoescape false` wrapper and let the template escape by default:

```html
<td>{{ n.comment }}</td>
```

Then rebuild with `docker compose up -d --build`.

Why the attacker cannot just work around it: the value is escaped at render
time, on the way **out**. Whatever the stored bytes are — `<script>`, quotes,
angle brackets — the browser receives only inert text.

## 3. Closed — same input, no code

Re-saved the exact same `<script>alert('XSS by Eve')</script>` comment as the
teacher, then looked at alice's dashboard:

- `grep "<script>alert"` finds **nothing** — no live script tag in the page.
- The page now contains `&lt;script&gt;alert(&#39;XSS by Eve&#39;)&lt;/script&gt;`
  — escaped, shown as text, never run.

In the browser, opening the dashboard again showed **no alert**: the comment
cell displays the literal text `<script>alert('XSS by Eve')</script>` as
content of the table (screenshot: `xss-blocked-browser.png`).

## 4. Real comments still display right

A fix that mangles normal comments is not a fix. Saved a normal comment with
angle brackets and an ampersand:

```text
score < 10 on part 1 & 2, see me
```

Alice's dashboard shows it exactly as the teacher wrote it — sent as
`score &lt; 10 on part 1 &amp; 2, see me`, displayed as `score < 10 on part 1 &
2, see me`. Only code is neutralised; normal text survives untouched.

## 5. Tests

```text
Ran 40 tests in 1.515s — OK
```

The full suite (including the CSRF and HMAC tests) passes after the template
change.

## The deeper lesson — escape on the way out

Class 9 was injection on the way **in**: what you type becomes a command on the
server (SQL, the shell). This class is injection on the way **out**: what the
server stores becomes code in a victim's page. Same family, both directions:
**data stays data**. If rich text is genuinely needed (bold, links), do not
disable escaping — sanitise server-side with an allow-list (e.g. `bleach`) and
keep only safe tags.
