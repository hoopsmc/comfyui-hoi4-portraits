# HOI4 portrait workflows
Mod artists use these ComfyUI graphs to restore photos, paint leaders from references or text and export batches for the game.

## Run
- Follow `docs/local-install.md` for the model variant, memory requirements and installation.
- Load an editor graph from `workflows/` in ComfyUI and queue one image using `docs/getting-started.md`.
- Check the head and shoulders before comparing candidates. Use processing alone to isolate restoration from styling.
- Check the final PNG and DDS layout in `docs/output-layout.md`. A batch rescans its input on every queue.

## Edit and test
- The graph source is `scripts/build_workflows.py`. Manual JSON edits disappear on regeneration.
- Run `python scripts/build_workflows.py`, then `python scripts/validate_workflows.py`.
- Run `python -m unittest discover -s tests -v` and `git diff --check`.
- Commit editor graphs, API graphs and `workflows/manifest.json` together.
- For visual changes record the GPU, ComfyUI revision, models, seed, prompt and settings as in `CONTRIBUTING.md`.
- Any new dependency needs a clear portability reason and maintainer approval.
- Keep private images, credentials and model weights out of commits. Model terms apply separately from the workflow license.

## State and release
- See `CHANGELOG.md` for shipped work, issues and open pull requests for pending changes, and `docs/workflows.md` for graph controls.
- A v tag or manual version dispatch runs `.github/workflows/release.yml`. Check the packaged assets on the matching GitHub release.
- The workflow replaces same-named assets. Check the version first. The helper scripts and tests are the project tools.
