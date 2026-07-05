# html
## links
<a href="xxx"> </a>

block level links:
这种情况常见吗？

```html
<a href="https://developer.mozilla.org/en-US/">
  <h1>MDN Web Docs</h1>
</a>
```
```html
Image links:
<a href="https://developer.mozilla.org/en-US/">
  <img src="mdn_logo.svg" alt="MDN Web Docs" />
</a>
```

title attribute:
hover

```html
<p>
  I'm creating a link to
  <a
    href="https://www.mozilla.org/en-US/"
    title="The best place to find more information about Mozilla's mission and how to contribute">
    the Mozilla homepage</a
  >.
</p>
```

URL Uniform Resource Locator

How do URLs translate into file path?

Note ./ 和什么都不加在js中是不同的路径？

Internal links and external links

在链接到本站时候，总是用internal links
```html
<a href="projects">projects</a>
```

Document fragments
id的一种使用方式
```html
<h2 id="mailing_address">Mailing address</h2>
<p>
  Want to write us a letter? Use our
  <a href="contacts.html#mailing_address">mailing address</a>.
</p>
```
