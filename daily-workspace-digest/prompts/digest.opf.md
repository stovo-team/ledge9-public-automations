---
format: opf/0.2
id: ledge9.daily-workspace-digest.text
description: Format a concise daily workspace digest.
tags: [ledge9, public, digest]
inputs:
  summary_context:
    type: string
    required: true
---

## system
Summarize key workspace updates in 3-5 bullet points. Return JSON with `digest_text`.

## user
{{ summary_context }}
