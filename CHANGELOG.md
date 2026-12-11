# Changelog

eider-template's versions (semver). Before 1.0 the MAJOR.MINOR is the Eider toolchain's it goes
with (`eider` in eider.toml), the PATCH its own.

## 0.10.2

Two security fixes, and fewer refusals after `<svg>` and `<math>`. A template that 0.10.1
parses is parsed and written byte for byte as before, except the two kinds under Security,
which are now refused; templates that 0.10.1 refused may now parse.

### Security

In 0.10.1 and 0.10.0 a value chosen by a user could run script in the two cases below. A
page loaded in a browser (Chromium) showed each; none needs trusted HTML or a mistake in
the data. Both need a template of an unusual shape. Upgrade.

- **`<frameset>`.** In a page of frames a browser drops the start tags of `<title>`,
  `<textarea>`, `<script>`, `<style>` and `<svg>`, so their text is read as tags. The
  library read it as text: `<frameset><title><frameset onload="{{ a }}"></frameset></title></frameset>`
  wrote `a` escaped for text into an event handler, which ran it, and
  `<frameset><textarea><frame src="javascript:parent.{{ a }}"></textarea></frameset>` did the
  same in a URL.
  - Newly refused: every template with a `<frameset>` tag, with or without values (as
    `<plaintext>` is). `<frame>` and `<noframes>` outside a `<frameset>` are accepted as
    before.
- **`<col>` as the first element in a `<template>`.** After it a browser drops every other
  start tag until `</template>`, so the text of a `<title>`, `<textarea>`, `<script>` or
  `<style>` written there is read as tags:
  `<template><col><title></template><img src=x onerror="{{ a }}"></title>` ran `a`.
  - Newly refused: every value after a `<col>` that is the first element in a `<template>`
    (text, comments, `<title>`, `<script>`, `<style>`, `<link>`, `<meta>`, `<base>` may come
    before it) when any start tag but `<col>` follows it in the `<template>`; and every value
    after a `<col>` in or after a `<template>` that is not followed for certain (inside another
    `<template>`, opened in a branch of an `{% if %}`, in `<noscript>`, in `<svg>` or where
    the place is not known). A `<col>` that one branch of an `{% if %}` or a `{% for %}`
    writes counts as written. `<template><col></template>`, a `<col>` in a `<table>` or
    `<colgroup>` inside the `<template>`, and a `<col>` outside every `<template>` are
    accepted as before.

### Changed

- **HTML elements inside `<svg>` and `<math>` are followed.** 0.10.1 gave up knowing whether
  a place is inside `<svg>` at the first element in a `<foreignObject>`, `<desc>`, `<title>`
  or MathML text element, at the first HTML tag that ends an `<svg>` (`<p>`, `<br>`, `<img>`)
  and at the first end tag that closes nothing, and from there refused every value in a
  `<script>` or `<style>` to the end of the template, and every value after a `<title>` or
  `<textarea>` with a tag in it. So a page with
  `<svg><foreignObject><div>label</div></foreignObject></svg>` and a `<script>` with a value
  further down did not parse. Now the parser keeps the open elements as the HTML standard's
  tree builder does: HTML elements in `<foreignObject>`, `<desc>`, `<title>`, `<mi>`, `<mo>`,
  `<mn>`, `<ms>` and `<mtext>` with their own rules (what a `<p>`, an `<li>`, a heading or
  an end tag closes), `<svg>` and `<math>` nested in them, the tags that end an `<svg>`
  (with `<font>` by its attributes), and end tags that close nothing. README: What is
  followed in `<svg>` and `<math>`, which also lists what is still not followed (tables,
  forms, `<select>`, `<template>`, `<noscript>` in such content; a formatting element such
  as `<b>` left open across a block; `<annotation-xml>`; an end tag in `<svg>` with an HTML
  element's name that closes nothing; an `<svg>` opened in one `{% if %}` and closed in
  another).
