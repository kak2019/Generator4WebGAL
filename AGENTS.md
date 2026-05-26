# AGENTS.md

## Cursor Cloud specific instructions

### Repository overview

This is **Generator4WebGAL** — an AI-powered game generation pipeline for WebGAL visual novels. It consists of Claude/LLM skill definitions (SKILL.md files) and Python utility scripts for asset generation, BGM injection, avatar creation, background removal, and game validation.

### Key commands

| Task | Command |
|------|---------|
| Validate endings | `python3 webgal-game/script/validate_endings.py <project_root>` |
| Generate assets | `python3 webgal-game/script/generate_assets.py <manifest.json>` |
| Inject BGM | `python3 webgal-game/script/inject_bgm.py <project_root>` |
| Make avatars | `python3 webgal-game/script/make_avatar.py <project_root>` |
| Remove backgrounds | `python3 webgal-game/script/remove_bg.py <project_root>` |
| Search assets | `python3 webgal-game/script/search_assets.py <query>` |

### Important notes

- **Python dependencies**: `openai` and `Pillow` are required. Optional: `rembg` (for `remove_bg.py`).
- **No `requirements.txt`**: Dependencies are documented in script docstrings only.
- **ARK API key**: `generate_assets.py` requires a 火山引擎 ARK API key (either hardcoded or via `ARK_API_KEY` environment variable) to generate images. Without it, asset generation will not work.
- **All scripts are CLI tools**: They expect a `<project_root>` argument pointing to a WebGAL game project directory with `shared/state/` JSON files.
- **No automated tests exist**: Validation is done via `validate_endings.py` against actual game data.
- **BGM library**: Pre-existing MP3 tracks are in `webgal-game/shared/bgm_repo/` (~21 tracks).
