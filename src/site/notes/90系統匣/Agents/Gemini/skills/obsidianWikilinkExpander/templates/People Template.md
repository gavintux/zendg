---
{"categories":["[[People]]"],"tags":[],"birthday":null,"org":[],"created":"2026-06-21T20:16:52.465+08:00","dg-publish":true,"permalink":"/90系統匣/Agents/Gemini/skills/obsidianWikilinkExpander/templates/People Template/","dgPassFrontmatter":true,"noteIcon":"","updated":"2026-11-28T10:52:48.250+08:00","dg-note-properties":{"categories":["[[Categories/People]]"],"tags":[],"birthday":null,"org":[],"created":{"{ date }":null}}}
---

## Meetings


```base
filters:
  and:
    - categories.contains(link("Meetings"))
    - '!file.name.contains("Template")'
properties:
  note.created:
    displayName: Date
  note.people:
    displayName: People
  note.type:
    displayName: Type
  file.name:
    displayName: Meeting
  note.org:
    displayName: Org
views:
  - type: table
    name: Person
    filters:
      and:
        - list(people).contains(this)
    order:
      - file.name
      - created
      - type
      - people
    sort:
      - property: created
        direction: ASC

```
