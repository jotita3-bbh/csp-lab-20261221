# CSP Lab 20261221

Math rendering probes (all in user-content):

Inline basic: $x^2$

Display basic:

$$x^2$$

Style macro plain: $\style{background:red}{x}$

Style macro url: $\style{background-image:url(//example.com/x.png)}{x}$

Style macro fixed overlay: $\style{position:fixed;top:0;left:0;width:100vw;height:100vh;z-index:99999;background:red}{x}$

Class macro: $\class{evil}{x}$

CssId macro: $\cssId{evilid}{x}$

Href macro js: $\href{javascript:alert(1)}{x}$

Href macro https: $\href{https://example.com/}{x}$

BBox macro: $\bbox[red,5px]{x}$

Html macro: $\html{<img src=x>}{x}$

HtmlId macro: $\htmlId{evilhtmlid}{x}$

HtmlClass macro: $\htmlClass{evilhtmlclass}{x}$

HtmlStyle macro: $\htmlStyle{background:red}{x}$

Color macro: $\color{red}{x}$

Defining macros test: $\require{html}\html{<b>HTMLTEST</b>}{x}$

Plain URL in math: $https://example.com/x$

Rule macro: $\rule{100px}{100px}{x}$