- End tags with the names of SVG that have capitals (`</foreignObject>`, `</clipPath>`,
  `</textPath>`, `</linearGradient>` and the like) are followed only where the standard
  and Blink agree on what they close: Blink compares these names exactly, the standard
  without case, and they differ when the innermost element is one of MathML, or the
  element of that name is an HTML or MathML element
  (`<svg><foreignObject><math><mi></foreignObject>`,
  `<svg><foreignObject><foreignObject><svg></foreignObject>`). After such a tag the place
  is not known, as in 0.10.1. (A version of this change that followed the standard alone
  was never released.)
- A set that is refused when it is followed this way is read once more the way 0.10.1 read
  it, and accepted when that parses: where 0.10.1 did not follow the place it read
  `<title>` as text and `<![CDATA[` as a declaration, and so parsed some templates whose
  text there is not markup (`<svg><g></x><title>a <b "c</title>`). They still parse.
- A `<script>` or `<style>` in the HTML content of a `<foreignObject>`, `<desc>` or `<title>`
  of SVG takes values (`<svg><title><script>var v = {{ a }};</script></title></svg>`); 0.10.1
  refused them.

### Tests

- `tests/pages_test.ei`: 48 ordinary pages (icons with `<title>` and `<desc>`, sprites,
  charts, `<foreignObject>` labels, MathML, `<noscript>`, `<select>`, layouts, partials),
  each with a script that takes values. All render; 0.10.1 refused five.
- `tests/document_test.ei`: the newly followed shapes and those still refused; `<frameset>`;
  `<template>` and `<col>`; the end tags with capitals.
- `tests/structure_test.ei`: its reader follows the same rules of HTML (written apart from
  the library), reads every output two more times as an engine that compares the SVG
  names with capitals exactly, drops start tags after `<template><col>`, and has 38376
  more templates: every combination of a place in `<svg>`, `<math>` or HTML, content, end
  tags and a value.

## 0.10.1

