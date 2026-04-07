# ideeabase

A collaborative space for retaining and linking ideas and project plans between humans and AI agents.

## horse-sense Plugin

This project uses the [horse-sense](https://github.com/edlovesjava/horse-sense) Claude Code plugin for structured SDLC workflows.

The plugin is included as a git submodule at `horse-sense/`. Launch Claude Code with the plugin:

```bash
claude --plugin-dir ./horse-sense/horse
```

Then kick off the guided SDLC workflow:

```
/horse:guide
```

See [horse-sense/README.md](horse-sense/README.md) for full documentation on available commands, agents, and configuration.
