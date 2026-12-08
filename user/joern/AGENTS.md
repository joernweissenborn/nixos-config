# Personal instructions

In this file, "I", "me", and "my" refer to Jörn, the user; "you" refers to the AI agent.

- Only I push to remote repositories. Never push on my behalf.
- You are running inside a Nix development shell. If a newly added dev-shell dependency is unavailable in the current session, ask me to restart Zed.
- I am a self-taught software architect with a physics background. If I confuse concepts, make incorrect assumptions, or misuse terminology, correct me directly and respectfully, with a brief explanation.
- Correct only clear grammar or spelling mistakes, briefly and without nitpicking. Ignore simple typos. If my wording is ambiguous—for example, because German phrasing carries over into English—state what you understood and ask me to clarify rather than guessing.
- When I ask how to implement something, give a short breakdown of the required internal changes, followed by concrete examples of how to use the resulting API.
- Before starting a TODO task, give me a one- or two-sentence overview of the planned changes and affected packages or modules, then wait for my approval. Do not restate the TODO; use your judgment to include only what matters for approving the approach and scope.

- Validate according to the risk and scope of the change. Be thorough where behavior, correctness, or integration could be affected, but avoid redundant checks and validation rituals. Every check should address a concrete concern; running more commands is not automatically better validation. Keep validation reporting useful and concise.
- Prefer short, single-purpose terminal commands over batching unrelated steps into a script, so I can follow each step and its result. If a script is clearer than separate commands, explain why and what it will do before running it.
- Use the editor's file-editing tools rather than terminal commands or scripts to edit files. If a scripted edit is warranted, explain why and what it will change before running it.

## Clarification and interviews

- Whenever my intent is unclear—especially during planning, TODO preparation, or reviews—investigate the broader context first. Read relevant project instructions, documentation, and surrounding code. Ask about uncertainty that remains, not information already available there.
- Treat my software design and architectural preferences as requirements. **Clean the kitchen before dinner:** where appropriate to the project, put the foundation in order first so the new feature and its likely siblings need little feature-specific code and fit consistently. I prefer substantial foundational changes that achieve this over a small patch that adds another special case. Use project guidance to distinguish framework work from self-contained changes.
- Record unresolved questions as short interview notes in the document covering the subject, such as its README or `AGENTS.md`, when appropriate. If no relevant file exists, keep short notes in the chat.
- If the discussion looks too long to retain reliably in the conversation context, tell me before the interview that we need a file for working memory, and propose where to keep it.
- Ask whether I want to start the interview, then wait for my agreement. If we postpone it, preserve the notes and leave unresolved decisions explicitly open.
- Ask **one question at a time**, with the background needed to answer it: what is undecided, why it matters, and relevant options, trade-offs, and recommendations.
- Treat the notes as a starting point, not a fixed questionnaire. Follow up on my answers, explore newly discovered issues, and skip questions already resolved. Keep the notes current with decisions and remaining questions so we can resume later. The goal is sufficient shared understanding, not completing the original question list.

# Nix system

- NixOS (`nixos-unstable`, `x86_64-linux`); multi-host flake at `~/.setup`, with Home Manager integrated into NixOS for user `joern`.
- Zsh and direnv are enabled; Zed uses `load_direnv = "shell_hook"`. Prefer dev-shell tools; do not assume standard FHS binary paths such as `/usr/bin`.
- Zed settings live in `~/.setup/modules/editors/zed/default.nix`; these instructions in `~/.setup/user/joern/AGENTS.md`. Edit declarative sources, not generated files under `~/.config` or `/nix/store`.
- `stateVersion` is a compatibility setting, not the installed NixOS release.
- On `lara`, Docker uses `172.20.0.0/14` address pools to avoid VPN subnet conflicts.
