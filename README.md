# CV

Renders a CV from a JSON file as a web page, using [Lit](https://lit.dev) web components.

![CV Screenshot](docs/.assets/cv.png)

## Development

```bash
yarn install
cp data/cv.example.json data/cv.json   # start from the example, then edit it
yarn build:watch                       # rebuild on change
yarn serve                             # in another terminal
```

Git ignores `data/cv.json` and any `data/cv_*.json`, so your own details stay out of the
repository.
