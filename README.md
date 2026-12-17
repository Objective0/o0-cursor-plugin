# o0 for Cursor

o0 keeps a startup's goals, projects and tasks in one place. This plugin connects Cursor to your o0 workspace, so you can read and update your work without leaving the editor.

## What you can do

- Ask what's on your plate this week, or which projects have no owner
- Turn a code comment or a TODO into an o0 task on the right project
- Move a task to done when the work ships
- Check how a goal's key results are moving

o0 checks your role on every request, so you can see and change only what you could in the app. Every change made through Cursor is recorded in the item's history.

## Set up

1. Install the plugin from the Cursor Marketplace.
2. The first time you use it, Cursor opens o0 in your browser. Sign in and choose your workspace.
3. Ask Cursor something like "What's on my plate in o0 this week?"

You need an o0 account. If you don't have one, email support@objective0.com.

## Without the plugin

Add this to `.cursor/mcp.json` in your project, or to `~/.cursor/mcp.json` for every project:

```json
{
  "mcpServers": {
    "o0": {
      "url": "https://mcp.o0.app/mcp"
    }
  }
}
```

## Help

- Docs: https://o0.app/docs
- Support: support@objective0.com
- Privacy policy: https://o0.app/privacy
- Terms: https://o0.app/terms
