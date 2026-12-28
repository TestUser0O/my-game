\# Project Rules (Windows 11 + Godot 4.8)

\- OS \& Shell: Windows 11 with PowerShell 7 (pwsh). Never use Linux-only commands (rm -rf, grep, sed).

\- Language: GDScript only (no C#). Use static typing wherever practical.

\- Verification: After script changes, verify via Godot AI MCP or `godot --headless --path . --import` and fix all parse/script errors before reporting done.

\- Scope: Never access files outside this repository. Keep threads short; update PROGRESS.md at milestones.

\- Asset Policy: No local ComfyUI. Log any shipped cloud-generated assets in `assets\_provenance.csv` for Steam AI disclosure.

