# Semantic Tree — The Daily Chronicle

```text
html
├── head
│   ├── meta (charset)
│   ├── meta (viewport)
│   └── title
└── body
    ├── header
    │   ├── h1 (site name)
    │   ├── p (site tagline)
    │   └── nav
    │       └── ul
    │           ├── li
    │           │   └── a (Top Story)
    │           ├── li
    │           │   └── a (Latest News)
    │           ├── li
    │           │   └── a (Technology)
    │           └── li
    │               └── a (Sports)
    ├── main
    │   ├── section (Top Story)
    │   │   ├── h2
    │   │   └── article
    │   │       ├── h3
    │   │       ├── p (category or byline, if included)
    │   │       └── p (article summary or content)
    │   ├── section (Latest News)
    │   │   ├── h2
    │   │   ├── article
    │   │   │   ├── h3
    │   │   │   └── p
    │   │   ├── article
    │   │   │   ├── h3
    │   │   │   └── p
    │   │   └── article
    │   │       ├── h3
    │   │       └── p
    │   ├── section (Technology)
    │   │   ├── h2
    │   │   ├── article
    │   │   │   ├── h3
    │   │   │   └── p
    │   │   └── article
    │   │       ├── h3
    │   │       └── p
    │   ├── section (Sports)
    │   │   ├── h2
    │   │   ├── article
    │   │   │   ├── h3
    │   │   │   └── p
    │   │   └── article
    │   │       ├── h3
    │   │       └── p
    │   └── aside (Most Read)
    │       ├── h2
    │       └── ol
    │           ├── li
    │           │   └── a (link to a popular article)
    │           ├── li
    │           │   └── a (link to a popular article)
    │           └── li
    │               └── a (link to a popular article)
    └── footer
        ├── h2 (Contact)
        ├── p
        │   └── a (mailto link)
        └── p (copyright notice)
```

## Notes

- `head` contains document metadata and the page title; it is not the visible page content.
- `header` contains the newspaper name, tagline, and primary navigation.
- `main` contains the page's primary editorial content.
- Each `section` groups a distinct news topic and has a heading.
- Each `article` represents a standalone news story.
- `aside` contains complementary content: the Most Read list.
- `footer` contains contact information and the copyright notice.
- No `div` is needed because the semantic elements describe the page structure adequately.

## Important implementation check

For the Most Read links to point to individual stories, give each relevant `article` a unique `id` and use that ID in the corresponding link's `href`. For example, an article with `id="technology-story-1"` can be linked to with `href="#technology-story-1"`.
