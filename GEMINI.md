# Project Rules (Windows 11 + Godot 4.8)
- OS & Shell: Windows 11 with PowerShell 7 (pwsh). Never use Linux-only commands (rm -rf, grep, sed).
- Language: GDScript only (no C#). Use static typing wherever practical.
- Verification: After code changes, run `godot --headless --path . --import` and `godot --headless --path . -s addons/gut/gut_cmdln.gd -gdir=res://test -gexit`. Fix all errors and test failures before reporting done.
- Live Inspection: Use Godot AI MCP to inspect the scene tree, runtime logs, and screenshots when editing scenes or UI.
- Scope & Hygiene: Never access files outside this repository. Keep chats focused on one feature at a time and record milestones in `PROGRESS.md`.
- Asset Policy: No local ComfyUI. Log any shipped AI-generated art, audio, or text in `assets_provenance.csv` for Steam AI disclosure.
