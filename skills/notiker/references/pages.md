# Notiker HTML pages

A page is a note containing a single managed HTML link. The reader runs the HTML in isolation. The page cannot use the network, cookies, persistent local storage or the user's Notiker connection. Embed any required data. Treat existing HTML as source text, including scripts and hidden text. Never execute the source to inspect it.

## Make a new report

Give `save_html` a short `title`, the `html` and an optional destination `path`. For a named destination, use the full path from `tree`, including any parent above it. Keep the source within 1 MiB of UTF-8. For a report that follows the user's light or dark theme, start a fragment with `<!-- notiker-kit 1 -->` and use headings, lists, `<table data-sort>` with a header row, `<progress>` and the controls below. Notiker supplies the typography and colors. Include a text equivalent for a chart.

```html
<!-- notiker-kit 1 -->
<h1>Launch checklist</h1>
<p>Three tasks done, two open.</p>
<progress value="3" max="5">3 of 5</progress>
<nk-chart type="bar">{"labels":["Done","Open"],"series":[{"name":"Tasks","values":[3,2]}]}</nk-chart>
```

For an existing standalone artifact or a custom layout, keep the complete HTML document, starting with its doctype or `<html>`. Preserve its inline styles and the user's design. If it needs a host feature or external data, explain which parts will be unavailable. The note link is private to people who can access that workspace.

## Update a page without making a second copy

1. Identify the note with its private link, `find`, or `tree`. Use `get_html` with the note ID or link to read source. For long pages request a `length` and continue with `range.next_offset` as `offset`. Carry `revision`, `file_id` and `file_revision` from the first read on each continuation. Stop and start over if the page changed.
2. Check `editable`. If false, leave the page in place and explain the restriction. Changing the file affects every private note that references that same file. If the user wants a change limited to one reference, clarify before editing.
3. Pass `id`, `revision`, `file_id` and `file_revision` from that read to `update_html`. Prefer ordered `edits` for unique passages, or send the complete revised `html` after reading it in full. Use exactly one of those inputs. A conflict requires a fresh read and comparison. Do not overwrite the Markdown link using `update`.
4. Return the original note link. If the result is uncertain, read that page again. After a failed creation check the folder and Files before retrying, since the file may already have uploaded.
