# Partner Revenue Dashboard

Static page on GitHub Pages: `index.html` (current) and `classic.html` (older version). No build step. Data sources and publishing steps are in `README.md`; use the partner-revenue-dashboard skill for data-source rules.

Files committed here may be publicly reachable. Never commit credentials, customer data or confidential figures in notes.

## Keep the main thread small

- Never read `index.html` or `classic.html` whole: each is over 350 KB. Search first, then read only the lines needed.
- Lines 497, 500 and 503 of both files are huge embedded data. Cut long lines in shell output, e.g. `grep -n PATTERN index.html | cut -c1-200`. If those lines move, find them with `awk 'length>2000{print FNR,length}' index.html`.
- Use the `scout` agent when finding something means exploring several sections or both files. Run independent searches in parallel.
- Do it inline when the target is known or takes a few tool calls. Make edits and decisions in the main thread.
- Ask agents for conclusions with `file:line` references, not code dumps.
