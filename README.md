# HTML Practice: Breadcrumbs and Pagination 🍞

![HTML Practice: Breadcrumbs and Pagination](cover.png)

> Accessible breadcrumbs and page navigation: nav, ordered lists, aria-current, CSS separators and data for Google.

📖 Read on the blog: [blog.zimin.dev/html-practice-breadcrumbs-and-pagination](https://blog.zimin.dev/html-practice-breadcrumbs-and-pagination/)

▶️ Live demo: [zimindev.github.io/blog-html-practice-breadcrumbs](https://zimindev.github.io/blog-html-practice-breadcrumbs/)

Hi, friends! Breadcrumbs show where the visitor is, and pagination helps them move on. Both are navigation, so both follow the same rules.

## Breadcrumbs

The order matters, so it is an `<ol>`. The current page is marked with `aria-current="page"`.

```html
<nav aria-label="Breadcrumbs">
  <ol class="crumbs">
    <li><a href="#">Home</a></li>
    <li><a href="#">Coffee</a></li>
    <li><span aria-current="page">Arabica</span></li>
  </ol>
</nav>
```

We add the separator with CSS, so there is no rubbish in the HTML. The empty text after the slash asks screen readers not to read it aloud:

```css
.crumbs {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin: 0 0 40px;
  padding: 0;
  list-style: none;
}

.crumbs li + li::before {
  content: "/";
  content: "/" / "";
  margin-right: 10px;
  opacity: 0.5;
}

.crumbs [aria-current] { font-weight: 700; }
```

The first `content` is for browsers that do not know the second version.

## Pagination

```html
<nav aria-label="Pages">
  <ul class="pages">
    <li><a href="#" rel="prev" aria-label="Previous page">←</a></li>
    <li><a href="#" aria-label="Page 1">1</a></li>
    <li><a href="#" aria-label="Page 2" aria-current="page">2</a></li>
    <li><a href="#" aria-label="Page 3">3</a></li>
    <li><span>…</span></li>
    <li><a href="#" aria-label="Page 9">9</a></li>
    <li><a href="#" rel="next" aria-label="Next page">→</a></li>
  </ul>
</nav>
```

```css
.pages {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin: 0;
  padding: 0;
  list-style: none;
}

.pages :is(a, span) {
  display: grid;
  place-items: center;
  min-width: 44px; /* easy to hit with a finger */
  height: 44px;
  border-radius: 10px;
}

.pages a { color: #fff; text-decoration: none; background: #21262d; }
.pages a:hover { background: #30363d; }
.pages [aria-current] { background: #bc4c00; }
```

We style by the attribute `[aria-current]` and not by an extra class. So it is impossible to change the look and forget about accessibility.

## Breadcrumbs in Google

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    { "@type": "ListItem", "position": 1, "name": "Home", "item": "https://example.com/" },
    { "@type": "ListItem", "position": 2, "name": "Coffee", "item": "https://example.com/coffee/" },
    { "@type": "ListItem", "position": 3, "name": "Arabica" }
  ]
}
</script>
```

The last item may have no address: it is the current page.

## Why are there two nav elements?

There may be several on a page. Give each its own `aria-label`, and a person with a screen reader will tell them apart. The word "navigation" is not needed in the label: the reader adds it.

## Code examples

The demo is in `index.html` and `style.css`. All snippets from the article as separate files:

- [01-breadcrumbs.html](examples/01-breadcrumbs.html)
- [02-breadcrumbs.css](examples/02-breadcrumbs.css)
- [03-pagination.html](examples/03-pagination.html)
- [04-pagination.css](examples/04-pagination.css)
- [05-breadcrumbs-in-google.html](examples/05-breadcrumbs-in-google.html)

---

Author: [Sasha Zimin](https://zimin.dev) · Blog: [blog.zimin.dev](https://blog.zimin.dev)
