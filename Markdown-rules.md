- Avoid inline links on pages with many links, to make it pretty to read also from a text editor;
  the README.md file is an example, with a comment below (invisible once processed) as reference.

- Surround URLs in markdown with `<` and `>`: [GitHub flavored markdown][1] parser
  replaces the URL with a link without them, it's not standard, the standard is using `&gt;` and `&lt;`,
  which should work everywhere.

- Don't use too many nested list items,
  a H3 heading or greater for the first level helps to keep it more readable.
  It seems that if the indentation is not large enough (say 4 spaces instead 2),
  it gets ignored by some parsers.
  Anyway, using [EditorConfig][2] the indentation is 4 spaces also for markdown.

- When using code blocks (not inline, the multi line ones with 3 back ticks),
  keep one empty line before and after it, even if inside a list;
  some parsers could not parse the block correctly without the blank lines.
  Plus, don't move the block and/or the content on the right,
  but starting from the first column and add the language, if any, after the 3rd tick
  (`sh` for shell, `cpp`, `markdown`, `cmake` etc), to suggest the parser how to apply
  the syntax highlighting. See [here][2] as reference. 


[1]: https://github.github.com/gfm/
[2]: EditorConfig.md
[3]: docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-and-highlighting-code-blocks
