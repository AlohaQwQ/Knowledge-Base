
---
name: github-kb
description: Manage a local GitHub knowledge base at /Volumes/P7000Z/Work/github. Use when users ask about repos, PRs, issues, request to clone GitHub repositories, explore codebases, or need information about GitHub projects. Supports searching GitHub via gh CLI and managing local KB with CLAUDE.md catalog.
---

# GitHub Knowledge Base

## Overview

Manage a local GitHub knowledge base at `/Volumes/P7000Z/Work/github` and provide GitHub search capabilities via `gh` CLI.

**Key file:** `CLAUDE.md` at the root of the KB directory catalogs all projects with brief descriptions.

## GitHub Search via gh CLI

### Prerequisites

Ensure you have the GitHub CLI (`gh`) installed:

```bash
# Windows (using winget)
winget install GitHub.cli

# Verify installation
gh --version

# Authenticate with GitHub
gh auth login
```

### Searching Repositories

When user asks to find or search for GitHub repositories:

```bash
# Search repos by keyword
gh search repos <query> [--limit <n>]

# Examples:
gh search repos "typescript cli" --limit 10
gh search repos "language:python stars:>1000" --limit 20
gh search repos "topic:mcp" --limit 15
```

**Search qualifiers:**
- `language:<lang>` - Filter by programming language
- `stars:<n>` or `stars:><n>` - Filter by star count 
- `topic:<name>` - Filter by topic
- `user:<owner>` - Search within a user's repos
- `org:<org>` - Search within an organization


### Searching Issues

When user asks to find or search for GitHub issues:

```bash
# Search issues across GitHub
gh search issues <query> [--limit <n>]

# Examples:
gh search issues "react hooks bug" --limit 20
gh search issues "repo:facebook/react state:open" --limit 30 
gh search issues "language:typescript label:bug" --limit 15
```

**Search qualifiers:**
- `repo:<owner/repo>` - Search in specific repository
- `state:open/closed` - Filter by issue state
- `author:<username>` - Filter by author
- `label:<name>` - Filter by label
- `language:<lang>` - Filter by repo language
- `comments:<n>` or `comments:><n>` - Filter by comment count    

### Searching Pull Requests

When user asks to find or search for pull requests:

```bash
# Search PRs across GitHub
gh search prs <query> [--limit <n>]

# Examples:
gh search prs "error handling" --limit 20
gh search prs "repo:vercel/next.js state:open" --limit 30
gh search prs "language:go is:merged" --limit 15
```

**Search qualifiers:**
- `repo:<owner/repo>` - Search in specific repository
- `state:open/closed/merged` - Filter by PR state
- `author:<username>` - Filter by author
- `label:<name>` - Filter by label 
- `language:<lang>` - Filter by repo language
- `is:merged/unmerged` - Filter by merge status    

### Viewing PR/Issue Details

After finding a PR or issue, view details:

```bash
# View issue/PR details
gh issue view <number> --repo <owner/repo>
gh pr view <number> --repo <owner/repo>

# View with comments
gh issue view <number> --repo <owner/repo> --comments
gh pr view <number> --repo <owner/repo> --comments
```

## Local Knowledge Base Workflow

### Querying About a Repo in KB

When user asks about a specific repository or project in the KB:
1. **Read CLAUDE.md** to understand what projects exist
2. **Locate the project directory** under `/Volumes/P7000Z/Work/github/`
3. **Explore the repo** using Read, Glob, or Grep tools as needed

### Cloning a New Repository

When user requests to clone a repository (e.g., "clone anthropics/anthropic-sdk-python"):

1. **Parse the repo**: Extract `owner/name` from user request
2. **Check if repo already exists**: Verify if the repository is already cloned in the KB directory
3. **Clone to KB directory**:

```bash
git clone https://github.com/<owner>/<name>.git/Volumes/P7000Z/Work/github/<name>
```

4. **Generate project description**: Read README or key files to understand the project
5. **Update CLAUDE.md**: Add entry for the new repo following the existing format:

```markdown
### [<name>](<name>)
Brief one-line description of what the project does.
Additional context if useful (key features, tech stack, etc.).
```

6. **Confirm completion**: Tell user the repo was cloned and where to find it

### Default Clone Location

If user says "clone X" without specifying a directory, default to`/Volumes/P7000Z/Work/github/`.

## CLAUDE.md Format

The catalog file follows this structure:

```markdown
# Claude Code 知识库
本目录包含X个GitHub项目,涵盖...领域概述。

---

## Category Name
### [project-name](project-name)

Brief description of the project.
```

Maintain categorization and consistent formatting when updating.

## Knowledge Base Maintenance

### Regular Updates

- **Update existing repos**: Periodically pull latest changes from remote repositories
- **Review catalog**: Ensure CLAUDE.md is up-to-date with accurate descriptions
- **Cleanup**: Remove outdated or unused repositories to keep the KB organized

### Troubleshooting

- **Clone failures**: Check network connection and GitHub authentication
- **gh CLI errors**: Verify gh is installed and authenticated
- **Path issues**: Ensure you're using Windows-compatible paths (`E:\Path\To\Repo`)

## Advanced Features

### Custom Search Aliases

Create custom aliases for frequently used search queries:

```bash
# Add to PowerShell profile
function gh-search-typescript {
    gh search repos "language:typescript $args" --limit 15
}
```

### Repository Templates

Create templates for common repository types to streamline adding new projects to the KB.

## Best Practices

- **Organize by category**: Group similar projects together in CLAUDE.md
- **Keep descriptions concise**: Use clear, one-line descriptions for each project
- **Include key metadata**: Add tech stack, star count, and other relevant info when useful
- **Document usage patterns**: Note how each repository is typically used in your workflow

Natural language understanding is enhanced with this knowledge base structure.
