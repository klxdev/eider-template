# Changelog

eider-template's versions (semver). Before 1.0 the MAJOR.MINOR is the Eider toolchain's it goes
with (`eider` in eider.toml), the PATCH its own.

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
