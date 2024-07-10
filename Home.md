[LiteJS]: https://github.com/litejs/litejs
[UI]: https://github.com/litejs/ui
[CLI]: https://github.com/litejs/cli

[1]: https://packagephobia.now.sh/badge?p=@litejs/ui
[2]: https://packagephobia.now.sh/result?p=@litejs/ui
[3]: https://badgen.net/badge/icon/Buy%20Me%20A%20Tea/orange?icon=kofi&label
[4]: https://www.buymeacoffee.com/lauriro


LiteJS UI &ndash; [![Size][1]][2] [![Buy Me A Tea][3]][4]
=========

LiteJS UI is an old-school framework for high-quality web UIs,
used on heavy-traffic websites since 2006.

 - Dependency-free, weighs around 20KB (+8KB polyfills for ancient browsers).
 - Written in ES5, compatible with all browsers (including IE5.5).
 - No transpiling/compiling/bundling headache, just write a working code.

> It is part of [LiteJS][] full-stack web framework,
that is split into three main packages:  
&nbsp; • [litejs][LiteJS] for backend • [@litejs/ui][UI] for UI • [@litejs/cli][CLI] command line tool.

In short — a UI has two layers: presentation and data.

 - Presentation layer includes templates, routed views, and bindings to data layer.
 - Data layer is a number of observable Arrays of observable Objects.

Build your first [LiteJS][] app with in 5 minute [Quick Start](/litejs/litejs/wiki/Quick-Start) guide.


## Presentation layer

Developers abandoned XML for APIs long ago but still use it for UI code.  
LiteJS uses indented CSS selectors for templates, making them familiar and efficient.


### Templates

The DOM-aware template engine converts templates directly to DOM nodes,
parsing and rendering them in the browser without backend compilation.

<table><tr><th width="500px">source: my.ui</th><th width="500px">becomes: my.html</th></tr><tr><td valign=top>

```css
h1 My list
ul.green.star
    li > a[href="#a"] Item A
    li
        a[href="#b"] Item B
footer
    button:disabled My button
```

</td><td>

```html
<h1>My list</h1>
<ul class="green star">
    <li><a href="#a">Item A</a></li>
    <li><a href="#b">Item B</a></li>
</ul>
<footer>
    <button disabled>My button</button>
</footer>
```

</td></tr></table>

### Views

Views are nested and can be define routes.

```css
/   An end-of-line comment starts with a slash
/   ╭───────────────╼ plugin `%view` declares a new view
/   │    ╭──────────╼ name starting with `#` are without a route for structuce
/╭──┤ ╭──┴──╮ ╭─────╼ parent view name, `#` is <body> by default
%view #public #
.app
    h1 My cool app
    nav
        a[href="#home"] Home
        a[href="#about"] About
    / Here will be the content
    %slot
    .footer Bye

%view home #public
p Welcome to my page

%view about #public
p This is about
```

## Examples

 - Simplest example just some content
   [source](/litejs/ui/blob/main/test/html/example1.html) | [live](https://litejs.github.io/ui/example1.html)
 - Some routings 
   [source](/litejs/ui/blob/main/test/html/example2.html) | [live](https://litejs.github.io/ui/example2.html)


