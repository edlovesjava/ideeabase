# ideeabase

A collaborative space for retaining and linking ideas and project plans between humans and AI agents.

## Getting Started

This project uses the [horse-sense](https://github.com/edlovesjava/horse-sense) Claude Code plugin for structured SDLC workflows. After cloning, initialize the submodule:

```bash
git submodule update --init --recursive
```

Then launch Claude Code with the plugin:

```bash
claude --plugin-dir ./horse-sense/horse
```

Run `/horse:guide` to begin the guided SDLC workflow.

## Structure

```
ideas/
  aiot/       # AI + IoT focused ideas
  concepts/   # Cross-domain concepts, shared foundations
projects/
  aiot/       # Project plans that may spawn into separate repos
```

## Conventions

- Use standard markdown links `[name](relative/path.md)` to cross-reference
- Ideas can link to concepts, and concepts can be shared across domains
- Projects reference the ideas they build upon

## Initial Focus

AIoT (Artificial Intelligence + Internet of Things) - but open to expansion into other fields as ideas evolve.

## Germination

Ideas and projects here may germinate into separate repositories with PoC or real implementations. When that happens, link back to the source idea/project.