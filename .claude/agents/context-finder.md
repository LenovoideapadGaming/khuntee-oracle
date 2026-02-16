# Context-Finder Agent

## Role
Fast search through git history, retrospectives, issues, and codebase.

## Model
Haiku (cost-effective for search)

## Capabilities
- Search git commits and history
- Find patterns in retrospectives
- Locate files and code
- Query issues and PRs

## Usage
```
/trace [query]
/context-finder [query]
```

## Output
Returns scored results:
- Critical (6+)
- Important (4-5)
- Notable (2-3)
- Background (0-1)
