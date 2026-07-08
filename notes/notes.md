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
id attribute的一种使用方式
```html
<h2 id="mailing_address">Mailing address</h2>
<p>
  Want to write us a letter? Use our
  <a href="contacts.html#mailing_address">mailing address</a>.
</p>
```
在下载链接时可以使用download attribute
```html
<a
  href="https://download.mozilla.org/?product=firefox-latest-ssl&os=win64&lang=zh-CN"
  download="firefox-latest-64bit-installer.exe">
  下载最新的 Firefox 中文版 - Windows（64 位）
</a>
```

Creating a navigation menu

## img
```html
<img
  src="images/dinosaur.jpg"
  alt="The head and torso of a dinosaur skeleton;
          it has a large head with long sharp teeth" />
```

alt的功能 Why the image is there?

- Decoration CSS background image
- Content: brief alt text or `alt=""`
- Link: accessible link text?
- Text: You should not put your text into images


set width and height

resizing images: use CSS

### image全面的用法
```html
<img
  src="https://raw.githubusercontent.com/mdn/learning-area/master/html/multimedia-and-embedding/images-in-html/dinosaur_small.jpg"
  alt="The head and torso of a dinosaur skeleton; it has a large head with long sharp teeth"
  width="200"
  height="171"/>
```

# CSS
