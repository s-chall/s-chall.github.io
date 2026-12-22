# sai-chall.com

Personal website of Sai Challagundla. One static HTML page with no build step or dependencies.

## Preview

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Files

- `index.html`: the whole site, styles included
- `og.png`: image shown when the link is shared
- `robots.txt`, `sitemap.xml`: for search engines. Add each new page to the sitemap.

## Add an article

In the Writing section, replace the "No articles yet." line with:

```html
<ul>
  <li><h3><a href="writing/article-name.html">Title</a></h3><time datetime="2027-01-15">Jan 2027</time><p>One sentence about it.</p></li>
</ul>
```

## Add a diary entry

Put this under the Diary intro, newest first. Only the newest needs `open`.

```html
<details id="2027-01-15" open>
  <summary><h3>Title</h3><time datetime="2027-01-15">Jan 15, 2027</time></summary>
  <p>Text.</p>
</details>
```

## Credit

Original layout adapted from https://aandyw.github.io/.
