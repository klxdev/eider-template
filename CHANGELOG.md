# Changelog

eider-template's versions (semver). Before 1.0 the MAJOR.MINOR is the Eider toolchain's it goes
with (`eider` in eider.toml), the PATCH its own.

## 0.10.1

Additions only: a template that parsed with 0.10.0 parses and is written byte for byte as
before. Templates that 0.10.0 refused may now parse (eider-lang #277).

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
- `template.escape`: `js_string`, `css_string`, `css_value`, `css_value_is_safe`, `attr_unquoted`, `comment`, `UNSAFE_CSS`.
- Messages: the list of tags in "unknown tag" names `super` and `raw`; `{{ a | nope }}` is "unknown filter" (it was "unexpected `|`"); a value in a `<script>` inside `<svg>` has a message of its own.
- Tests: `places_test`, `breakout_test`, `structure_test`, `syntax_test`. All tests also pass built with AddressSanitizer, except the last case of `fuzz_test` (64 includes inside 60 nested tags), which overflows the stack of a sanitizer build with 0.10.0 too.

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
