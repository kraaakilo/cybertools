## Quick Start

This is a static browser-based index of cybersecurity tools and learning resources.

Run it locally from the repository root:

```bash
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in a browser.

## Usage

- Search by resource name, category, type, description, or URL.
- Filter by category, subcategory, type, cost, skill level, or priority.
- Click a column heading to sort the results.
- Click a resource URL to open its source.

## Updating the data

Edit `Resources.csv`, then regenerate the data used by the site:

```bash
python3 converter.py
```

Commit both `Resources.csv` and `resources.json` when the data changes.

## Notes

- No installation or dependencies are required.
- Serve the files over HTTP. Opening `index.html` directly may prevent the browser from loading `resources.json`.
- The site is static and can be deployed to any static web host.
