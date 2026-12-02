# Portfolio demos

Four lightweight browser prototypes share a common stylesheet. No account or paid hosting is required for the static site.

## Run locally

From the repository root:

```bash
python -m http.server 8000 --directory docs
```

Visit http://localhost:8000. The morphology and proverbs demos need internet access to load the Python runtime and public source files.

## Publish using GitHub Pages

In repository Settings → Pages, choose **Deploy from a branch**, select **main** and **/docs**, then Save. Wait for GitHub's deployment to succeed before sharing the published URL. This is a project Pages site, not a separate user-site repository.

## Scope

- **Applications:** local browser storage, statuses, deadlines, document checklists and JSON export. No accounts, cloud synchronization, file uploads or import yet. Do not store sensitive personal information.
- **Algorithms:** BFS, DFS, Dijkstra and A* on a unit-cost grid. DFS is not guaranteed to produce the shortest path.
- **Morphology:** uses Pyodide and the existing Python suffix engine; noun inflection only.
- **Proverbs:** reads the existing JSON dataset directly; it does not host or replace the FastAPI server.

## Manual smoke checks

- Add an application, mark a document complete, reload and verify that it persists. Export the JSON.
- Run BFS and A* on the same grid and compare shortest-path lengths. Add a wall barrier and check the no-path state.
- Analyze `kitap` with plural and locative suffixes; expect `kitaplarda`.
- Search for `sukut` and confirm that `sükût` matches.

These are manual checks to perform before promoting the demos as a production release.
