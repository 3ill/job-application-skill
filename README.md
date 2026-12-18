# Job Application Skill

![Agent Skills](https://img.shields.io/badge/format-Agent%20Skills-2563eb)
![Platforms](https://img.shields.io/badge/agents-Codex%20%7C%20Claude%20Code%20%7C%20Hermes%20%7C%20Pi-4f46e5)
![Workflow](https://img.shields.io/badge/workflow-review%20before%20sending-15803d)

A reusable [Agent Skill](https://agentskills.io/) for researching Ireland-based healthcare and life-science opportunities, assessing role fit, preparing tailored applications, and maintaining a job-search tracker.

## At a glance

| Label | Details |
| --- | --- |
| **Skill name** | `job-application` |
| **Category** | Job search and application support |
| **Primary location** | Cork and Munster, then other locations in Ireland |
| **Format** | Portable `SKILL.md` with YAML frontmatter |
| **Supported agents** | OpenAI Codex, Claude Code, Hermes Agent, Pi |

## What it does

- Finds current Ireland-based vacancies and records their sources and dates.
- Compares role requirements with the applicant's documented experience and qualifications.
- Prepares role-specific CVs, cover letters, and application answers using supported facts.
- Maintains application, contact, and interview records in the job-search tracker.
- Requires the applicant to review and approve any employer contact or application before it is sent.

## Repository contents

| File | Purpose |
| --- | --- |
| [`SKILL.md`](SKILL.md) | Workflow, applicant-evidence rules, privacy guidance, and tracker conventions. |
| [`agents/openai.yaml`](agents/openai.yaml) | OpenAI display name, short description, and suggested prompt. |

The skill instructions refer to applicant-specific source documents and tracker files. Keep those materials in the workspace where the agent is expected to work; they are not included in this repository.

## Installation

### 1. Get the skill files

Clone this repository or download it, then change into the repository directory:

```sh
git clone <repository-url> job-application-skill
cd job-application-skill
```

Replace `<repository-url>` with the URL of this repository. The instructions below assume the repository directory is named `job-application-skill` and contains `SKILL.md` at its root.

### 2. Install in OpenAI Codex

For your user account, copy the skill into Codex's shared Agent Skills directory:

```sh
mkdir -p ~/.agents/skills/job-application
cp SKILL.md ~/.agents/skills/job-application/SKILL.md
```

Start or restart Codex if the skill does not appear, then invoke it by name, for example:

```text
$job-application Find suitable healthcare jobs in Ireland and update my tracker.
```

For a project-only installation, copy the skill to `<project>/.agents/skills/job-application/SKILL.md` instead.

### 3. Install in Claude Code

For your user account, install it in Claude Code's personal skills directory:

```sh
mkdir -p ~/.claude/skills/job-application
cp SKILL.md ~/.claude/skills/job-application/SKILL.md
```

For a project-only installation, use `<project>/.claude/skills/job-application/SKILL.md`. Open a new Claude Code session and ask it to use the `job-application` skill. Claude Code can also load skills automatically when a request matches the skill description.

**Claude app (claude.ai):** Claude Code's filesystem install is separate from uploading a custom skill to Claude's web app. To use it in the web app, package the skill folder as a ZIP and upload it from the Skills settings, where custom skills are available for your account.

### 4. Install in Hermes Agent

Install it in Hermes' personal skills directory:

```sh
mkdir -p ~/.hermes/skills/job-application
cp SKILL.md ~/.hermes/skills/job-application/SKILL.md
```

Start a new Hermes session and confirm it is listed:

```sh
hermes skills list
```

You can then invoke `/job-application` or ask Hermes to use the skill. Alternatively, configure Hermes to scan a shared skills directory such as `~/.agents/skills` in `~/.hermes/config.yaml` under `skills.external_dirs`.

### 5. Install in Pi

Pi supports the shared Agent Skills directory. Install the skill there for your user account:

```sh
mkdir -p ~/.agents/skills/job-application
cp SKILL.md ~/.agents/skills/job-application/SKILL.md
```

Start Pi and use `/job-application` or ask Pi to use the skill. For a Pi-only installation, copy it to `~/.pi/agent/skills/job-application/SKILL.md`. Project-scoped skills can be placed in `<project>/.agents/skills/job-application/SKILL.md` (after trusting the project) or `<project>/.pi/skills/job-application/SKILL.md`.

## Use the skill

Open the assistant in the directory containing the applicant's working documents and make a specific request, such as:

> Use the job-application skill to find current clinical research roles in Cork, assess my fit, and record sourced vacancies in my tracker.

The skill prioritizes Cork and Munster, verifies vacancy details against current sources, and keeps employer directories separate from claims about live vacancies. Review the guidance in `SKILL.md` before using it with personal career documents.

## Privacy and review

- Treat CVs and registration evidence as sources to verify, not permission to repeat every detail.
- Do not expose passport or immigration-document data by default.
- Do not claim qualifications, registration, work authorization, or competencies without current supporting evidence.
- Drafting is allowed; sending an email or submitting an application requires explicit applicant approval after review of the final material and destination.

## Updating

Pull the latest repository changes, then copy the updated `SKILL.md` into the same agent skill directory used during installation. Restart or open a new agent session if the update is not picked up.

## Sources

Platform installation paths can change. Refer to the official documentation for current details:

- [Codex: Skills](https://developers.openai.com/codex/skills)
- [Claude Code: Extend Claude with skills](https://docs.anthropic.com/en/docs/claude-code/skills)
- [Hermes Agent: Skills system](https://hermesagent.com/docs/user-guide/features/skills)
- [Pi: Skills](https://github.com/badlogic/pi-mono/blob/main/packages/coding-agent/docs/skills.md)
