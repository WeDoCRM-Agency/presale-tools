# WeDoCRM pre-sale scoping tools

Two browser tools used in the pre-sale scoping and MRA process:

| Tool | Guide | Used at | What it does |
|---|---|---|---|
| `05_MRA_Profiler.html` | `05_MRA_Profiler_guide.html` | Steps 5a.2 and 5b.2 | Checks a client's CSV exports for volume, duplicates, gaps, broken links and history, in the browser. Files are never uploaded. Gives the data findings, the volume factor and (MRA) questions for the client. |
| `07_Scoping_Calculator.html` | `07_Scoping_Calculator_guide.html` | Steps 5a.2, 5b.4, 5c, and the end of discovery | Turns the scoping counts into hours, a timeline and a two-stage price (SOW 1 discovery fee, SOW 2 indicative range), with the scope assumptions for the SOW. |

`index.html` is the home page. It links to each tool and its guide.

Each guide explains what the tool is for, when it's used, how to use it step by step, what it produces and where that goes, and its limits.

## Updating a tool

1. Replace the HTML file in this repository with the new version, keeping the same file name. If the change affects how the tool is used, update its guide too.
2. Commit the change. GitHub Pages republishes within a minute or two.

Keep the file names as they are: the process guide and slides refer to them.

## Notes

- Both tools are static pages. Nothing is stored on the site; calculator projects are saved as files on the user's computer.
- The Profiler needs an internet connection the first time it runs, to load its CSV reader from cdnjs.
- `robots.txt` and the `noindex` tags ask search engines not to list the site. They do not make it private.