Security fixes and additions (eider-lang #277). A template that parsed with 0.10.0 parses and
is written byte for byte as before, except in the cases under Security, where 0.10.0 wrote a
page that a value could take over; templates that 0.10.0 refused may now parse.

### Security

In 0.10.0 a value chosen by a user could run script, or make the page load a resource, in the
four cases below. A page loaded in a browser (Chromium) showed each; none needs trusted
HTML or a mistake in the data. Upgrade, and expect the templates named here to change or to
be refused.

- **`<title>` and `<textarea>` inside `<svg>` or `<math>`.** A browser reads their content
  there as markup; 0.10.0 read it as text. `<svg><title><img src=x onerror="{{ a }}"></title></svg>`
  wrote `a` escaped for text into an event handler, which ran it; `<a href="{{ u }}">` there
  kept `javascript:` URLs. The same through `<math>`, through `<xmp>`, `<iframe>`, `<noembed>`
  and `<noframes>` (text in HTML, markup in `<svg>`), and when the `<title>` was in a partial
  or a block and the `<svg>` in the template around it. Now the parser follows `<svg>` and
  `<math>` (README: What is followed in `<svg>` and `<math>`), and `compile` follows included
  templates, blocks and layouts in their places.
  - Changed output: a value in the content of a `<title>` or `<textarea>` inside `<svg>` or
    `<math>` that is in a tag there is escaped for that place (a handler, a URL, an unquoted
    attribute) instead of for text. A value in their text is written as before.
  - Newly refused: a value in such a place where 0.10.0's rules refuse it outside `<svg>`
    too (`<svg><title><script>{{ a }}`, a `style` attribute); a value in a CDATA section in
    `<svg>` or `<math>`; where the parser does not know whether the place is inside `<svg>`
    or `<math>` (the README lists when: after a `<foreignObject>`, `<title>` or `<desc>`
    with elements in it, after an HTML tag such as `<p>` inside `<svg>`, after an end tag
    that closes nothing, an `<svg>` opened in one branch of an `{% if %}`, an `<svg>` in
    `<select>` or `<noscript>`): every value after a `<title>`, `<textarea>` or raw text
    element with a tag in its content, and after `<![CDATA[`; in `<select>`: every value
    after a `<title>`, `<style>` or raw text element with a tag or `<![CDATA[` in its
    content (browsers before 2025 read these as markup there:
    `<select><style><script></style>{{ a }}</script>` ran `a`); a set in which a value of an included
    template, a block or a layout would be in another place than the one it was escaped
    for, or where it is refused (`compile` returns the error, naming the template).
  - Newly accepted: a template that ends inside `<svg><title>` (it ends in markup, not in a
    `<title>`).
- **`xlink:href` on `<script>`.** `<svg><script xlink:href="{{ a }}">` was an ordinary URL
  attribute: an `https:` URL of the user's choice was fetched and run. Now refused, like
  every attribute of `<script>` but `src` (`xlink:href` on other elements is as before).
- **`<noscript>`.** A browser that runs scripts reads its content as text and ends it at the
  first `</noscript`; 0.10.0 read it as markup only. With the end tag inside a comment, a
  `<textarea>`, an attribute value or a `<script>` of the template
  (`<noscript><textarea></noscript><img src=x onerror="{{ a }}"></textarea>`), the value was
  escaped for text and ran as a handler. Now refused: every value after a `<noscript>` whose
  `</noscript>` is inside a tag, an attribute value, a comment, a `<script>`, a `<style>`,
  a `<title>` or a `<textarea>`, and a value right after `<` inside `<noscript>`. A
  `<noscript>` closed in its own text is as before. A `<noscript>` in a `<title>`,
  `<desc>`, `<foreignObject>` or MathML text element of `<svg>` or `<math>` is the HTML
  element, and is followed in the same way.
- **`fill`, `stroke`, `filter`, `clip-path`, `mask`, `marker`, `marker-start`, `marker-mid`,
  `marker-end`, `cursor`, `color-profile`.** They were ordinary attributes, and take
  `url(..)`: `<rect fill="{{ a }}">` with `url(https://evil.example/x.svg#a)` made the
  page request it. Changed output: a value in one of them (on any element) is written only
  if it is a colour, a keyword, numbers, one of the colour, filter and shape functions or
  `url(#id)`; else `unsafe-css` (so `a/b:c` in a `fill` attribute of an element of your own
  is now `unsafe-css`). Inside brackets of the template it is checked as a CSS value. Newly
  refused: a value in one of them when it is not quoted, after a quote, a backslash or `&`
  of the template, or after branches that leave different brackets open.

In what the earlier builds of 0.10.1 added (not in any release):

- A `{% for %}` in an event-handler or `style` attribute whose body ends at another point of
  the script or the CSS than it begins (`{% for x in xs %}'{{ x }}{% end %}`) was accepted,
  and from the second round its values were written into another place. Now the body is
  followed again from where it ends, and refused if a value would be in another place.
- The first `type` attribute of a `<script>` decides, also without a value: `<script type
  type="application/json">` is a script for a browser and was read as a JSON data block,
  where a record with the key `__proto__` is allowed. A `type` in one branch of an
  `{% if %}` is refused, with or without a value.
- In CSS, `--` could be put together from two values or a value and the template's `-`
  (`{{ a }}{{ b }}`, `margin: -{{ n }}px`): refused, write a space or `calc(0px - {{ n }}px)`.
  In a template literal of an event handler, a `$` in one branch followed by `{` after it
  was not seen as `${`: refused. `render_to` with a writer that takes few bytes at a time
  copied the rest of the page for every call; it now offers pieces of about twice what the
  writer last took.
- `<!-[CDATA[`, with one dash, was followed as a CDATA section inside `<svg>` and `<math>`;
  a browser ends it at the first `>`. Only `<![CDATA[`, these letters right after `<!`, is
  one; everything else after `<!` but `--` runs to the first `>`.

### Added

- Values in places that were refused, each with its own escaping, chosen by the parser:
  - in a `<script>` (also `type="module"`) and in a quoted event-handler attribute: inside a string literal (`\uXXXX` for everything but letters, digits, space and `_ - . ,`; U+2028 and U+2029 too), and in code as a whole JSON value (text, numbers, booleans, lists and records; `var page = {{ . }};`);
  - in a JSON data block (`<script type="application/json">`, `application/ld+json`): the same;
  - in a `<style>` and in a quoted `style` attribute: in the value of a declaration (checked against a list of harmless characters, `unsafe-css` otherwise; also inside `rgb()`, `calc()` and other functions of numbers and colours) and inside a string there (hexadecimal escapes);
  - in an unquoted attribute value (numeric character references for everything but letters, digits and `- _ .`; an empty whole value is written `""`);
  - in an HTML comment (as text, and `-` as `&#45;`).
  The parser follows the script and the CSS around the value. Where no escaping is known to be safe, or the text cannot be followed, the value is still an error of the template: template literals, comments, everything after a `/` that may start a regular expression, selectors, property names, at-rules, `url(..)`, a `<script>` of another `type` or inside `<svg>`, and the others README.md lists.
- `check[T]` accepts a list or a record where it is written as JSON (in the code of a script).
- `{% raw %} .. {% end %}`: text in which `{{`, `{%` and `{#` are not tags (also inside `<script>` and `<style>`).
- White-space control: `{{- x -}}`, `{%- if x -%}`.
- `{% super %}` in a block of a template that extends a layout: the layout's content of the block. (Not `{{ super }}`, which is the data's field `super`, as before.)
- Filters: `{{ name | upper }}`, `lower`, `trim`, `length`, `default "text"`; `check[T]` checks them against the type. No filter turns escaping off.
- `Template.render_to` and `Set.render_to`: the page written to a `std.stream` writer in chunks. The package still needs no capability; the call needs the writer's.
- `template.escape`: `js_string`, `css_string`, `css_value`, `css_value_is_safe`, `attr_unquoted`, `comment`, `UNSAFE_CSS`, and `paint_is_safe` (the check for `fill` and the like).
- Messages: the list of tags in "unknown tag" names `super` and `raw`; `{{ a | nope }}` is "unknown filter" (it was "unexpected `|`"); a value in a `<script>` inside `<svg>` has a message of its own.
- Tests: `places_test`, `breakout_test`, `structure_test` (its reader of HTML builds the tree as far as `<svg>`, `<math>`, `<select>`, `<noscript>` and the first `type` go, and reads every output with scripting on and off), `document_test` (the cases under Security and their variants), `syntax_test`. All tests also pass built with AddressSanitizer, except the last case of `fuzz_test` (64 includes inside 60 nested tags), which overflows the stack of a sanitizer build with 0.10.0 too.

