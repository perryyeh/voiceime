# VoiceIME Agent Context

- Run `make install` only when explicitly asked (it replaces `/Applications/VoiceIME.app`).
- Detailed implementation guidance and historical decisions live in `skills/macos-swiftpm-menu-bar-voice-ime/SKILL.md`.
- Local `mlx-whisper` fallback expects `~/.local/bin/local-transcribe`; verify it exists before relying on it.
- External LLM refinement must send transcript text only and fall back to the original transcript on failure; input insertion must preserve and restore pasteboard items.
- macOS permissions & hotkeys:
  - Required: Microphone, Speech Recognition, Accessibility. Do not request Input Monitoring unless new APIs actually require it.
  - `Fn`/Globe is unreliable across macOS versions/keyboards; prefer Right Option unless the user explicitly asks for deeper `Fn` support.
  - If hotkeys fail after an upgrade, check `~/Library/Logs/VoiceIME/voiceime.log` to separate TCC/Accessibility failure from event-matching failure.
- Release safety:
  - Bundles are ad-hoc signed; do not imply Developer ID signing or notarization.
  - Verify `codesign --verify --deep --strict VoiceIME.app` after packaging (`make package` already runs `unzip -t`), and confirm GitHub Actions/release assets before telling the user a release is live.
