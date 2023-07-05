[LiteJS]: https://github.com/litejs/litejs
[UI]: https://github.com/litejs/ui
[CLI]: https://github.com/litejs/cli
[Quick-Start]: https://github.com/litejs/litejs/wiki/Quick-Start
[size]: https://packagephobia.now.sh/badge?p=@litejs/ui
[size-src]: https://packagephobia.now.sh/result?p=@litejs/ui

[5]: https://badgen.net/badge/icon/Buy%20Me%20A%20Tea/orange?icon=kofi&label
[6]: https://www.buymeacoffee.com/lauriro


LiteJS UI &ndash; [![size][size]][size-src] [![Buy Me A Tea][5]][6]
=========

> [LiteJS UI][UI] is part of [full-stack web framework][LiteJS],
> that is split into three npm packages:
> &nbsp;&nbsp;•&nbsp;[litejs][LiteJS]&nbsp;for&nbsp;backend&nbsp;•&nbsp;[@litejs/ui][UI]&nbsp;for&nbsp;UI&nbsp;•&nbsp;[@litejs/cli][CLI]&nbsp;command&nbsp;line&nbsp;tool.  
> Build your first [LiteJS][] app with in 5 minute [Quick Start Guide][Quick-Start].

In short - a UI consists of a presentation layer and a data layer.  
&nbsp;&nbsp;• Presentation layer is a combination of templates, routed views, and bindings to tie presentation and data together.  
&nbsp;&nbsp;• Data layer is a number of observable Arrays of observable Objects.


## Presentation layer

LiteJS have a DOM-aware template engine,
that turns templates directly to DOM nodes.


### Templates

Templates use indented CSS selectors for syntax,
making them familiar and efficient for developers.

They are parsed and rendered in the browser,
removing the need for backend compilation.

<table><tr><th>source: my.ui</th><th>becomes: my.html</th></tr><tr><td valign=top>

```css
a#123.link.bold[href="#link"] My link
ul
	li Item A
	li Item B
.footer>button:disabled[title="Click here"] My button
```

</td><td>

```html
<a id="123" class="link bold" href="#link">My link</a>
<ul>
	<li>Item A</li>
	<li>Item B</li>
</ul>
<div class="footer">
	<button disabled title="Click here">My button</button>
</div>
```

</td></tr></table>

### Views

Views are nested.

```css
+/  An end-of-line comment starts with a slash
+/  ╭─────────────────╼ plugin `%view` declares a new view
+/  │    ╭────────────╼ name starting with `#` are without a route for structuce
+/╭─┤ ╭──┴──╮ ╭───────╼ parent view name, `#` is <body>
%view #public #
.app
    h1 My cool app
    / Here will be the content
    %slot
    .footer Bye

%view home #public
p Welcome to my page

%view home #public
p This is me

%start
```

## Example

 - Simplest example just some content  
   https://github.com/litejs/ui/blob/main/test/example1.html


