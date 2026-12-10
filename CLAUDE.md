# Orbit: where to make changes

`index.html` and `weekly-planner.html` in this repo are generated files. The original lives in the author's private copy on her PC (`Creative Projects/opportunities-bubbles.html` and `weekly-planner.html`), and the public files are built from it with `make_public.py`, which lives next to her local checkout and is not in this repo.

So for any change to Orbit: edit the private PC copy, run `make_public.py`, check that it reports no personal text, then commit the generated files here. Never edit the files in this repo directly, or the next publish will overwrite the change.
