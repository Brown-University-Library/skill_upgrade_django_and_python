# Upgrade a Django project to 5.2

## Brief overview

This skill helps a coding assistant upgrade an existing application to the latest stable Django 5.2.x release and check that its working features still behave as expected. You can also ask it to upgrade Python, simplify dependencies, and review the packages the upgraded app would install.

## More info

[Brief overview](#brief-overview) · [More info](#more-info) · [Local installation](#local-installation) · [Usage](#usage) · [Primary dependencies](#primary-dependencies)

Start with the [upgrade workflow](upgrade-django-52/SKILL.md). It calls for testing the original application first, checking the proposed changes with `django-upgrade`, and testing the upgraded app through its normal entry points. It also asks the assistant to recommend missing Django security defaults when they would benefit the app, explain what working behavior could change, and describe how to test the recommendation before enabling it.

The assistant checks the Git branch before editing and compares Django’s migration plan before and after the upgrade. If migrations are pending, the [migration walkthrough](upgrade-django-52/SKILL.md#check-whether-the-upgrade-requires-a-database-migration) explains how to rehearse them on a restored copy and verify the affected records. Projects that use MySQL can also use the [mysqlclient compatibility check](upgrade-django-52/references/mysqlclient-server-check.md) to test a candidate release before changing their dependency range.

The [Critical advisory review](upgrade-django-52/references/critical-dependencies.md) covers both the exact versions selected for the upgrade and earlier releases with published Critical advisories. That distinction matters when the latest version is already fixed but you want the package manager to keep a minimum version in place.

## Local installation

Use the entire [skill folder](upgrade-django-52/) or the [ZIP containing that folder](upgrade-django-52.zip). Keep `references/` beside `SKILL.md` so the assistant can follow its links. Installing the skill makes the instructions available. To run an upgrade, open the application you want to change.

| Where you want to use it | How to install it |
| --- | --- |
| Codex | Copy `upgrade-django-52/` into `$HOME/.agents/skills/` for personal use or into `.agents/skills/` in the application repository. If your Codex installation already uses `$CODEX_HOME/skills/` or `$HOME/.codex/skills/`, use that location for your personal copy. [Codex skills](https://developers.openai.com/codex/skills/) |
| Claude Code | Copy `upgrade-django-52/` into `$HOME/.claude/skills/` for personal use or into `.claude/skills/` in the application repository. [Claude Code skills](https://code.claude.com/docs/en/skills) |
| Claude web or desktop chat | Open **Customize → Skills**, choose **Upload a skill** from the add menu, upload `upgrade-django-52.zip`, and enable it. For work on a local checkout, open that checkout in a coding session with permission to edit and run tests. [Claude skill uploads](https://support.claude.com/en/articles/12512180-use-skills-in-claude) |

Create the destination directory if needed. If you already have a personal copy of the skill, compare the two before replacing it.

## Usage

Open the Django application repository and use `$upgrade-django-52` in Codex or `/upgrade-django-52` in Claude Code. A typical Codex request is shown below.

> Use $upgrade-django-52 to upgrade this application to the latest Django 5.2.x and Python 3.12.x. Keep only direct dependencies in the base list. Check the packages the new lockfile selects for a history of Critical advisories and add the applicable minimum versions. Run the existing tests and add a focused test if an important behavior is missing coverage.

If you already know a minimum version or an upper bound you need to support, include it in the request. The skill distinguishes that requirement from the exact patch installed for testing.

If you’d like the assistant to review your project’s `AGENTS.md`, you can supply your own template or use [this optional AGENTS.md template on GitHub](https://github.com/birkin/birkin_coding_tools/blob/main/script_project/AGENTS.md) as a starting point.

## Primary dependencies

The skill consists of Markdown instructions and optional [Codex display metadata](upgrade-django-52/agents/openai.yaml). Copying or uploading it requires no Python packages. During an upgrade, the assistant uses the application’s package manager and test tools. It can run `django-upgrade` temporarily to check for suggested changes.
