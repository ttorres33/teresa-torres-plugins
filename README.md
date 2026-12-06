# Teresa Torres' Claude Code Plugins

A curated collection of Claude Code plugins for research automation, writing assistance, and productivity.

## Available Plugins

### Research System
Automated research paper discovery, PDF monitoring, and AI-powered summarization for academic and technical literature.

**Features:**
- Daily arXiv and Google Scholar paper discovery
- Automated PDF monitoring and task creation
- AI-powered research paper summarization
- Intelligent filtering to remove irrelevant papers
- Obsidian-compatible markdown output

[View Plugin →](https://github.com/ttorres33/research-system)

### Task Management
Markdown-based task management with daily and weekly views, archiving, and idea
tracking.

**Features:**
- Daily `today.md` plus rolling `this-week.md` / `next-week.md` views
- Automatic archiving of completed tasks, with recurring tasks left in place
- Idea tracking by status, and an import folder for triage
- Multiple task systems on one machine, selected by working directory
- Task systems shared with another person through a synced Obsidian vault
- Runs on stock system Python — no packages to install

[View Plugin →](https://github.com/ttorres33/task-management)

### Project Docs
Maintains project documentation: `README.md` (what it is and how to use it),
`ARCHITECTURE.md` (design and patterns), `test.md` (how the tests work and how to run them),
`process-notes/` (per-entry work history), a `backlog/` folder (work to come back to), and
A/B test documentation.

**Features:**
- Consistent, structured process notes as a project evolves
- README, architecture and test docs kept in step with the code
- A backlog with one file per item, each with a status saying whose turn it is, including
  requests from other projects, and a scan that lists the items of every project in your
  projects folder
- `/work`, which investigates, plans or builds one backlog item at a time, each build on its
  own branch, and stops for your review between steps
- A plan reviewer and a code reviewer for use before implementing and before committing

[View Plugin →](https://github.com/ttorres33/project-docs)

### Annual Review
A guided annual review: reflect on your year one area of life at a time, write 100
wishes, set goals for the year ahead, and refine them into goals you can judge and track.

**Features:**
- Four exercises (reflect, 100 wishes, set goals, refine goals), run in order or on their own
- Goes through your year by area of life (work, health, relationships, and more), with categories you can customize
- Shows earlier answers as you go: last year's goals, your reflection, and related wishes
- Wishes that keep showing up across years, as a signal of what to prioritize
- Plain markdown files in a folder you choose, saved as you go so you can stop and pick up later
- No other tools needed

[View Plugin →](https://github.com/ttorres33/annual-review)

## Installation

### Add the Marketplace

```bash
/plugin marketplace add https://github.com/ttorres33/teresa-torres-plugins.git
```

### Install a Plugin

```bash
/plugin install research-system@teresa-torres-plugins
/plugin install task-management@teresa-torres-plugins
/plugin install project-docs@teresa-torres-plugins
/plugin install annual-review@teresa-torres-plugins
```

## License

MIT
