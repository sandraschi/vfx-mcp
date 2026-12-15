# AGENTS.md — vfx-mcp

## Project Identity
- **Name**: vfx-mcp
- **Purpose**: FFmpeg video effects processing — color grading, transitions, chroma key, blur, speed, crop, concat, text/image overlay
- **Stack**: FastMCP 3.4+, FastAPI, Starlette
- **Port**: 11122 (backend + MCP HTTP), 11123 (frontend, reserved)
- **Transports**: stdio (`--stdio`) and streamable HTTP (`--serve`)

## Key Files

| File | Purpose |
|------|---------|
| `src/vfx_mcp/server.py` | FastMCP + FastAPI setup, health endpoints |
| `src/vfx_mcp/tools/effects.py` | `vfx_apply` portmanteau tool (9 operations) |
| `src/vfx_mcp/services/ffmpeg_effects.py` | FFmpeg filter complex builders |
| `src/vfx_mcp/config.py` | Settings via env (prefix `VFX_MCP_`) |

## Testing

```powershell
uv run pytest
```

## Linting

```powershell
ruff check src/
ruff format src/
```


## Fleet rules: line endings and branches

- Line endings are LF only (UTF-8, no BOM); only `.bat` and `.cmd` keep CRLF. The repo's
  `.gitattributes` (`* text=auto eol=lf`) and `.editorconfig` enforce this; do not remove or
  loosen them. If a tool wrote CRLF, convert your own files back to LF before committing, and
  never commit a whole-file line-ending diff.
- One trunk: work on the default branch. Do not leave `agent/*`, feature or WIP branches behind.
  If a risky change needs isolation, use a short-lived branch or worktree, rebase it onto the
  trunk, merge it and delete it before you finish.
- Before pushing, `git fetch` and rebase onto the remote trunk. Never force-push the trunk.
- Full rules: `mcp-central-docs/templates/agent_kit/AGENTS.md` and
  `mcp-central-docs/standards/GIT_AND_GITHUB.md`.
