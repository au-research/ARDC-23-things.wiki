# Each thing is an island
- try not to include links between things. Each thing should be able to stand alone as much as possible to facilitate reuse
- try not to put generic ARDC engagement content (e.g., twitter, email addresses, etc) in the body of the thing (this goes in the headers)
- any links to further help in a thing should be specific to that thing (e.g., link to a CoP for that thing)

# Think long term
- always prefer doi's for links to resources where possible
- where linking to ARDC content, try to have a non-ARDC alternative alongside it

# Structure

## Front matter

The "front matter" refers to the bits between two --- at the top of the thing. These are special and care should be taken if editing them, as they are expressed in [YAML](https://yaml.org/). Currently each thing includes (\* marks optional content):

```markdown
---
layout: thing
thing: number
title: "a title for the thing"
short_title: "short title" *
description: |
  a lead in paragraph of text. This is used in tables of content, but is
  also inserted at the very beginning of the thing, after the title
overview:
   Getting started: "should explain briefly how to start the thing"
   Learn more: "should explain briefly how to continue learning"
   Challenge me: "should introduce advanced topics"
category: "a theme for several things"
```

By default, each thing should have a "Getting started", "Learn more" and "Challenge me" section.

