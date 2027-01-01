# ◈ Orbit

### A calmer way to plan, organize, and ship great work.

Your projects. Your priorities. Your progress — all in one workspace.

[![MIT License](https://img.shields.io/badge/License-MIT-16a36a.svg)](LICENSE) [![HTML](https://img.shields.io/badge/HTML5-orange?logo=html5)](https://developer.mozilla.org/) [![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-yellow?logo=javascript)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

## What is Orbit?

Orbit is a lightweight project management workspace for organizing projects, prioritizing tasks, and making progress visible. The first release is a local-first, zero-build MVP: open it in a browser and start using the sample workspace. Data is stored in browser local storage.

## Features

- Workspace overview with project summaries, task counts, and upcoming work.
- Create, edit, search, filter, and delete projects.
- Create and manage tasks with priorities, deadlines, descriptions, and project links.
- Kanban-style task board with Todo, In progress, Review, and Done columns.
- Deadline view and progress analytics.
- Responsive interface for desktop, tablet, and mobile.
- Browser-local persistence and JSON export.
- Light/dark appearance toggle.
- No build step or package installation required.

## Run locally

Clone the repository and open `index.html` in your browser. You can also use the VS Code Live Server extension.

```bash
git clone https://github.com/dikshu26/prodect.git
cd prodect
```

## Project structure

```text
prodect/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── workflows/
│       └── pages.yml
├── .gitignore
├── CONTRIBUTING.md
├── index.html
├── LICENSE
└── README.md
```

## Roadmap

- [ ] User accounts and secure authentication
- [ ] Backend API and database-backed workspaces
- [ ] Team collaboration and invitations
- [ ] Comments, mentions, and file attachments
- [ ] Drag-and-drop task management
- [ ] Calendar week/month views
- [ ] Notifications and reminders
- [ ] Role-based permissions
- [ ] Automated tests and accessibility improvements
- [ ] Integrations and public API

> Current scope: this is a browser-based MVP. It does not yet provide authentication, cloud synchronization, multi-user collaboration, or server-side persistence. Do not store sensitive information in it.

## Built with

- HTML5, CSS3, and vanilla JavaScript
- Browser Local Storage
- GitHub Pages

## Contributing

Contributions, ideas, bug reports, and feedback are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. Use the issue templates to report bugs or suggest features.

## Community

If Orbit is useful, consider starring the repository, sharing feedback, or contributing an improvement. Stars help discovery, but meaningful adoption and a welcoming community matter most.

## License

Distributed under the MIT License. See [LICENSE](LICENSE).

---

Made with focus and care. **Orbit — make progress visible.**