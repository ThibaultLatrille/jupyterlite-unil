# jupyterlite-unil

A [JupyterLite](https://github.com/jupyterlite/jupyterlite) site that runs Jupyter
entirely in the browser (Python via [Pyodide](https://pyodide.org), WebAssembly — no
server, no installation needed by visitors).

**Live site:** https://thibaultlatrille.github.io/jupyterlite-unil

Opening that URL redirects to JupyterLab with the three notebooks of this repo:

- `serie_1_intro_corrected.ipynb`
- `serie_2_OOP_corrected.ipynb`
- `serie_3_optimizing_corrected.ipynb`

## Repository layout

- `files/` — the notebooks served as the workspace root in the browser (the `files/`
  folder of a JupyterLite deployment maps to the root of the in-browser file browser).
- `jupyter_lite_config.json` — build configuration (builds the `lab` app, copies `files/`,
  output to `_output/`).
- `_output/` — the built static site (git-ignored), deployed to the `gh-pages` branch.

## Rebuilding and redeploying

```bash
python3 -m venv ~/jupyterlite-venv
~/jupyterlite-venv/bin/pip install jupyterlite jupyterlite-pyodide-kernel 'jupyterlab>=4.4.3,<4.5'
~/jupyterlite-venv/bin/jupyter lite build   # produces _output/
# deploy: commit _output/ contents to the gh-pages branch and push
git push --force origin gh-pages
```

Notes:
- Use a **virtualenv**: JupyterLite discovers installed lab extensions under
  `sys.prefix/share/jupyter/labextensions`, which a `--user` pip install does not
  populate correctly.
- `jupyterlab` must be `>=4.4.3,<4.5` to match `jupyterlite-pyodide-kernel` 0.6.x;
  with JupyterLab 4.5 the Pyodide kernel extension is silently not registered and
  notebooks show "No Kernel".
- The notebooks' kernelspec is set to `python` (the name the Pyodide kernel
  registers as), so cells start without a kernel-selection dialog.

GitHub Pages for this repo is configured to serve the root of the `gh-pages` branch.

## Where are files saved?

JupyterLite runs 100 % client-side. When a visitor saves a file (notebook, script,
upload), it is written to **their own browser's local storage (IndexedDB)**, scoped to
the site origin `https://thibaultlatrille.github.io`. **Nothing is ever uploaded to
GitHub or to any server** — the GitHub repo only holds the original, read-only copies.
The saved state persists across visits for that visitor on that browser/device, and is
lost if they clear site data or use another browser/device. To keep a modified file,
the visitor must download it (right-click → Download, or File → Save as).

## Storage & updates

Redeploying the site **never invalidates browser storage**: IndexedDB lives in the
visitor's browser, scoped to the origin, and is untouched by pushes to `gh-pages`.

- The contents drive reads `local copy || served file`: once a visitor has saved a
  notebook, **their version shadows any file you later deploy** — pushing an updated
  `serie_1` will not overwrite what a student saved locally.
- Pushing different notebooks over time is safe: previously saved files stay in the
  browser and remain visible even if no longer served.
- The only ways a visitor gets your new version of a file they already saved: they
  clear site data, or you change the file's path/name (a fresh storage key).
- Caveat: the storage database name is a constant, so all JupyterLite sites under the
  same `*.github.io` origin share one namespace keyed by file path — avoid serving
  same-named files from different projects on that origin.

## Caveat: `serie_3_optimizing_corrected.ipynb`

That notebook uses `numba` (`@nb.njit`) and `multiprocessing`/`ProcessPoolExecutor`.
Neither is available in Pyodide (single-threaded WASM sandbox), so those specific cells
will raise an error when run in the browser. Series 1 and 2 (pure Python) run fine.
