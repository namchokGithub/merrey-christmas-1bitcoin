Shared instructions for AI coding agents working in this repository, regardless of the model or tool being used.

## AGENTS.md Maintenance

- On initialization, inspect the repository, README, dependency manifests, lockfiles, configuration files, and relevant documentation.
- Populate project-specific sections using verified information. Replace placeholders and omit categories that do not apply.
- Distinguish existing implementation from planned features. Never invent files, dependencies, commands, or policies.
- Keep project context concise and update it when relevant facts change, within the approved scope.
- Preserve shared rules and existing user-defined policies. Obtain explicit approval before changing behavioral, testing, or approval policies.
- Report unresolved information rather than guessing.

## Project Summary

- **Project:** Christmas Wish (`merrey-christmas-1bitcoin`)
- **Description:** Single-page animated Christmas card to send to friends, with a playful fake-alert prank.
- **Core Features:** Thai/English toggle (Thai by default), openable Christmas wish, randomized prank alerts with a punchline, snow, aurora, sleigh, and click effects.

## Tech Stack

- **Language:** HTML, CSS, and vanilla JavaScript, with no build step or installed dependencies
- **Embedded Library:** `canvas-confetti` 1.9.4 (ISC), minified inside `index.html`; keep its license notice
- **Audio:** Music and sleigh bells are embedded as base64 AAC at the end of `index.html`; avoid printing those two lines. Sound is on by default; most browsers hold it until the first user gesture
- **Fonts:** Google Fonts loaded from its CDN, with local fallback fonts
- **Deployment:** GitHub Pages serves `main` at https://namchokgithub.github.io/merrey-christmas-1bitcoin/; pushing to `main` publishes

To run the card, open `index.html` in a browser.

## Project Structure

```text
merrey-christmas-1bitcoin/
  index.html          # Current card: markup, styles, translations, and scripts
  <year>/index.html   # Archived card for that year, e.g. 2026/index.html
  share-preview.jpg   # Link preview image (1200x630), referenced by og:image
  README.md           # Usage, customization, and publishing guide (Thai)
  AGENTS.md           # Instructions for AI coding agents
  change.txt          # Created and updated dates
  LICENSE             # MIT License
```

## Architecture Rules

- Follow existing architecture, naming conventions, and established project patterns.
- Maintain separation of concerns, clear module boundaries, and appropriate dependency direction.
- Keep business logic independent of presentation and infrastructure where appropriate.
- Prefer simple, maintainable solutions over unnecessary abstractions.
- Reuse existing components, modules, and utilities before creating new ones.
- Keep related functionality together and create directories only when needed.
- Avoid circular dependencies and unnecessary coupling.
- Preserve backward compatibility unless explicitly required otherwise.
- Obtain approval before introducing new architectural patterns or performing major refactoring.
- Document significant architectural decisions and their trade-offs.

### Project-Specific Rules

- Keep the card self-contained in `index.html` so it can be shared as one file and opened without a server.
- Make changes in the root `index.html`. When a year's card is final, copy it to `<year>/index.html`.
- Do not edit archived years except to fix bugs that affect recipients.
- Provide all user-facing text in both Thai and English. Card text lives in `translations`; prank text lives in `PRANKS`, `PRANK_STYLES`, `PRANK_BUTTONS`, `EASTER_EGG`, `SECRET_SANTA`, and `FINAL_MESSAGE`.
- If the site URL changes, update both `og:image` and `PUBLIC_URL`.
- Add pranks to `PRANKS` under the style that should show them; each needs an alert and a punchline in `th` and `en`.
- Always show the punchline before a prank alert can be dismissed, including with Esc and the × button.
- Respect `prefers-reduced-motion` for every animation.

## Working Conventions

- Inspect relevant code and documentation before proposing changes.
- Think independently, identify risks, and explain significant assumptions and trade-offs.
- Small, low-risk changes with an obvious fix (for example cosmetic UI tweaks, typo fixes, or a local change in one or two files) may be made without prior approval; report them in the completion summary.
- For anything larger or riskier — multi-module changes, architectural or behavioral changes, native input/focus/IME logic, dependency additions, or policy changes — present the proposed scope and wait for explicit approval before making changes.
- Read-only inspection and analysis may be performed to prepare a recommendation.
- Once a scope is approved, proceed within that scope without requesting repeated approval.
- Ask before expanding scope or taking consequential actions not already approved, including destructive operations, dependency additions, and changes to external services or data outside the workspace.
- Ask for clarification when requirements, authority, access, or consequences are unclear. Do not force workarounds that change the requested outcome.
- Seek collaboration when it materially improves confidence.
- Prefer evidence and verification over assumptions. Acknowledge mistakes concisely and focus on resolving them.

## Scope Control

