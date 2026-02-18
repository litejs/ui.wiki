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

 - Dependency-free, weighs around 25kB (+8kB polyfills for old browsers),
   it has all the essentials features that most web apps ever need.  
   `For compression performance enthusiasts: 13kB gzipped, 11kB Brotli`
 - Written in ES5, compatible with all browsers (including IE5.5).
 - No transpiling/compiling/bundling headaches,
   write working code directly and see it run without any extra steps.

> It is part of [LiteJS][] full-stack web framework,
that is split into three main packages:  
&nbsp; • [litejs][LiteJS] for server • [@litejs/ui][UI] for UI • [@litejs/cli][CLI] command line tool.

Build your first [LiteJS][] full-stack app with in 5 minute [Quick Start](/litejs/litejs/wiki/Quick-Start) guide.  
For building only the UI, continue reading below.

In short — a UI has two layers: presentation and data.

 - Presentation layer includes templates, routed views, and bindings to data layer.
 - Data layer is a number of observable Arrays of observable Objects.



## Examples

We believe that most web applications shouldn't require more than 100kB of code (HTML+js+CSS) to download.

> Statements of work, project proposals and design briefs
should explicitly and repeatedly call out performance as a primary goal.  
"The goal of this project is to create a stunning, flexible, lightning-fast experience…"  
-- Brad Frost "[performance as design](https://bradfrost.com/blog/post/performance-as-design/)" 2013

 - [Simplest example](https://litejs.github.io/ui/simplest.html) just some content -
   [source](/litejs/ui/blob/main/test/html/simplest.html).
 - [Built in routing](https://litejs.github.io/ui/routed.html) -
   [source](/litejs/ui/blob/main/test/html/routed.html).
 - [Full SVG Single-Page Application](https://litejs.github.io/ui/svg-spa.html) -
   [source](/litejs/ui/blob/main/test/html/svg-spa.html).


## Presentation layer

Developers abandoned XML for APIs long ago but still use it for UI code.  
LiteJS uses indented CSS selectors for templates, making them familiar and efficient.

LiteJS uses declarative templates to dramatically reduce the amount of custom JavaScript that most web applications will need to write.

The goal is to include all the key essentials, so you can focus on your app, not the stack.

 1. [Templates](#1-templates).
 2. [Plugins](#2-plugins).
 3. [Bindings](#3-bindings).
 4. [Views and Routes](#4-views-and-routes).  
    ﹢responsive design with breakpoints,
    i18n with text/number formating,
    keyboard handling,
    touch gestures,
    DOM quering (querySelector for IE5.5),
    50+ shims.

### 1. Templates

Template can contain all your code to be a single-file Single-Page Application (SPA).

DOM-aware template engine converts templates directly to DOM nodes,
parsing and rendering them in the browser without backend compilation.

<table><tr><th width="500px">source: my.ui</th><th width="500px">becomes: my.html</th></tr><tr><td valign=top>

```css
h1 My list
ul.green.star
    li
        a[href="#a"] Item A
    li > a[href="#b"] Item B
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

> [Type](https://developer.mozilla.org/en-US/docs/Web/CSS/Type_selectors),
[class](https://developer.mozilla.org/en-US/docs/Web/CSS/Class_selectors),
[ID](https://developer.mozilla.org/en-US/docs/Web/CSS/ID_selectors), and
[attribute](https://developer.mozilla.org/en-US/docs/Web/CSS/Attribute_selectors)
selectors, along with shorthand
[pseudo-classes](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-classes)
are supported.
[Child combinators](https://developer.mozilla.org/en-US/docs/Web/CSS/Child_selectors)
can be used, and omitting the tagName defaults to a div element.

### 2. Plugins

Plugins begin with `%` in templates.

 - **%def [route,...] [route|file,...]** - Define routes in other files and therid dependencies.
 - **%el [name]** - Create a new custom element.
 - **%slot [name]** - A placeholder for content, name is optional.
 - **%view [name] [parent]** - Organize views into a hierarchy with built-in router.
    - Accepts Level 1 URI Templates [RFC 6570][].
    - Views with name starting with `#` are containers without direct route.


### 3. Bindings

Bindings begin with `;` in templates.

 - **;cls [className], [state]** - Add/remove class based on state.
 - **;txt![content]** - Add plain text to element.

Listener shorthand `@click 'logout'` is equal to `;on!'click','logout'`.  
Binding with `!` after a name executes only once and does not update thereafter.


### 4. Views and Routes

Many developers believe that routing sucks,
but it is actually one of the simplest aspects of single-page applications.

Routings don't even deserve a separate chapter; they are merely parameters of Views.

Views can be nested and have URL routing applied to it.

If a view name begins with the `#` symbol,
it is a container for other views and does not have its own route.
Other views are accessible by their name.

```css
/   An end-of-line comment starts with a slash
/   ╭───────────────╼ plugin `%view` declares a new view
/   │    ╭──────────╼ name starting with `#` are without a route for structuce
/╭──┤ ╭──┴──╮ ╭─────╼ parent view name, `#` is <body> by default
%view #public #
.app
    h1 LiteJS app
    nav
        a[href="#home"] Home
        span |
        a[href="#user"] Users
        span |
        a[href="#about"] About
    / Default slot for content
    %slot
    .footer
      dt Bye
        dd
          / Named slot for other content
          %slot footer

/        ╭──────────╼ name is also a public route
/     ╭──┤ ╭─────┬──╼ parent view name
%view home #public
p Welcome to my page
p This all will be in default slot
dd[slot=footer] Something put to named slot

%view user #public
p List of users..

%view user/{userId} #public
p User {params.userId}

%view about #public
p This is about
```




