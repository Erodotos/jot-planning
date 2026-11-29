# 0006: Store raw Markdown and render it only in the browser, sanitised

Status: Accepted (2026-11-29)

## Context
The editor needs a live preview as the user types, and rendered HTML must be sanitised so
notes cannot inject scripts. The spec fixes CommonMark plus GitHub tables, task lists,
strikethrough and autolinks, with raw HTML not rendered.

## Options
- A. API stores and returns raw Markdown only. The SPA renders preview and view with one
  function: markdown-it (`html: false`, linkify, task-lists plugin) then DOMPurify. One renderer;
  the API never handles HTML.
- B. API also returns sanitised HTML for viewing; the SPA renders only the preview. Server-side
  sanitising helps non-browser clients, but two renderers can disagree.

## Decision
A. Preview must run in the browser anyway, and one renderer means preview equals view.

## Consequences
- Every place that shows note content (view, public link in slice 2, search snippets in slice 7)
  uses the shared render function. Search highlighting must be designed with this in mind.
- SC-006 injection tests live in `jot-web`.
