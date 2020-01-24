# The thing is...

Here are some quick rules of thumb, before we jump into the more complex [front matter](#front-matter), and [markdown](#markdown) guides.

## Every thing is an island
- try not to include links between the things. Each thing should be able to stand alone as much as possible to facilitate reuse. Navigation between the current, previous, next and related things is handled automagically by the stuff in the [front matter](#front-matter).
- try not to refer to the current thing by it's number. Use the phrase "this thing" instead. If the number changes in one place, it must be updated in all places, and hence we try to keep it in the [front matter](#front-matter) only.
- try not to put generic ARDC engagement content (e.g., twitter, email addresses, etc) in the body of the thing (this kind of stuff goes in the layout). Any links to further help in a thing should be specific to that thing (e.g., link to a Community of Practice for that thing).

## Think long term
- always prefer doi's for links to resources where possible
- where linking to ARDC content, try to have a non-ARDC alternative alongside it. Consider especially content from enduring organisations. Use the wayback machine as a last resort.
- try to imagine this resource ageing. Don't say "imagine it's 2050"... because one day it will be

## Keep it fun

- Break it down for different audiences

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

# Markdown

After the [front matter](#front-matter), the document is in [markdown](https://en.wikipedia.org/wiki/Markdown) (or [kramdown](https://kramdown.gettalong.org/quickref.html) for [jekyll](https://jekyllrb.com/docs/) to be precise).

Markdown is a human readable way of styling documents. This markdown is converted into the nicer looking webpage version of our site.

## Conventions

Within this site there are some assumptions about the structure of the prose that makes up the thing.

1. Don't include a title, introduction or overview for the the thing. These go in the [front matter](#front-matter). 
2. Only use second level, or third level headings (i.e., lines starting with `##` or `###`)
3. Most things have three sections structured as follows:

```
## Getting started
### An optional expansion on getting started
... a whole lot of text
## Learn more
### An optional expansion on learning more
... a whole lot of text
## Challenge me
### A optional explanatory title on a challenging task or two
... a whole lot of text
```