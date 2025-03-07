Pandoc can be used to generate content from Markdown (.md) to Powerpoint (and other formats)

The output can be styled by the use of a reference-doc

Standalone set up
=================

Usage: pandoc [input.md] -s -o [output.pptx] --reference-doc [template.pptx]

Example: pandoc questionnaires.md -s -o test-qs.pptx --reference-doc ../templates/ddi-reference.pptx