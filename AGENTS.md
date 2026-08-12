# Spotify Portal AI Plugins

This repository is a multi-plugin marketplace packaging Spotify Portal plugins for Claude Code, Codex, and Cursor.

## Repository structure

- `plugins/<name>/` contains one plugin each (`portal`, `shunt`).
- Each plugin carries its own `.claude-plugin/`, `.codex-plugin/`, and `.cursor-plugin/` host manifests, plus `skills/` (and, for shunt, `scripts/`, `hooks/`, and `evals/`).
- `plugins/portal/assets/` contains Portal branding and product imagery.
- Root `.claude-plugin/marketplace.json`, `.cursor-plugin/marketplace.json`, and `.agents/plugins/marketplace.json` expose the repository as a marketplace to each host.

## Design rules

- Keep one directory per plugin under `plugins/<name>/`; register every plugin in all three root marketplace manifests.
- Keep the plugin identifier `portal` so Claude Code skills use the `/portal:<workflow>` namespace.
- Keep `doctor` read-only.
- Keep each workflow canonical in its plugin's `skills/`.
- Keep shunt's hook logic canonical in `plugins/shunt/hooks/`; `hooks/cursor/` contains protocol adapters only, never logic.
- Do not publish the bundled skills as standalone packages.
- Do not add release automation unless a tagged GitHub release or another distribution channel is explicitly planned.
- Preserve JSON output and dry-run safeguards when documenting Portal CLI operations.

## Validation

```bash
for p in plugins/*/; do
  uv run --with pyyaml python \
    ~/.codex/skills/.system/plugin-creator/scripts/validate_plugin.py \
    "$p"
done

claude plugin validate --strict .

# shunt's hook + transport evals (no Portal access needed)
bash plugins/shunt/evals/run.sh
```