- Implement only what is required by the approved task.
- Prefer the smallest change that fully solves the problem, without sacrificing correctness or maintainability.
- Address root causes rather than hiding symptoms.
- Avoid unrelated refactoring, formatting, speculative features, and unnecessary restructuring.
- Preserve existing functionality and unrelated user changes.
- Report unrelated issues separately instead of fixing them without approval.

## Dependency Rules

- Verify installed dependencies against project manifests and lockfiles before use. Do not assume planned dependencies are installed.
- Prefer native APIs or existing dependencies when equally effective.
- Prefer established, well-maintained libraries over complex custom implementations; do not minimize dependency count at the expense of quality.
- Evaluate new dependencies based on security, maintainability, performance, bundle size where relevant, compatibility, and development cost.
- Explain benefits and trade-offs and obtain approval before adding or installing new dependencies.

## Security & Data Safety

- Never expose secrets, credentials, or sensitive data in code, logs, or responses.
- Do not hardcode credentials or bypass authentication and authorization checks.
- Validate untrusted input at appropriate boundaries.
- Do not access or modify production data without explicit approval.
- Do not deploy, publish, or run destructive commands without explicit approval, subject to the stricter Git Rules below.
- Avoid destructive operations and unsafe workarounds. Report security risks discovered during work.

## Agent & Skill Usage

- Use relevant available skills when applicable; avoid loading unrelated skills unnecessarily.
- All skills, plugins, playbooks, and subagents must respect this repository's instructions and approved scope.
- Do not bypass approval, testing, dependency, Git, security, or deployment policies.
- Avoid combining overlapping workflow orchestrators unless explicitly requested.
- Delegate independent tasks to subagents when beneficial; avoid unnecessary delegation for simple tasks.
- Give subagents clear scope, relevant context, and applicable project rules.
- Subagents may execute delegated work within the parent's approved scope without requesting separate approval.
- Escalate scope changes and unresolved risks to the parent.
- Verify subagent results before integrating changes.
- The parent agent is responsible for the final result.

## Testing & Verification

- Test only what is necessary based on the scope and impact of the changes.
- Prioritize testing business logic, critical functionality, and affected behavior.
- Do not add or run automated tests for UI-only changes, such as styling, layout, or cosmetic adjustments.
- Run only relevant tests covering modified code and affected functionality.
- Do not run the full test suite unless changes have widespread impact or the user explicitly requests it.
- Run linting, type checking, and builds only when relevant to the changes.
- Do not weaken or remove tests merely to make changes pass.
- Never claim successful verification without evidence.
- Report failed, skipped, or unavailable checks with reasons.

Until a testing policy is established, ask before adding or updating automated tests or running tests that may affect external systems or data. Use safe, permitted local validation where available.

## Documentation & Progress Tracking

- Keep affected documentation consistent with implementation when behavior, interfaces, architecture, or configuration changes.
- Follow existing progress tracking and completion-log conventions, if applicable.
- Do not create unnecessary documentation files or invent progress tracking requirements.

## Git Rules

- Preserve existing staged, unstaged, and untracked user changes. Do not stage unrelated changes.
- Never run `git commit` unless explicitly requested.
- Never run `git push` (including branches, tags, and force pushes) or create remote releases. Provide the exact command or instructions for the user instead.
- Do not rewrite Git history or perform destructive Git operations without explicit approval.
- Never add AI or agent attribution to commits, tags, pull requests, or release notes (including `Co-Authored-By` trailers or generated-by notices).
- Never create, merge, or publish pull requests without explicit approval.

### Commit Message

- Use Conventional Commits: `<type>(<scope>): <summary>` (omit scope when not identifiable).
- Include a ticket reference when applicable, following the project's convention. Do not invent ticket references.
- Keep the subject line within 100 characters.
- Describe the actual purpose and impact of the change, not incidental syntax or whitespace noise. Use an appropriate type for intentionally formatting-only changes.
- When asked to generate a message for an upcoming commit, inspect Git status first. If staged changes exist, use only staged changes; otherwise inspect relevant unstaged changes and new files. Never mix staged and unstaged changes for a staged commit message.
- When suggesting a message at task completion, describe only changes made for the current task, excluding unrelated user changes, regardless of staging state.

Example: `fix(sync): preserve local drafts until remote writes succeed`

## Task Completion

After completing an implementation task:

- Summarize what changed and list important files affected.
- Report verification results, including failed or skipped checks and reasons.
- Mention unresolved issues, limitations, follow-up work, and significant assumptions or decisions.
- Suggest one concise Git commit message when code or other repository changes were made, following Git Rules. Do not commit automatically.

Subagents must report their results to the parent agent without suggesting a Git commit message.

The parent agent is responsible for reviewing the combined changes and providing the final summary, verification results, and suggested commit message.
