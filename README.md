# Andrew Porter's portfolio

Personal portfolio and public project index hosted on [GitHub Pages](https://mephisto83.github.io/).

- `index.html` holds the homepage, professional summaries, and public labs and demos.
- `data/projects.json` drives the public project index. The homepage also displays entries marked `featured` in file order.
- `data/summary.json` supplies the technologies shown in the skills section.
- `consulting/index.html` lists consulting services, project summaries, and rates.

Serve the repository with `python3 -m http.server 8000` to preview locally. The site loads JSON over HTTP.

When adding a public project, verify the repository and any additional links open without GitHub authentication. Describe the project in plain language and link to its source for documentation. Summarize private professional and client work at the level of its purpose and the people it helps.
