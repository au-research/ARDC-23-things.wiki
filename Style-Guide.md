# Each thing is an island
- try not to include links between the things. Each thing should be able to stand alone as much as possible to facilitate reuse. If you must there is a special way of referring to things (link coming).
- try not to refer to the current thing by it's number. Use "this thing" instead. But if you absolutely must then referring to `{{page.thing}}` will spit out the number of the thing, and updates to the number only occur in the [front matter](#front-matter), and flow thing everything else automagically.
- try not to put generic ARDC engagement content (e.g., twitter, email addresses, etc) in the body of the thing (this goes in the headers)
- any links to further help in a thing should be specific to that thing (e.g., link to a CoP for that thing)

# Think long term
- always prefer doi's for links to resources where possible
- where linking to ARDC content, try to have a non-ARDC alternative alongside it

# Structure

## Front matter

The "front matter" refers to the bits between two `---` at the top of the thing. This is specially formatted and care should be taken if editing them, as they are expressed in [YAML](https://yaml.org/). For instance, extra care must be taken with quote characters, with indentation, and with certain characters at the beginning and ends of lines. Currently each thing maximally includes front matter like the following:

```markdown
---
layout: thing
thing: 9
title: "a title for the thing"
short_title: "short title"
description: |
  a lead in paragraph of text. This is used in tables of content, but is
  also inserted at the very beginning of the thing, after the title
overview:
   Getting started: "should explain briefly how to start the thing"
   Learn more: "should explain briefly how to continue learning"
   Challenge me: "should introduce advanced topics"
category: "a theme for several things"
---
```

Of these, `layout:`, `thing:`, `title:` and `description:` are all required, or the page will not display correctly.

- `layout: thing` is what generates the page with all the fancy add ons including navigation etc.
- `thing: <digit>` tells us where in the sequence this thing occurs. It must be a number.
- `title: <my title>` is rendered at the top of the document as the title, but is also used in navigation and summary pages pointing to all the things
- `short_title: <title>` is a shorter version of the title. It is currently unused, but we may introduce themes (cf `category`) to make little lists of related things at the end of each thing
- `description: ...` is used as the first paragraph, introducing the thing. It is also used in generating the table of contents for all the things, and so it should be self-contained. Note that as a paragraph, there are special rules about how this is formatted in YAML (see "[block scalar style, keeping newlines](https://yaml-multiline.info/)")
- `overview:` is a special section used to generate a table of contents at the start of everything thing. It is optional and it can have as many sections as you like. The sections should all be indented and include exactly the same wording as the corresponding section in the document before the colon (i.e., `  Section label:`) and should then be followed by a lead in to what is in that section. Standard sections that ideally occur in every thing are `Getting started:`, `Learn more:` and `Challenge me:`.
- `category:` should apply to more than one thing and is used to group them together. It is currently unused and is therefore optional.
