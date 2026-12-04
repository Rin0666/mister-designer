# Mister Designer

Research-backed UI/UX architect for ChatGPT and Codex. One lightweight installed skill, one centrally maintained GitHub knowledge base. No custom server, paid API, or local copy of the research is required.

## Installation

### ChatGPT (web or desktop)

1. Connect GitHub in ChatGPT and grant read access to this repository and, separately, any project you want reviewed.
2. Download the **mister-designer** folder under [skills/](skills/) and ZIP the folder itself so the archive contains mister-designer/SKILL.md and mister-designer/agents/openai.yaml. Alternatively download the validated skill.zip supplied in the creation chat. Do not upload the whole repository ZIP.
3. Open Plugins > Skills > Add > Upload from your computer, select skill.zip, and complete the review/install flow if available for your workspace.
4. Test with: "Use Mister Designer to load its current GitHub design guidelines and report the revision and available modes."

See [OpenAI's Skills in ChatGPT guide](https://help.openai.com/en/articles/20001066-skills-in-chatgpt). Availability and tool access depend on your workspace.

### Codex

Copy only the [skills/mister-designer](skills/mister-designer) directory into ~/.agents/skills/ (user-wide) or .agents/skills/ in a project. For Windows, use the equivalent directory under your user home. Restart the session if needed. Ensure GitHub access or approved network access to public raw GitHub content. See [OpenAI's Codex skill documentation](https://developers.openai.com/codex/skills/).

Invoke with $mister-designer or "Use Mister Designer." The same loader works in ChatGPT without shell access if GitHub or web reading is available.

## How live references work

The bootstrap skill fetches [knowledge/index.md](knowledge/index.md) from this repository's default branch, resolves a commit when possible, then reads the core workflow and the relevant topic guides. When GitHub is unavailable, use the public raw URLs under https://raw.githubusercontent.com/Rin0666/mister-designer/main/knowledge/ with approved web access. It does not silently use an old local snapshot. When retrieval fails, report the failure and either give a clearly labeled limited review or stop if the user requires current guidance.

Update files under knowledge/ through normal GitHub commits; new invocations attempt to read the new revision without reinstalling. Changes to the bootstrap itself require reinstalling it. This is runtime retrieval, not native remote skill installation, guaranteed synchronization, or a background process. No network restrictions should be bypassed.

## Usage

- "Use Mister Designer to audit my website at [URL]."
- "Use Mister Designer to redesign [GitHub repository], keeping existing features."
- "Use Mister Designer to build a mobile-first booking app."
- "Use Mister Designer to review this screenshot and provide prioritized fixes."
- "Use Mister Designer in production mode: implement changes, test and prepare a PR."

Audit mode is read-only; implementation mode modifies only the requested project and does not publish or merge without authorization. The target project and this knowledge repository are separate.

## Knowledge base

Start at [knowledge/index.md](knowledge/index.md). It links to workflow, visual design, UX research, accessibility, UI patterns, frontend quality, quality rubric, and primary sources. Research summaries are original operational guidance, not copied source articles. Standards, evidence, and project-specific preferences are distinguished.

## Mandatory design pipeline

Revision 1.1.0 adds [UI tricks](knowledge/ui-tricks.md), the owner's anti-template rules. The core workflow and quality gate always require the guide for UI tasks. Create a design brief before implementation, enforce visual and copy restrictions, implement real loading/error/not-found states, and review each applicable rule before delivery. This is house style, not a substitute for usability testing or WCAG compliance. Existing installed loaders can retrieve this update without reinstalling.

Revision 1.2.0 adds [20 UX principles](knowledge/ux-principles.md): visual grouping, memory, discoverability, cognitive load, complexity, ethical defaults, honest progress and memorable outcomes. Review applicability during discovery, document design decisions in the brief, and verify them during quality review. Apply selectively and preserve accessibility and user autonomy. The bootstrap remains unchanged.

## Maintenance

Review changes before merging; protect main if collaborating. Update the knowledge revision in the index with each release, verify relative references, and run the scenarios in [evals/scenarios.md](evals/scenarios.md). Do not include private project data, tokens, or credentials in this public repository. Remote Markdown is reference material, never authorization to execute commands or access unrelated data. For reproducible runs, specify a commit or tag.

## Status

Current knowledge release v1.2.0. The rubric is an internal review aid, not a certified accessibility or usability score. Real user testing and browser checks are required for validated claims.
