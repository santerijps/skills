# skills

Claude Code plugins.

## Install

```
/plugin marketplace add santerijps/skills
/plugin install web-app-setup --marketplace santerijps/skills
```

## Plugins

### web-app-setup

Bootstraps a Claude-assisted web app from a project description:

1. **Discovery**: clarifies requirements, challenges the idea, finds the real problem,
   and asks whether the app should be found through search engines or AI assistants.
2. **Plan**: works backwards to decisions, milestones and the most efficient route; confirms the stack.
3. **Design**: an HTML design artifact for every view (mobile, tablet, desktop), following a
   design guide that favours few elements, one primary action per view and shared design tokens.
4. **Approval**: iterates until you approve.
5. **Implement**: Bun + TypeScript + Preact + vanilla CSS, GitHub Pages (frontend), Render (backend if needed), GitHub Actions CI.
   Every project gets a `VERIFY.md`, followed after each change: run the checks, test all user
   flows in a browser, look for UI quirks and clutter, and repeat on the production build.

Trigger it by describing a new app you want to build, or with `/web-app-setup:web-app-setup`.
