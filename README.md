# CV

Renders a CV from a JSON file as a web page, using [Lit](https://lit.dev) web components.

![CV Screenshot](docs/.assets/cv.png)

## Development

```bash
yarn install
cp data/cv.example.json data/cv_en.json   # start from the example, then edit it
yarn build:watch                          # rebuild on change
yarn serve                                # in another terminal
```

The page is in English by default and reads `data/cv_en.json`. The Finnish version, at
`?locale=fi`, reads `data/cv_fi.json`. When a file is missing, the page shows the example
instead. Git ignores `data/cv_*.json`, so your own details stay out of the repository.
