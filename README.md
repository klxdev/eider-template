# eider-template

HTML templates for [Eider](https://github.com/klxdev/eider-lang) whose values are escaped for the place they appear in. Pure Eider; it needs no capability and has no dependencies beyond the toolchain's `core` and `std`.

- **Escaping is decided by the parser, not by the author.** The parser follows the HTML around every `{{ value }}` (which element, which attribute, inside which quotes) and picks the escaping when the template is parsed: element text, a quoted or unquoted attribute value, a whole URL (scheme allow-list), one part of a URL, a string or a whole value in a `<script>` or an event handler, a declaration's value or a string in a `<style>` or a `style` attribute, a comment.
- **A value where no escaping is known to be safe is an error of the template**, with its line and column: in a tag or attribute name, in a template literal or after a regular expression in a script, in a CSS selector or `url(..)`, and the others listed under [What is refused](#what-is-refused).
- **Checked before any data exists.** A template is parsed and checked as a whole, and `check[T]` compares it with the type of its data: a name the type does not have, a loop over something that is not a list. Both can run while the program is compiled (`comptime`), where an error stops the build.
- **One way around escaping, and it is in the data's type:** a value of type `template.TrustedHtml`, made by `template.trusted_html(..)`. Search a code base for `trusted` (any case) to find every use.

## A page

`views/hello.html`:

```html
<h1>{{ title }}</h1>
{% if note %}<p class="note">{{ note }}</p>{% end %}
<ul>
{% for link in links %}
  <li><a href="{{ link.url }}" title="{{ link.label }}">{{ loop.index }}. {{ link.label }}</a></li>
{% else %}
  <li>No links.</li>
{% end %}
</ul>
<a href="/search?q={{ title }}">Search for this title</a>
```

The program (`tests/readme_test.ei`, run by the tests):

```eider
import template

@[derive(TemplateData)]
type Link = { label: String, url: String }

@[derive(TemplateData)]
type Page = { title: String, note: Option[String], links: List[Link] }

// Parsed and compared with `Page` while the program is compiled: an error in the template,
// or a name `Page` does not have, stops the build with the template's line and column.
const PAGE: template.Template = comptime template.must_check[Page](template.must_parse(embed("views/hello.html")))

fn main() uses io {
    let links = List[
        Link(String.from("Eider & friends"), String.from("https://example.com/?a=1&b=2")),
        Link(String.from("<script>alert(1)</script>"), String.from("javascript:alert(1)")),
    ]
    let page = Page(String.from("Links <today>"), Some(String.from("2 > 1")), links)
    match PAGE.render(page) {
        Ok(html) => print(html)
        Err(e) => print(template.error_text(e))
    }
}
```

It prints (`tests/readme_test.out`):

```html
<h1>Links &lt;today&gt;</h1>
<p class="note">2 &gt; 1</p>
<ul>

  <li><a href="https://example.com/?a=1&amp;b=2" title="Eider &amp; friends">1. Eider &amp; friends</a></li>

  <li><a href="#unsafe-url" title="&lt;script&gt;alert(1)&lt;/script&gt;">2. &lt;script&gt;alert(1)&lt;/script&gt;</a></li>

</ul>
<a href="/search?q=Links%20%3Ctoday%3E">Search for this title</a>
```

The same value is written four ways: as text (`&lt;today&gt;`), in a quoted attribute, as a whole URL (the `javascript:` one is replaced by `#unsafe-url`), and as a part of a URL (`Links%20%3Ctoday%3E`).

With `{{ titel }}` in the file, the build stops:

```text
error[E0807]: comptime evaluation of `PAGE` failed: eider: runtime error: 1:5: `titel`: the data has no field `titel` here (template/template.ei:2529)
```

and with `<a href="javascript:find('{{ title }}')">` in its last line:

```text
error[E0807]: comptime evaluation of `PAGE` failed: eider: runtime error: 10:27: a value cannot follow this text in the URL attribute `href`: its scheme is not http, https, mailto or tel, or it has a space, a control character or a character reference before the scheme is settled (template/template.ei:2289)
```

## Compile time or run time

There is one parser, and it is ordinary Eider code. Where it runs is the caller's choice:

- **In a `comptime` constant** (`must_parse`, `must_compile`, `must_check`, `must_check_named`, with `embed("file")` for the text): the template is parsed and checked by the compiler, an error is a compile error, and the program holds the parsed template. Nothing is read from disk when the program runs. This is the form to prefer.
- **At run time** (`parse`, `compile`, `check`, `check_named`, which return a `Result`): for templates that are not known when the program is built. The checks are the same; run them at start-up.

Either way a template is rendered by walking its parsed form; no Eider code is generated from it. What that costs: the data is first converted to a `Value` tree (one allocation per record, list and string), and a field is found by comparing names. What it gives: the same checks and the same output in both forms, and templates that can come from a file.

Each use of a `comptime` constant builds a new copy of the parsed template (as for every structured constant). Read it once into a `let` when it is rendered many times.

## The template language

| Tag | Meaning |
|---|---|
| `{{ user.name }}` | The value of a field, escaped for where the tag is. `{{ . }}` is the data itself. `{{ "text" }}` is a string, escaped the same way (`{{ "{{" }}` writes two braces). |
| `{% if cond %} .. {% else if cond %} .. {% else %} .. {% end %}` | `cond` is `name`, `not name`, `name == "text"` or `name != "text"`. False: `false`, 0, empty text, an empty list, an absent `Option`. |
| `{% for item in items %} .. {% else %} .. {% end %}` | Once per element; the `{% else %}` part when the list is empty. Inside: `loop.index` (from 1), `loop.first`, `loop.last`. |
| `{% include "name" %}` | Another template of the set, given the data of the including template (not its loop items). |
| `{% include "name" with item %}` | The same, given `item` as its data. A template may include itself (a tree); 64 levels at most. |
| `{% extends "layout" %}` | First in a template: this template only replaces blocks of `layout`. Layouts can extend layouts. |
| `{% block name %} .. {% end %}` | In a layout: a part that a template extending it may replace; its content is the default. |
| `{% super %}` | In a block of a template that extends a layout: what the layout has in that block (`{% block title %}{{ title }} - {% super %}{% end %}`). Not inside `{% for %}` or a block within the block. |
| `{% raw %} .. {% end %}` | The text up to the next `{% end %}` as it is: `{{`, `{%` and `{#` in it are not tags. It is still the template's own HTML, and is followed as such. |
| `{{ name \| filter }}` | The value changed by a filter, then escaped for where the tag is. `upper`, `lower` (ASCII letters), `trim` (white space at both ends), `length` (of a list, or the characters of a text), `default "text"` (for an absent `Option` or empty text). Several can follow each other. |
| `{{- .. -}}`, `{%- .. -%}` | A `-` inside the opening leaves out the white space before the tag, one inside the closing the white space after it. |
| `{# .. #}` | A comment; nothing is written. |

A name is looked up first among the loop items (the innermost loop first), then as a field of the data. A field of an absent `Option` is absent too: it prints nothing.

The filters are those five. None of them turns escaping off, and `check[T]` knows them: `upper` on a list or on trusted HTML is an error before any data exists. There are no expressions, no arithmetic, no function calls and no way to set a variable. Compute in Eider and pass the result.

`{% super %}` is a tag of its own, not `{{ super }}`: that has always been the field `super` of the data, and still is.

White space that a `-` leaves out is not part of the template: `<input {%- if on %}checked{% end %}>` is the tag `<inputchecked>`, and is refused like one. A comment is not white-space control (`{#- note -#}` is a comment that begins and ends with `-`, as before).

## Data

A template reads a `template.Value`: `Null`, `Bool`, `Int`, `Float`, `Text`, `Trusted`, `Items` (a list) or `Record` (named fields). Any type with the trait `template.TemplateData` converts to one:

- `@[derive(TemplateData)]` on a record makes its fields the names the template uses; on an enum it makes the value the text of the variant's name (`{% if state == "Sold" %}`). A variant's payload is not visible.
- Implemented for `String`, `str`, `bool`, the integer and float types, `List[T]`, `Option[T]`, `Box[T]`, `Map[String, V]`, `template.TrustedHtml` and `template.Value` itself.

`check[T]` knows a derived type's fields. It does not know the keys of a `Map` or the content of a hand-built `Value`: names below those are only found missing when the template is rendered (`render` returns `Err`).

## API

```eider,ignore
// template
pub type Error = { template: String, line: u32, col: u32, msg: String }
pub fn error_text(e: Error) -> String                    // name:line:col: message

pub type Source = { name: String, text: String }
pub fn source(name: str, text: str) -> Source

pub fn parse(text: String) -> Result[Template, Error]    // one template
pub fn must_parse(text: str) -> Template                 // traps with the error's text: for comptime
pub fn compile(sources: List[Source]) -> Result[Set, Error]   // templates that include and extend each other
pub fn must_compile(sources: List[Source]) -> Set

pub fn check[T: TemplateData](t: Template) -> Result[(), Error]
pub fn check_named[T: TemplateData](set: Set, name: str) -> Result[(), Error]
pub fn must_check[T: TemplateData](t: Template) -> Template          // returns `t`; traps on an error
pub fn must_check_named[T: TemplateData](set: Set, name: str) -> Set // returns `set`; traps on an error

impl Template {
    fn render[T: TemplateData](self, data: T) -> Result[String, Error]
    fn render_to[T: TemplateData, W: stream.Writer](self, data: T, inout w: W) -> Result[(), Error] uses W.write
}
impl Set {
    fn render[T: TemplateData](self, name: str, data: T) -> Result[String, Error]
    fn render_to[T: TemplateData, W: stream.Writer](self, name: str, data: T, inout w: W) -> Result[(), Error] uses W.write
    fn names(self) -> List[String]
}

pub type TrustedHtml = { html: String }
pub fn trusted_html(html: String) -> TrustedHtml
pub type Value = | Null | Bool(b: bool) | Int(n: i64) | Float(x: f64) | Text(s: String) | Trusted(html: String) | Items(items: List[Value]) | Record(fields: List[Field])
pub type Field = { name: String, value: Value }
pub trait TemplateData { fn value(self) -> Value; fn probe(path: List[String], at: usize) -> Kind }

// template.escape: the escapers, usable on their own
pub fn html(s: String) -> String                 // text and quoted attribute values
pub fn url_part(s: String) -> String             // one URL component, percent-encoded
pub fn url(s: String) -> Option[String]          // a whole URL; None unless relative or http, https, mailto, tel
pub fn url_is_safe(s: List[u8]) -> bool
pub const UNSAFE_URL: str = "#unsafe-url"
pub fn js_string(s: String) -> String            // the content of a script or JSON string literal
pub fn css_string(s: String) -> String           // the content of a CSS string
pub fn css_value(s: String) -> Option[String]    // a CSS value outside a string: itself, or None
pub fn css_value_is_safe(s: List[u8]) -> bool
pub fn paint_is_safe(s: List[u8]) -> bool        // a value of `fill`, `stroke`, `filter`, ..: no `url(..)` but `url(#id)`
pub const UNSAFE_CSS: str = "unsafe-css"
pub fn attr_unquoted(s: String) -> String        // an unquoted attribute value (`""` when empty)
pub fn comment(s: String) -> String              // text inside an HTML comment
```

`render_to` writes the page to a `std.stream` writer about 4 KB at a time instead of building one `String`. It does not flush the writer. Unlike `render`, an error (data that does not fit, or the writer's own) can come after part of the page was written, so run `check` first and treat an `Err` as a broken response. It needs the capabilities of the writer's `write` (`io` for the writers of `std.stream`); the package itself still needs no grant.

A set at run time, a layout, trusted HTML and a hand-built value (`tests/readme_runtime_test.ei`):

```eider
import template

@[derive(TemplateData)]
type Article = { title: String, author: String, body: template.TrustedHtml }

fn show(r: Result[String, template.Error]) uses io {
    match r {
        Ok(html) => print(html)
        Err(e) => print(template.error_text(e))
    }
}

fn main() uses io {
    // A set parsed at run time: a layout, a page that fills its blocks, a partial.
    let sources = List[
        template.source("layout", r#"<title>{% block title %}Blog{% end %}</title><main>{% block main %}{% end %}</main>"#),
        template.source("article", r#"{% extends "layout" %}{% block title %}{{ title }}{% end %}{% block main %}<h1>{{ title }}</h1>{% include "byline" %}{{ body }}{% end %}"#),
        template.source("byline", r#"<p class="by">by <a href="/authors/{{ author }}">{{ author }}</a></p>"#),
    ]
    let set = match template.compile(sources) {
        Ok(s) => s
        Err(e) => {
            print(template.error_text(e))
            return
        }
    }
    // The same check `comptime` can do, at start-up.
    match template.check_named[Article](set, "article") {
        Ok(_) => print("article fits Article")
        Err(e) => print(template.error_text(e))
    }
    // `body` was made by a Markdown renderer the program trusts; everything else is escaped.
    let body = template.trusted_html(String.from("<p>Hello, <em>world</em>.</p>"))
    show(set.render("article", Article(String.from("Tea & <cake>"), String.from("Ada L/1"), body)))

    // A template is refused when a value would land where no escaping is known to be safe.
    match template.parse(String.from("<p>Hi</p>\n<script>var user = `{{{{ name }}}}`;</script>")) {
        Ok(_) => print("parsed")
        Err(e) => print(template.error_text(e))
    }

    // Data without a type: a Value built by hand. It cannot be checked before it exists.
    let t = template.parse(String.from(r#"<b>{{ name }}</b>: {% for n in scores %}{{ n }} {% end %}"#)).unwrap()
    let data = template.Record(List[
        template.Field(String.from("name"), template.Text(String.from("<Ada>"))),
        template.Field(String.from("scores"), template.Items(List[template.Int(3), template.Int(5)])),
    ])
    show(t.render(data))
}
```

```text
article fits Article
<title>Tea &amp; &lt;cake&gt;</title><main><h1>Tea &amp; &lt;cake&gt;</h1><p class="by">by <a href="/authors/Ada%20L%2F1">Ada L/1</a></p><p>Hello, <em>world</em>.</p></main>
2:21: a value in a template literal (backquotes) of a script cannot be made safe: use a quoted string and `+`
<b>&lt;Ada&gt;</b>: 3 5
```

In Eider source, write a template in a raw string (`r#"..."#`): in an ordinary string literal `{` starts an interpolation, so `{{` must be written `{{{{`. A raw string cannot span lines; longer templates belong in files (`embed`).

## What a value becomes

| Where the tag is | What is written |
|---|---|
| Element text, and the content of `<title>` and `<textarea>` in HTML | The value with `& < > " '` and the backquote as character references. (Inside `<svg>` and `<math>` the content of `<title>` and `<textarea>` is markup, for a browser and for this parser: a value there is escaped for its place in that markup.) |
| A quoted attribute value (`title="{{ x }}"`, `value='{{ x }}'`) | The same. |
| The start of a URL attribute (`href="{{ x }}"`, `src`, `action`, `formaction`, `poster`, `cite`, `xlink:href` and a few old ones) | The value, if it is relative or its scheme is `http`, `https`, `mailto` or `tel`; else `#unsafe-url`. Leading and trailing spaces and control bytes are removed; a control byte before the scheme is settled, or any other text before the first `:`, makes it unsafe. Bytes outside RFC 3986's reserved and unreserved sets are percent-encoded, then the attribute escaping is applied. |
| Later in a URL attribute (`href="/users/{{ id }}?tab={{ tab }}"`) | The value percent-encoded as one component: everything but `A-Z a-z 0-9 - . _ ~`. A `/` in the value becomes `%2F`. |
| An unquoted attribute value (`title={{ x }}`, `class=item-{{ x }}`) | The value with every ASCII character but letters, digits and `- _ .` as a numeric character reference (`&#32;`), so that it holds no white space, quote, `=`, `<` or `>`. A value that is the whole attribute value and is empty is written `""`; after such a value must come white space or `>`. A whole unquoted URL (`href={{ x }}`) is first checked as in a quoted one. |
| In a string of a `<script>` (`var a = "{{ x }}"`, `'..'`), also of a `type="module"` and of a JSON data block (`application/json`, `application/ld+json`) | The value with every ASCII character but letters, digits, space and `_ - . ,` as `\uXXXX`, and U+2028 and U+2029 as `\u2028`, `\u2029`: no quote, backslash, line end, `<`, `>`, `&` or `/` of its own, so it ends neither the string nor the `<script>`. |
| In the code of a `<script>` (`var a = {{ x }};`) | The value as JSON: text as a string literal written as above, numbers, `true`, `false`, `null` (an absent `Option`, a float that is not finite) with a space on each side, a list as an array, a record as an object. So `var page = {{ . }};` hands the whole data to the script. A record with a key `__proto__` is an error of `render` in a script (not in a JSON data block). |
| In a quoted event-handler attribute (`onclick="go('{{ x }}', {{ n }})"`) | The same two, then the attribute escaping. |
| In the value of a declaration in a `<style>` or a quoted `style` attribute (`color: {{ c }}`, `width: {{ w }}px`, `rgb({{ r }}, 0, 0)`) | The value itself if it holds only letters, digits, space, `# % . , - + _` and characters outside ASCII, and no `--`; else `unsafe-css`. Such a value cannot end the declaration, call a function, name a URL or start a comment. |
| In a string there (`content: "{{ x }}"`, `font-family: '{{ x }}'`) | The value with every ASCII character but letters, digits and space as a hexadecimal escape (`\27 `). |
| A quoted attribute that can name a resource in SVG: `fill`, `stroke`, `filter`, `clip-path`, `mask`, `marker`, `marker-start`, `marker-mid`, `marker-end`, `cursor`, `color-profile` (on any element) | The value itself if it is made of letters, digits, space, `# % . , - + _ /`, characters outside ASCII, calls of `rgb`, `rgba`, `hsl`, `hsla`, `hwb`, `lab`, `lch`, `oklab`, `oklch`, `color`, `calc`, `min`, `max`, `clamp`, the filter functions (`blur`, `brightness`, `contrast`, `drop-shadow`, `grayscale`, `hue-rotate`, `invert`, `opacity`, `saturate`, `sepia`) and the shapes (`inset`, `circle`, `ellipse`, `polygon`), and `url(#id)`, a reference into the same document; else `unsafe-css`. So `red`, `#fa0`, `rgb(0 0 0 / 50%)` and `url(#grad)` pass, and `url(https://..)`, `url(file.svg#a)`, a quote or a backslash do not. Inside brackets of the template (`fill="url(#grad-{{ id }})"`, `fill="rgb({{ r }}, 0, 0)"`) the value is checked as a CSS value (above). |
| In an HTML comment (`<!-- {{ x }} -->`) | As in text, and `-` as `&#45;`. A comment has no character references, so that is what a reader of the source sees; the value cannot end the comment. |
| A `TrustedHtml` value, in text | The value as it is. Anywhere else it is an error (of `check`, or of `render`). |

Numbers and booleans print as Eider prints them (`12`, `-3`, `0.25`, `true`).

The rules for scripts and styles are the ones Go's `html/template` uses (a value in a script is JSON, in a string it is `\u`-escaped including `<`, `>`, `&` and the line separators; a CSS value is checked against a list of harmless characters and replaced when it fails; an unquoted attribute value has its white space and quotes as character references), made stricter in two ways: fewer characters are left as they are, and where Go guesses (a `/` that is a division or the start of a regular expression) this parser refuses the values that follow.

## What is refused

A template with a value in one of these places does not parse. The error says which place and why.

- In a `<script>` or an event-handler attribute (every attribute whose name starts with `on`):
  - in a template literal (backquotes), in a comment, right after a backslash or a `/`;
  - anywhere after a `/` that starts no comment: it is a division or the start of a regular expression, and telling which needs a parser of the whole language. Set the value in a variable earlier in the script, or in a `<script>` of its own before this one;
  - anywhere after `${` in a template literal, a string that is not closed on its line, `-->` or `<!--` in code (they start comments in a script), a `#` in code (a hashbang line, private names);
  - in a `<script>`: right after `<`; after `&` followed by a letter or `#` in code; when its `type` is anything but none, `module`, a JavaScript type without parameters, `application/json` or `application/ld+json` (so `importmap`, `speculationrules` and templates of other engines are refused), or is set by a `{% if %}` or holds a character reference. The first `type` attribute of the tag decides, as in a browser, also when it has no value (`<script type type="application/json">` is a script); inside `<svg>` or `<math>`, or where the place may be inside them (see [What is followed in `<svg>` and `<math>`](#what-is-followed-in-svg-and-math)), where a browser reads the content as markup;
  - in an event handler: after any `&` (the browser decodes character references before it reads the script: write `'` rather than `&#39;`), and when the attribute is not quoted.
- In a `<style>` or a `style` attribute:
  - anywhere but in the value of a declaration, after its `:` and inside a block: not in a selector, a property name, an at-rule (`@import`, `@media (..)`), a comment;
  - in `url(..)`, in any function but `rgb`, `rgba`, `hsl`, `hsla`, `hwb`, `lab`, `lch`, `oklab`, `oklch`, `calc`, `min`, `max`, `clamp`, `minmax`, `repeat`, `cubic-bezier`, `steps`, `translate`, `translateX`, `translateY`, `translateZ`, `translate3d`, `scale`, `scaleX`, `scaleY`, `rotate`, `rotateX`, `rotateY`, `rotateZ`, `skew`, `skewX`, `skewY`, `matrix` and `perspective`, in `[..]`, and in a string inside any function or bracket (there a string can be a URL);
  - where a value would be part of a function's name (`{{ f }}(1)`), and before a `{` (a value in a nested selector);
  - right after a `-`, right before one, and right after another value (`margin: -{{ n }}px`, `{{ a }}{{ b }}`): together they could spell `--`. Put a space between them, or the sign in the value;
  - in the properties `behavior`, `-ms-behavior`, `-moz-binding`, and in a declaration or selector with a backslash escape outside a string;
  - anywhere after an unbalanced bracket or brace, a string that is not closed on its line, a quote inside an unquoted `url(`; in a `<style>` with a `type` other than `text/css`, or inside `<svg>` or `<math>` or where the place may be inside them; in a `style` attribute after any `&`, and when the attribute is not quoted.
- `{% if %}`, `{% for %}`, `{% include %}` and `{% block %}` inside `<script>` and `<style>` (only `{{ }}`, `{% raw %}` and `{# #}` are read there), and every template tag in `<xmp>`, `<iframe>`, `<noembed>` and `<noframes>` content. In an event-handler or `style` attribute they are allowed, but after branches that leave the script or the CSS at different points no value is accepted, and the body of a `{% for %}` is read again from where it ends, as its second round is written: a loop whose body opens a string, a bracket or `url(` and does not close it is refused when a value in it would then be in another place (`{% for x in xs %}'{{ x }}{% end %}`).
- In an unquoted attribute value: text or a second value after a value that is the whole attribute value (`title={{ x }}y`: quote it); a URL after other text (`href=/u/{{ x }}`); every attribute that is refused or restricted when quoted (`src` of a script, `content` of `<meta>`, event handlers, `style`, `fill` and the other attributes that can name a resource in SVG).
- In `fill`, `stroke` and the other attributes that can name a resource in SVG: a value after a quote, a backslash or `&` of the template, and after branches that leave different brackets open.
- An attribute name, a tag name.
- `srcset`, `imagesrcset`, `srcdoc`, `ping`, `xmlns`, and attributes with a namespace prefix other than `xlink:href`, `xlink:title` and `xml:lang`.
- In an HTML comment: right after `<!--`, or after a `-` or `!` (an empty value there would decide where the comment ends). `<!DOCTYPE ..>`, `<? .. ?>`.
- Every attribute of `<base>`, `<param>`, `<applet>` and the SVG animation elements (`<animate>`, `<set>`, `<animateTransform>`, `<animateMotion>`); every attribute of `<script>` but `src` (so also `href` and `xlink:href`, which name the script of an SVG `<script>`); every attribute of `<meta>` but `content`, and `content` too when the `<meta>` has `http-equiv`; `rel` and `as` of `<link>`; `sandbox`, `allow` and `csp` of `<iframe>`; `type` of `<object>` and `<embed>`.
- URLs that load code or a document (`src` of anything but `img`, `audio`, `video`, `source`, `track`, `input` and SVG `image`; `href` of `<link>`; `data`, `codebase`, `manifest`, `classid`, `archive`, `code`): a value cannot start them. The text before the value must be a path on the same site (`/js/{{ name }}.js`, `css/{{ theme }}.css`) or `https://host/`.
- In a URL attribute: a value after text that does not settle the scheme (`href="java{{ x }}"`), after a scheme that is not allowed (`href="javascript:go({{ x }})"`), after text with a space, a control byte or a character reference before the scheme; two values in a row at the start; text other than `/`, `?` or `#` right after a value at the start (`href="{{ x }}:8080/"`).
- A value right after `<` in a `<title>` or `<textarea>`.
- In and after `<svg>` and `<math>`, where the same text is read in another way (see [What is followed in `<svg>` and `<math>`](#what-is-followed-in-svg-and-math)): a value in a `<script>` or `<style>` there; a value in a CDATA section; every value after a `<title>`, `<textarea>`, `<script>`, `<style>`, `<xmp>`, `<iframe>`, `<noembed>` or `<noframes>` whose content holds something a browser would read as a tag, when the parser does not know whether the element is inside `<svg>` or `<math>`; every value after a `<![CDATA[` in such a place.
- In `<select>`: every value after a `<title>`, `<style>`, `<xmp>`, `<iframe>`, `<noembed>` or `<noframes>` with a tag or `<![CDATA[` in its content, a value in a `<style>`, and an `<svg>` or `<math>` is not followed there (browsers before 2025 drop these tags inside `<select>` and read their content as markup; newer ones keep them).
- After a `<noscript>` whose `</noscript>` is written inside a tag, an attribute value, a comment, a `<script>`, a `<style>`, a `<title>` or a `<textarea>`: every value to the end of the template. A browser that runs scripts reads the content of `<noscript>` as text and ends the element at the first `</noscript`; one that does not reads it as markup and ends it later; after that the two read the page differently. Also a value right after `<` inside `<noscript>`. A `<noscript>` that is closed in its own text, the ordinary case, is read the same way by both, and values in it and after it are accepted as before. (Directly in `<svg>` or `<math>`, `<noscript>` is an element like `<g>`, with markup in it for every browser; in a `<title>`, `<desc>`, `<foreignObject>` or MathML text element there it is the HTML element again, and this rule holds.)
- `<plaintext>`, and `<!--` inside a `<script>` (both change where an element ends in ways the parser does not follow).
- `<frameset>`, with or without values in the template: in a page of frames a browser drops the `<title>`, `<textarea>`, `<script>`, `<style>` and `<svg>` tags and reads their text as tags (`<frameset><title><frameset onload="..">` runs the handler). `<frame>` and `<noframes>` outside a `<frameset>` do nothing of the kind and are accepted.
- After a `<col>` that is the first element in a `<template>` (text, comments and `<title>`, `<script>`, `<style>`, `<link>`, `<meta>` and `<base>` may come before it), followed by any start tag but `<col>`: every value to the end of the template. There a browser drops every start tag until `</template>`, so the text of a `<title>` or `<script>` after the `<col>` is read as tags. The same after a `<col>` in or after a `<template>` that is not followed for certain: one inside another `<template>`, opened in a branch of an `{% if %}`, or in `<noscript>`, `<svg>` or a place that is not known. A `<col>` that only one branch of an `{% if %}` writes, or a `{% for %}`, counts as written. A `<col>` in a `<table>` or `<colgroup>` inside the `<template>` is not such a first element, and `<template><col></template>` alone is accepted.
- `{% if %}` and `{% for %}` that do not leave the HTML where they began: a branch that opens a tag, a quote, a comment or a script without closing it. Inside a tag a branch may add whole attributes (`<input {% if on %}checked{% end %}>`), and after it must come white space or `>`. The two branches of an `{% if %}..{% else %}` may end in a place other than where they began if both end in the same place. `{% include %}` and `{% block %}` are only allowed in text (and in `<title>`, `<textarea>`); every template and every block must begin and end in text.
- A quote, `<` or `=` where an attribute name should be (a missing or unbalanced quote).

The template's own text is trusted: a literal `<script>`, `onclick="go()"` or `href="javascript:void(0)"` is written as it is.

### What is followed in `<svg>` and `<math>`

Inside `<svg>` and `<math>` a browser reads some text differently: `<title>`, `<textarea>`, `<style>`, `<xmp>`, `<iframe>`, `<noembed>` and `<noframes>` hold markup, not text; `<script>` holds text in which character references are decoded; `<![CDATA[ .. ]]>` is text (only these nine characters start one; `<![cdata[`, `<!-[CDATA[` and everything else after `<!` but `--` is a declaration that ends at the first `>`, there and in HTML). The parser therefore keeps the open elements from an `<svg>` or `<math>` tag to its end tag, and knows three kinds of place:

- **HTML**: outside every `<svg>` and `<math>`. Everything is read as this README says elsewhere.
- **Inside `<svg>` or `<math>`**: a value in the content of a `<title>` or `<textarea>` is escaped for its place in the markup there (`<svg><title><a href="{{ u }}">` is a URL); a value in a `<script>` or `<style>` is refused; a value in a CDATA section is refused; `<xmp>` and the like are elements like any other. Values in text and in attributes are escaped as in HTML, where the two do not differ.
- **Not known**: where the outcome depends on something the parser does not keep (below). From there to the end of the template: values in text, in attribute values and in URLs are accepted (they are written the same and are harmless under both readings); a value in a `<script>` or `<style>` is refused; after a `<title>`, `<textarea>`, `<script>`, `<style>` or raw text element whose content holds `<` and a letter, `/`, `!` or `?`, and after `<![CDATA[`, no value is accepted. The place does not become known again in the same template: put the `<svg>` in a partial of its own, or the `<script>` before it.

Between the outermost `<svg>` or `<math>` tag and its end the parser keeps the open elements as the standard's tree builder does, and follows these of its rules (since 0.10.2; 0.10.1 gave up at the first three):

- **HTML inside `<svg>` and `<math>`.** In `<foreignObject>`, `<desc>` and `<title>` of SVG, and in `<mi>`, `<mo>`, `<mn>`, `<ms>` and `<mtext>` of MathML (but for `<mglyph>` and `<malignmark>` there), a start tag is an HTML element, and so is everything inside that element: a `<script>`, `<style>`, `<title>` or `<textarea>` there holds text as anywhere in HTML, and values in them are accepted. `<svg><foreignObject><div>{{ a }}</div></foreignObject></svg><script>var v = {{ a }};</script>` parses. The HTML elements have their own rules, which are followed: a `<p>` ends before a block (`<div>`, `<ul>`, a heading, another `<p>` and the like), unless a `<foreignObject>` or the like lies between; `<li>`, `<dd>` and `<dt>` end the one before; a heading ends a heading; an end tag closes its element and those open in it, and none when its element is not open or an element such as `<div>` or `<foreignObject>` is in the way (`<svg><foreignObject><p></foreignObject>`: the `<foreignObject>` stays open). An `<svg>` or `<math>` inside is followed in turn.
- **Tags that end the `<svg>`.** `<p>`, `<div>`, `<b>`, `<br>`, `<img>`, `<span>`, `<table>`, the headings and lists and the other start tags the standard lists, `<font>` with a `color`, `face` or `size` attribute, and the end tags `</p>` and `</br>`: the elements of `<svg>` or `<math>` end, back to the nearest element whose content is HTML (the whole `<svg>` when there is none), and the tag is read as HTML. `<svg><text>a<br>b</text></svg>`: from the `<br>` on the place is HTML, and the two end tags close nothing.
- **End tags.** In `<svg>` and `<math>` an end tag closes the innermost open element of its name (names compared without case) and those inside it, across `<foreignObject>` and the like when no HTML element is open in between. One that matches nothing that is open closes nothing, when its name is not an HTML element's and no element of that name was opened earlier in the template outside the `<svg>` (`<svg><path></path></g></svg>`). The names of SVG that are written with capitals (`foreignObject`, `clipPath`, `textPath`, `linearGradient` and the other 33) are a case of their own: the standard compares them without case, one browser engine (Blink) exactly, and they differ when elements of SVG, MathML and HTML are mixed. Such an end tag is followed where both agree: the innermost element is one of SVG and the element it closes is too (the ordinary `<foreignObject><div>..</div></foreignObject>`), or neither is.

The place is not known:

- after a tag in such HTML content whose rules depend on more of the page than is kept: `<table>` and its parts, `<form>`, `<button>`, `<select>`, `<option>`, `<optgroup>`, `<template>`, `<noscript>`, `<object>`, `<applet>`, `<marquee>`, the ruby elements, `<html>`, `<body>`, `<head>`, `<frameset>`, and their end tags;
- after a formatting element (`<a>`, `<b>`, `<big>`, `<code>`, `<em>`, `<font>`, `<i>`, `<nobr>`, `<s>`, `<small>`, `<strike>`, `<strong>`, `<tt>`, `<u>`) inside `<svg>` or `<math>` is closed by anything but its own end tag (`<p><b>x<p>`: a browser opens the `<b>` again in the second paragraph), after its end tag when a block is open in it (`<b><div></b>`), an `<a>` inside an `<a>` with a block between them, a `<nobr>` in a `<nobr>`;
- after any element but `<svg>` in `<annotation-xml>` (whether its content is HTML depends on its `encoding`);
- after an end tag with one of the SVG names with capitals where the two ways of comparing differ: `</foreignObject>` with an element of MathML innermost (`<svg><foreignObject><math><mi></foreignObject>`), with an HTML or MathML element of that name to close from inside an `<svg>` (`<svg><foreignObject><foreignObject><svg></foreignObject>`: the inner `<foreignObject>` is an HTML element), or closing nothing in an `<svg>`;
- after an end tag in `<svg>` or `<math>` that closes nothing there and has the name of an HTML element (`<svg><g></div>`: it would close a `<div>` around the `<svg>`), or of an element opened earlier in the template (`<g><svg></g>`);
- after a `<font>` in `<svg>` or `<math>` with a `{% if %}` or `{% for %}` in the tag, and a tag there that ends in `/>` in one branch only;
- after an `{% if %}` or `{% for %}` whose branches leave different elements open (an `<svg>` opened in one `{% if %}` and closed in another: write both tags outside the `{% if %}`, or the whole `<svg>` inside it); branches that leave the same elements open are followed;
- for an `<svg>` or `<math>` inside `<select>` or `<noscript>`, and when elements are nested some hundred deep.

A set that is refused when it is read this way is read once more as 0.10.1 read it, and accepted when it parses that way. 0.10.1 gave up at the first HTML element inside `<svg>` and at an end tag that closed nothing, and from there on read `<title>` and `<textarea>` as text (and took no value after one with a tag in it); so it accepted text there that is not markup that parses (`<svg><g></x><title>a <b "c</title>`). Every template that 0.10.1 parsed still parses, and is written the same.

A template that is included, a block, and a layout around a block are read in their places: `compile` follows every template that has `{% include %}` or `{% extends %}` once more with the included templates, the blocks and the layout where they are written, and refuses the set when a value would be in another place than the one it was escaped for (a partial with `<title><b title="{{ x }}">` included inside another template's `<svg>`), or in a place where it is refused. The error names the included template and says where it is included. A template that includes itself is followed until nothing changes.

## What is not guaranteed

- **Trusted HTML is not checked.** `trusted_html(x)` writes `x` as it is. If `x` holds anything a user chose, that is an injection, and nothing here will catch it.
- **The template's own text is not checked** beyond following it. A template that is itself built from user input is not safe.
- **An allowed URL can still be hostile.** `http:` and `https:` URLs to any host pass (also `//host/..`), so a value in `href` or `action` can point anywhere: open redirects and links to phishing pages are the application's to prevent. `mailto:` and `tel:` values are not checked further. `data:` URLs are refused everywhere, images included, and so is every scheme but the four; the list cannot be changed in this version.
- **Attribute values are escaped, not validated.** A value in `id`, `name`, `class`, `target`, `rel` (outside `<link>`), `type` (of `<input>`) or `value` cannot leave its attribute, but what the attribute then does with it is not looked at (DOM clobbering through `id` and `name`, a `class` a script reacts to, `target`).
- **Scripts that read the page.** A value in a `data-` attribute or in text is inert HTML. A script that takes it and passes it to `eval`, `innerHTML`, `location` or a client-side template engine (text such as `{{constructor...}}` is written unchanged) makes its own injection.
- **A script that runs its data.** A value in a `<script>` or an event handler arrives as the same text, as a string or as JSON. What the script then does with it is the script's: `eval`, `setTimeout` with a string, `innerHTML`, `document.write`, `location = ..` and `new Function` make their own injection, and so does a JSON data block that a script reads and then passes to one of these.
- **Scripts and CSS are followed, not parsed.** The parser reads strings, comments, brackets and blocks the way a tokenizer does; it does not check that the script or the style sheet is valid, and where it cannot follow (see [What is refused](#what-is-refused)) it refuses values rather than guess. A value written as JSON in a place where the script's grammar wants something else (`var x{{ n }}`) is a syntax error of the page, whatever the value.
- **A CSS value is checked, not understood.** `color: {{ c }}` accepts any text of harmless characters: a colour, but also `transparent`, or `red, blue`. `position: {{ p }}` or `display: {{ d }}` with a value a user chose lets that user restyle the element; that is the template author's choice. Lengths and colours are not validated.
- **A template rendered by itself is read from the start of a page.** `Template.render` and `Set.render` of a partial write it as it was parsed: in HTML text. A page that the application puts together from several outputs (one render inside another's `<svg>`, inside a `<script>`, an attribute or a `<noscript>`) is not followed by anything; use `{% include %}` and layouts, which are.
- **The HTML is followed, not validated.** The parser tracks tags, attributes, quotes, comments and the raw text elements the way the HTML standard's tokenizer does, and of the tree a browser builds only what changes how later text is read: `<svg>` and `<math>` with the HTML elements in them (as [above](#what-is-followed-in-svg-and-math); where it does not know, it refuses more, not less), `<select>`, `<noscript>`, a `<col>` at the start of a `<template>`, and the first `type` of a `<script>` (`<frameset>` is refused). Not followed: tags a browser moves or drops in tables, an unknown future event-handler attribute that does not start with `on`, a future element whose content is script or raw text. It does not check that tags are closed or nested correctly, and it assumes the page is served as HTML (`text/html`, UTF-8), not XHTML, and is the whole document, not a fragment set with `innerHTML` into an element of another kind (inside an `<svg>`, a `<textarea>`, a `<script>`).
- **`<noscript>`** in the `<head>` of a page holds only `<link>`, `<style>` and `<meta>` for a browser that does not run scripts; anything else there ends the `<head>`. That changes where elements are in the tree, not how the text after them is read, and is not followed.
- **The attributes that can name a resource in SVG are known by name.** `fill`, `stroke` and the others in the table are checked; a future attribute, or a CSS property set through another attribute, that takes `url(..)` is not known. A value inside `url(` of the template (`fill="url({{ x }})"`) holds no `/` or `:`, so it names something on the same site at most.
- **No Content-Security-Policy, no nonces, no CSRF tokens**, no sanitizing of HTML. These are other layers; use them as well.
- **No resource limits**: output size and render time are bounded only by the data and the template (includes nest at most 64 deep, and so do `{% if %}`, `{% for %}` and `{% block %}` in one template). Do not render templates written by untrusted people.
- **`check[T]` is not complete**: `Map` keys, hand-built `Value`s and data below the eighth level of a template that includes itself are only checked when rendered. Then `render` returns `Err`; it does not write partial output.
- **The tests in this repository do not run a browser.** They check the output's bytes against the rules above (`tests/xss_test.ei`: 60 payloads in 14 places; `tests/breakout_test.ei`: 70 payloads and every ASCII character in 23 places of the kinds added in 0.10.1; `tests/document_test.ei`: the cases of `<svg>`, `<math>`, `<noscript>`, `type` and loops), and that the structure of the output does not depend on the data, with a reader of HTML written apart from the library (`tests/structure_test.ei`). 0.10.1 was also checked outside the repository: the cases of `document_test` in Chromium and Firefox, some thousand generated templates rendered with hostile values in Chromium (each page loaded with and without scripting, looking for a script that runs or a request that leaves the page), and some hundred million short sequences of tags, declarations and comments before a value against an implementation of the HTML standard's parser (parse5), with scripting on and off. 0.10.2 was checked the same way: the sequences again, with those of HTML elements, end tags and nested `<svg>` inside `<foreignObject>`, `<desc>`, `<title>` and `<mtext>` before a value; and, because an engine can differ from the standard, some million sequences of tags loaded in Chromium, comparing where the library takes the place after them to be (HTML, or inside `<svg>`) with where the browser's tree has it. Other browsers were not tried: where Firefox or Safari differ from the standard in a way Chromium does not, this library does not know.

## Not implemented

Expressions and filters beyond the five; `{% elif %}` (write `{% else if %}`); escapes inside the strings of a tag (a string ends at the next quote of its kind, and `}}` or `%}` inside a string ends the tag); white-space control on comments; variant payloads of enums; a configurable scheme list; `{% if %}` and `{% for %}` inside `<script>` and `<style>`; values in template literals, in regular expressions and after a division in a script; values in `url(..)`, selectors and at-rules of CSS; values in `srcset`; caching or reloading templates from disk.

## Toolchain notes (Eider 0.10.2)

- Wrap the check around the parse in **one** constant (`must_check[T](must_parse(..))`), as above. With two constants, when the first fails the compiler stops with `index out of bounds (eiderc/interp.ei:415)` instead of printing the template's error (a compiler bug: a `comptime` constant that reads a failed structured one).
- The line number at the end of a compile-time message (`template/template.ei:2529`) is the place of the trap in this library, not in the template; the template's place is the `line:col:` at the start of the message.

## Using it

In your package's `eider.toml`:

```toml
[deps.template]
git = "https://github.com/klxdev/eider-template.git"
version = "0.10.2"
# pure: granted nothing (no `uses`)
```

then `eider fetch`, `import template`, and `@[derive(TemplateData)]` on the types a template reads.

## Developing

```sh
sh scripts/build.sh     # check every module
sh scripts/test.sh      # build, then run tests/*.ei against their .out files
EIDER_TOOLCHAIN=../eider-lang sh scripts/test.sh   # the same, against an eider-lang checkout
```

The scripts use the toolchain [`eider`](https://github.com/klxdev/eider-lang/blob/main/docs/site/tooling/eider.md)
picks: `$EIDER_TOOLCHAIN` (an installed toolchain's directory, or an eider-lang checkout for
unreleased work), else the installed release for `eider.toml`'s `eider = "0.10"`. The toolchain's
`VERSION` must have this package's MAJOR.MINOR, else they stop with exit 2 and say which
release to use.

The tests: `context_test` (what the parser accepts and refuses, with positions), `places_test` (the same for scripts, styles, event handlers, unquoted values and comments, and what is written there), `xss_test` and `breakout_test` (the payload corpora), `document_test` (`<svg>`, `<math>`, `<noscript>`, `<select>`, `<frameset>`, `<template>`, CDATA, the first `type`, loops, templates inside others, the SVG attributes that take `url(..)`), `structure_test` (148536 generated templates, each rendered with harmless and with hostile values and read six ways: the structure of the output must be the same), `syntax_test` (`{% raw %}`, white-space control, `{% super %}`, filters, `render_to`), `render_test` (every tag and kind of value, layouts, includes, render errors), `check_test` (templates against a type), `pages_test` (48 ordinary pages with icons, charts, `<foreignObject>` labels, MathML, `<noscript>`, `<select>`, layouts and partials: all must render), `views_test` (a set embedded and checked at compile time, with its golden page), `escape_test` (the escapers), `fuzz_test` (4000 templates put together from fragments: the parser and the renderer must not trap, and the limits on nesting), and the two README programs.

## Versions

`VERSION` and `eider.toml` hold this package's version (semver). Before 1.0 its MAJOR.MINOR
follows the Eider toolchain it goes with (`eider = "0.10"`) and its PATCH is its own;
`CHANGELOG.md` lists the changes.
