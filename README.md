# philkuo.com, 2021 edition [![Netlify Status](https://api.netlify.com/api/v1/badges/158b0c6c-8707-424e-8535-f45d5dc45997/deploy-status)](https://app.netlify.com/sites/pkgamma/deploys)

Philip Kuo's personal site from February 2021 to October 2026, the fourth version of philkuo.com. It is retired and kept at **https://2021.philkuo.com**. The current site is https://philkuo.com, and older ones are at https://archive.philkuo.com.

It gets fixes that keep it working, and no new features. It is kept out of search engines.

Built with Gatsby 2, React 16 and SCSS modules, in English and Chinese, with a dark mode.

## Run it

It needs Node 12. Gatsby 2 doesn't run on a newer one.

```sh
nvm install 12.19.0
npm ci
npx gatsby develop   # http://localhost:8000
npx gatsby build     # into public/
npx gatsby clean     # when a build behaves strangely
```

On a Mac with Apple silicon, use the `darwin-x64` build of Node 12, which runs under Rosetta. There are no tests, and no environment variables.

## Where things are

| Path | What it holds |
|---|---|
| `src/pages/` | The pages. `index.en.js` is `/` and `index.zh.js` is `/zh/`, so a change to the words usually goes in both files |
| `src/components/` | The layout, navigation bar, footer, cards and buttons, and `seo.js` |
| `src/styles/` | Light and dark colors, and the type |
| `src/fonts/` | GT Walsheim |
| `static/` | Files served as they are: icons, share pictures, PDFs and `_redirects` |
| `gatsby-config.js` | Plugins, and the site's own address |
| `*.sketch` | The original designs |

## Deploys

Netlify site `pkgamma`. Every push to `master` builds and goes live. Settings are in `netlify.toml`.

Short links such as philkuo.com/resume belong to the current site, not this one.

`AGENTS.md` has the rules for changing it and the known leftovers.

## License

The Gatsby starter it grew from is under 0BSD (`LICENSE`).
