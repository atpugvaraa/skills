# Aarav's Agent Skills

A curated, self-contained set of skills for Claude Code, Codex and other coding agents. Each skill lives in `skills/<name>/` with its upstream license. Sources and changes are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Install

```sh
npx skills add atpugvaraa/skills --skill hallmark --skill unslop --agent claude-code --global
```

`--list` shows everything; `--skill '*'` installs all.

## Skills

| Area | Skills |
| --- | --- |
| Design taste | `hallmark`, `unslop`, `hairline-create`, `hairline-adopt`, `ui-research`, `pick-ui-library`, `apple-design`, `learn-taste`, `ask-emil`, `ask-sonner`, `open-ui` |
| Motion and interaction | `animate`, `animate-expo`, `animation-performance`, `animation-vocabulary`, `choreograph`, `gestures`, `interrupt-ui`, `find-animation-opportunities`, `improve-animations`, `review-animations`, `remove-animations`, `fix-layout-shift`, `break-ui`, `prototype`, `mobile-native`, `emil-design-eng` |
| Swift and Apple | `native-swift-performance`, `write-swift`, `ios-code-audit` |
| Web and reverse engineering | `web-clone` |
| Workflow | `ponytail`, `ponytail-audit`, `ponytail-review`, `i-have-adhd`, `i-want-to-learn` |

Web-centric motion skills: take the principles, then verify native behavior on SwiftUI/UIKit instead of copying CSS advice.

## Adding a skill

One folder per skill with `SKILL.md` first. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

First-party files: MIT. Vendored skills keep their upstream licenses (hallmark MIT, unslop CC-BY-4.0, others MIT).
