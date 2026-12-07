# WeDoCRM pre-sale scoping tools

Two browser tools used in the pre-sale scoping and MRA process:

| File | Used at | What it does |
|---|---|---|
| `05_MRA_Profiler.html` | Steps 5a.2 and 5b.2 | Profiles a client's CSV exports in the browser. Files are never uploaded. |
| `07_Scoping_Calculator.html` | Steps 5a.2, 5b.4 and 5c | Turns scoping counts into hours, a timeline and a price. |

`index.html` is the home page that links to both.

## Updating a tool

1. Replace the HTML file in this repository with the new version, keeping the same file name.
2. Commit the change. GitHub Pages republishes within a minute or two.

Keep the file names as they are: the process guide and slides refer to them.

## Notes

- Both tools are static pages. Nothing is stored on the site; calculator projects are saved as files on the user's computer.
- The Profiler needs an internet connection the first time it runs, to load its CSV reader from cdnjs.
- `robots.txt` and the `noindex` tags ask search engines not to list the site. They do not make it private.
