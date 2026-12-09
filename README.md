# eider-template

HTML templates for [Eider](https://github.com/klxdev/eider-lang) whose values are escaped for the place they appear in. Pure Eider; it needs no capability and has no dependencies beyond the toolchain's `core` and `std`.

- **Escaping is decided by the parser, not by the author.** The parser follows the HTML around every `{{ value }}` (which element, which attribute, inside which quotes) and picks the escaping when the template is parsed: element text, a quoted attribute value, a whole URL (scheme allow-list), or one part of a URL.
- **A value where no escaping is known to be safe is an error of the template**, with its line and column: inside `<script>` and `<style>`, in an unquoted attribute value, in an event-handler or `style` attribute, in a tag or attribute name, in a comment, and the others listed under [What is refused](#what-is-refused).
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
error[E0807]: comptime evaluation of `PAGE` failed: eider: runtime error: 1:5: `titel`: the data has no field `titel` here (template/template.ei:1580)
```

and with `<a onclick="go('{{ title }}')">`:

```text
error[E0807]: comptime evaluation of `PAGE` failed: eider: runtime error: 1:17: a value cannot go in the attribute `onclick`: an event-handler attribute runs its value as script (template/template.ei:1382)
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
| `{# .. #}` | A comment; nothing is written. |

A name is looked up first among the loop items (the innermost loop first), then as a field of the data. A field of an absent `Option` is absent too: it prints nothing.

There are no filters, no expressions, no arithmetic, no function calls and no way to set a variable. Compute in Eider and pass the result.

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

impl Template { fn render[T: TemplateData](self, data: T) -> Result[String, Error] }
impl Set {
    fn render[T: TemplateData](self, name: str, data: T) -> Result[String, Error]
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
```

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
    match template.parse(String.from("<p>Hi</p>\n<script>var user = \"{{{{ name }}}}\";</script>")) {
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
2:21: a value inside <script> cannot be made safe by this library: put the data in a quoted `data-` attribute and read it from the script, or move the script to a file of its own
<b>&lt;Ada&gt;</b>: 3 5
```

In Eider source, write a template in a raw string (`r#"..."#`): in an ordinary string literal `{` starts an interpolation, so `{{` must be written `{{{{`. A raw string cannot span lines; longer templates belong in files (`embed`).

## What a value becomes

| Where the tag is | What is written |
|---|---|
| Element text, and the content of `<title>` and `<textarea>` | The value with `& < > " '` and the backquote as character references. |
| A quoted attribute value (`title="{{ x }}"`, `value='{{ x }}'`) | The same. |
| The start of a URL attribute (`href="{{ x }}"`, `src`, `action`, `formaction`, `poster`, `cite`, `xlink:href` and a few old ones) | The value, if it is relative or its scheme is `http`, `https`, `mailto` or `tel`; else `#unsafe-url`. Leading and trailing spaces and control bytes are removed; a control byte before the scheme is settled, or any other text before the first `:`, makes it unsafe. Bytes outside RFC 3986's reserved and unreserved sets are percent-encoded, then the attribute escaping is applied. |
| Later in a URL attribute (`href="/users/{{ id }}?tab={{ tab }}"`) | The value percent-encoded as one component: everything but `A-Z a-z 0-9 - . _ ~`. A `/` in the value becomes `%2F`. |
| A `TrustedHtml` value, in text | The value as it is. In an attribute it is an error (of `check`, or of `render`). |

Numbers and booleans print as Eider prints them (`12`, `-3`, `0.25`, `true`).

## What is refused

A template with a value in one of these places does not parse. The error says which place and why.

- Inside `<script>` and `<style>` (also `<xmp>`, `<iframe>`, `<noembed>`, `<noframes>` content). No template tag at all is read there except `{# #}`. Put data in a quoted `data-` attribute and read it from the script.
- An unquoted attribute value (`title={{ x }}`), an attribute name, a tag name.
- Event-handler attributes (every name that starts with `on`), `style`, `srcset`, `imagesrcset`, `srcdoc`, `ping`, `xmlns`, and attributes with a namespace prefix other than `xlink:href`, `xlink:title` and `xml:lang`.
- HTML comments, `<!DOCTYPE ..>`, `<? .. ?>`.
- Every attribute of `<base>`, `<param>`, `<applet>` and the SVG animation elements (`<animate>`, `<set>`, `<animateTransform>`, `<animateMotion>`); every attribute of `<script>` but `src`; every attribute of `<meta>` but `content`, and `content` too when the `<meta>` has `http-equiv`; `rel` and `as` of `<link>`; `sandbox`, `allow` and `csp` of `<iframe>`; `type` of `<object>` and `<embed>`.
- URLs that load code or a document (`src` of anything but `img`, `audio`, `video`, `source`, `track`, `input` and SVG `image`; `href` of `<link>`; `data`, `codebase`, `manifest`, `classid`, `archive`, `code`): a value cannot start them. The text before the value must be a path on the same site (`/js/{{ name }}.js`, `css/{{ theme }}.css`) or `https://host/`.
- In a URL attribute: a value after text that does not settle the scheme (`href="java{{ x }}"`), after a scheme that is not allowed (`href="javascript:go({{ x }})"`), after text with a space, a control byte or a character reference before the scheme; two values in a row at the start; text other than `/`, `?` or `#` right after a value at the start (`href="{{ x }}:8080/"`).
- A value right after `<` in a `<title>` or `<textarea>`.
- `<plaintext>`, and `<!--` inside a `<script>` (both change where an element ends in ways the parser does not follow).
- `{% if %}` and `{% for %}` that do not leave the HTML where they began: a branch that opens a tag, a quote, a comment or a script without closing it. Inside a tag a branch may add whole attributes (`<input {% if on %}checked{% end %}>`), and after it must come white space or `>`. The two branches of an `{% if %}..{% else %}` may end in a place other than where they began if both end in the same place. `{% include %}` and `{% block %}` are only allowed in text (and in `<title>`, `<textarea>`); every template and every block must begin and end in text.
- A quote, `<` or `=` where an attribute name should be (a missing or unbalanced quote).

The template's own text is trusted: a literal `<script>`, `onclick="go()"` or `href="javascript:void(0)"` is written as it is.

## What is not guaranteed

- **Trusted HTML is not checked.** `trusted_html(x)` writes `x` as it is. If `x` holds anything a user chose, that is an injection, and nothing here will catch it.
- **The template's own text is not checked** beyond following it. A template that is itself built from user input is not safe.
- **An allowed URL can still be hostile.** `http:` and `https:` URLs to any host pass (also `//host/..`), so a value in `href` or `action` can point anywhere: open redirects and links to phishing pages are the application's to prevent. `mailto:` and `tel:` values are not checked further. `data:` URLs are refused everywhere, images included, and so is every scheme but the four; the list cannot be changed in this version.
- **Attribute values are escaped, not validated.** A value in `id`, `name`, `class`, `target`, `rel` (outside `<link>`), `type` (of `<input>`) or `value` cannot leave its attribute, but what the attribute then does with it is not looked at (DOM clobbering through `id` and `name`, a `class` a script reacts to, `target`).
- **Scripts that read the page.** A value in a `data-` attribute or in text is inert HTML. A script that takes it and passes it to `eval`, `innerHTML`, `location` or a client-side template engine (text such as `{{constructor...}}` is written unchanged) makes its own injection.
- **CSS is not handled at all**: no value in `<style>` or `style`.
- **The HTML is followed, not validated.** The parser tracks tags, attributes, quotes, comments and the raw text elements the way the HTML standard's tokenizer does, with these differences: the content of `<svg>` and `<math>` is read like HTML (where the standard differs, this parser refuses more, not less); `<![CDATA[` runs to the next `>`; an unknown future event-handler attribute that does not start with `on`, or a future element whose content is script, is not known. It does not check that tags are closed or nested correctly, and it assumes the page is served as HTML (`text/html`, UTF-8), not XHTML.
- **`<noscript>`** is read as HTML. A browser with scripting on reads it as text; values inside are escaped for both readings, but the two readings of the template's own text differ.
- **No Content-Security-Policy, no nonces, no CSRF tokens**, no sanitizing of HTML. These are other layers; use them as well.
- **No resource limits**: output size and render time are bounded only by the data and the template (includes nest at most 64 deep, and so do `{% if %}`, `{% for %}` and `{% block %}` in one template). Do not render templates written by untrusted people.
- **`check[T]` is not complete**: `Map` keys, hand-built `Value`s and data below the eighth level of a template that includes itself are only checked when rendered. Then `render` returns `Err`; it does not write partial output.
- Not tested against browsers. The tests check the output's bytes against the rules above (`tests/xss_test.ei`: 60 payloads in 14 places), not what a browser does with them.

## Not implemented

Filters and expressions; `{% elif %}` (write `{% else if %}`); `{{ super }}` in a block; white-space control (`{%-`); escapes inside the strings of a tag (a string ends at the next quote of its kind, and `}}` or `%}` inside a string ends the tag); a `{% raw %}` tag (a literal `{{` in text is `{{ "{{" }}`, and it cannot be written inside `<script>` at all); variant payloads of enums; a configurable scheme list; JavaScript, JSON-in-script and CSS contexts; streaming output (a render returns one `String`); caching or reloading templates from disk.

## Toolchain notes (Eider 0.10.2)

- Wrap the check around the parse in **one** constant (`must_check[T](must_parse(..))`), as above. With two constants, when the first fails the compiler stops with `index out of bounds (eiderc/interp.ei:415)` instead of printing the template's error (a compiler bug: a `comptime` constant that reads a failed structured one).
- The line number at the end of a compile-time message (`template/template.ei:1580`) is the place of the trap in this library, not in the template; the template's place is the `line:col:` at the start of the message.

## Using it

In your package's `eider.toml`:

```toml
[deps.template]
git = "https://github.com/klxdev/eider-template.git"
version = "0.10.0"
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

The tests: `context_test` (what the parser accepts and refuses, with positions), `xss_test` (the payload corpus), `render_test` (every tag and kind of value, layouts, includes, render errors), `check_test` (templates against a type), `views_test` (a set embedded and checked at compile time, with its golden page), `escape_test` (the escapers), `fuzz_test` (4000 templates put together from fragments: the parser and the renderer must not trap, and the limits on nesting), and the two README programs.

## Versions

`VERSION` and `eider.toml` hold this package's version (semver). Before 1.0 its MAJOR.MINOR
follows the Eider toolchain it goes with (`eider = "0.10"`) and its PATCH is its own;
`CHANGELOG.md` lists the changes.