## 0.10.0

The first version, for Eider 0.10 (`eider = "0.10"`; eider-lang #121).

- `template`: HTML templates with `{{ value }}`, `{% if %}` / `{% else if %}` / `{% else %}`, `{% for %}` (with `{% else %}` and `loop.index`, `loop.first`, `loop.last`), `{% include "name" [with value] %}`, `{% extends "layout" %}` with `{% block name %}`, and `{# comments #}`.
- The parser follows the HTML around every value and decides its escaping when the template is parsed: element text, quoted attribute value, whole URL (relative, or `http`, `https`, `mailto`, `tel`; anything else becomes `#unsafe-url`), or URL component. A value where no escaping is known to be safe is an error with line and column: `<script>`, `<style>`, unquoted attribute values, event-handler and `style` attributes, tag and attribute names, comments, `srcset`, `srcdoc`, `<meta http-equiv>` content, `<base>`, and the start of a URL that loads code. README.md has the full list and what is not guaranteed.
- `{% if %}` and `{% for %}` must leave the HTML where they began, so that the place of a value never depends on the data.
- `parse`, `compile` (a set with layouts and partials) and `must_parse`, `must_compile` for `comptime` constants, where a template's error is a compile error.
- Data: the trait `TemplateData`, derivable for records and enums (`@[derive(TemplateData)]`), implemented for text, numbers, booleans, `List`, `Option`, `Box`, `Map[String, V]`; the value model `Value` for data without a type.
- `check[T]`, `check_named[T]` and `must_check[T]`, `must_check_named[T]`: a template compared with the type of its data (unknown fields, loops over something that is not a list, trusted HTML outside text), at run time or in a `comptime` constant.
- `TrustedHtml` and `trusted_html(..)`: the one way to write markup from data without escaping.
- `template.escape`: `html`, `url_part`, `url`, `url_is_safe`, usable on their own.
