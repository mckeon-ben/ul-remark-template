# ul-remark-template

A general-purpose [University of Limerick](https://www.ul.ie/)
[remark](https://github.com/gnab/remark) template, with maths typeset
by [MathJax](https://www.mathjax.org/). See the
[remark wiki](https://github.com/gnab/remark/wiki) for the syntax,
presenter mode and printing.

## Contents

```
ul-remark-template/
├── index.html            the slides
├── ul-style.css          fonts, UL palette and layout classes
├── assets/               UL logo and the wave graphic
└── figures/
    └── placeholder.svg   stand-in figure; replace with your own
```

## Usage

Copy the folder, open `index.html` in a browser, and replace the
`[bracketed placeholders]` in the Markdown. Each slide starts with a
comment saying what it is for. Delete or duplicate slides as needed.

remark, MathJax and the fonts load from the internet. To present
offline, download local copies and update the `<script>` tags at the
bottom of `index.html`.

## Classes

These are defined in `ul-style.css`, in addition to remark's own:

| Class | Effect |
| --- | --- |
| `.eyebrow[...]` | Small green label above a title |
| `.columns[ .col[...] .col[...] ]` | Two equal columns |
| `.figure[![alt](figures/name.svg)]` | Centered figure at 80% width |
| `.figure.figure-wide[...]` | Figure at full width (use inside columns) |
| `.center[...]`, `.large[...]`, `.small[...]` | Center, enlarge, shrink |
| `class: wave` | Wave graphic in the top right |
| `class: inverse` | Dark slide with the wave graphic |
| `class: inverse, title-slide` | Title slide with the UL logo |
