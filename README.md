# Daxila website

The Daxila iPhone app's website, served by GitHub Pages at https://daxila-app.github.io/

- `index.html` and `img/`: the landing page. Edit them here.
- `support.html` and `privacy.html`: built from `store/support.md` and `store/privacy-policy.md` in the app repo
  ([bayaribrahim/Daxila](https://github.com/bayaribrahim/Daxila)) by `python3 store/build-pages.py`. Edit the
  Markdown there, not the HTML here.
- `config.json`: settings every installed copy of the app downloads (suggested exchange rates, the oldest safe
  version, notices). See `store/config-notes.md` in the app repo, and check it before pushing:
  `python3 -m json.tool config.json`.

In the app repo this folder is cloned as `website/`. Commit and push from inside it to publish.
