# Claude Code Skills

A collection of skills for [Claude Code](https://claude.ai/claude-code).

## Available Skills

### iOS (`ios:`)
| Skill | Description |
|-------|-------------|
| `ios:debugger-agent` | Build, run, and debug iOS apps on simulator |

### Swift (`swift:`)
| Skill | Description |
|-------|-------------|
| `swift:concurrency-expert` | Swift 6.2+ concurrency review and remediation |

### SwiftUI (`swiftui:`)
| Skill | Description |
|-------|-------------|
| `swiftui:liquid-glass` | iOS 26+ Liquid Glass API implementation |
| `swiftui:ui-patterns` | SwiftUI view patterns and best practices |
| `swiftui:view-refactor` | Refactor views for consistent structure |
| `swiftui:performance-audit` | Diagnose and fix SwiftUI performance issues |

### Release (`release:`)
| Skill | Description |
|-------|-------------|
| `release:app-store-changelog` | Generate App Store release notes from git |
| `release:macos-spm-app-packaging` | Package SwiftPM macOS apps without Xcode |

### GitHub (`github:`)
| Skill | Description |
|-------|-------------|
| `github:issue-fix-flow` | End-to-end GitHub issue fix workflow |

### Performance (`performance:`)
| Skill | Description |
|-------|-------------|
| `performance:native-app-profiling` | CLI-based Time Profiler with xctrace |

## Structure

Skills are organized by namespace:

```
skills/
├── ios/
│   └── debugger-agent.md
├── swift/
│   └── concurrency-expert.md
├── swiftui/
│   ├── liquid-glass.md
│   ├── ui-patterns.md
│   ├── view-refactor.md
│   └── performance-audit.md
├── release/
│   ├── app-store-changelog.md
│   └── macos-spm-app-packaging.md
├── github/
│   └── issue-fix-flow.md
└── performance/
    └── native-app-profiling.md
```

## Usage

Skills can be invoked in Claude Code using the format `namespace:skill-name`.

Example: `/swiftui:ui-patterns` or `/release:app-store-changelog`

## Skill Format

Each skill file uses frontmatter for metadata:

```markdown
---
name: skill-name
description: Brief description of when to use this skill
---

# Skill content here
```

## Adding Skills

1. Create a new `.md` file in the appropriate namespace directory
2. Add frontmatter with `name` and `description`
3. Write the skill content

## Credits

Skills adapted from:
- [Dimillian/Skills](https://github.com/Dimillian/Skills)
- [steipete/agent-scripts](https://github.com/steipete/agent-scripts)

## License

MIT
