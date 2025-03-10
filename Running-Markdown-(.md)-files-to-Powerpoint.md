Pandoc can be used to generate content from Markdown (.md) to Powerpoint (and other formats)

The output can be styled by the use of a reference-doc

Standalone set up
=================

Usage: pandoc [input.md] -s -o [output.pptx] --reference-doc [template.pptx]

Example: pandoc questionnaires.md -s -o test-qs.pptx --reference-doc ../templates/ddi-reference.pptx

Powerpoint Standard Slides
==========================

When creating slides, the pptx writer chooses from a number of pre-defined layouts, based on the content of the slide:

**Title Slide**

- This layout is used for the initial slide, which is generated and filled from the metadata fields date, author, and title, if they are present.

**Section Header**

- This layout is used for what pandoc calls “title slides”, i.e. slides which start with a header which is above the slide level in the hierarchy.

**Two Content**

- This layout is used for two-column slides, i.e. slides containing a div with class columns which contains at least two divs with class column.

**Comparison**

- This layout is used instead of “Two Content” for any two-column slides in which at least one column contains text followed by non-text (e.g. an image or a table).

**Content with Caption**

- This layout is used for any non-two-column slides which contain text followed by non-text (e.g. an image or a table).

**Blank**

- This layout is used for any slides which only contain blank content, e.g. a slide containing only speaker notes, or a slide containing only a non-breaking space.

**Title and Content**

-  This layout is used for all slides which do not match the criteria for another layout.

These layouts are chosen from the default pptx reference doc included with pandoc, unless an alternative reference doc is specified using [--reference-doc](https://pandoc.org/MANUAL%202.html#option--reference-doc).