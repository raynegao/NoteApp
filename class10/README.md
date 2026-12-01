# Class 10 — Stored XSS lab

Haitian Gao (2023903116)

## Finding and fix

NotesApp stores a teacher's grade comment and later renders it on the student and
teacher pages. Both Jinja templates explicitly disabled HTML escaping for that
cell. This let the stored value change the structure of the page instead of
remaining comment text.

I restored Jinja's default escaping in `web/templates/dashboard.html` and
`web/templates/teacher.html`. Both cells now use `<td>{{ n.comment }}</td>`.

## Checks

I used `A&B; score < 15; effort > last week.` as a sample comment. I passed it
through the normal decryption and rendering path with a test fixture on each
route. Both `/dashboard` and `/teacher` returned HTTP 200. The HTML contained
`&amp;`, `&lt;`, and `&gt;` in the comment cell. When decoded as HTML text, the
cell matched the original comment. The teacher page still included its CSRF
field.

The initial finding comes from reading the two templates. The checks above use
plain text. I did not perform the browser script demonstration specified in the
lab.

[Teacher's Class 10 lab](https://kristenpire.github.io/epita-security-labs/class10/stored-xss/#what-you-hand-in)
