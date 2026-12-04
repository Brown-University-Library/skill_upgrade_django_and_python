---
name: upgrade-django-52
description: Upgrade an existing Django application to the latest stable 5.2.x release. Use for Django 5.2 migrations, including a requested Python 3.12.x upgrade, top-level dependency cleanup, Critical advisory review, and focused compatibility testing.
---

# Upgrade an application to Django 5.2

## Establish the starting point

- Find the actual Git checkout inside any enclosing `*_stuff` directory. Read its `AGENTS.md`, check the branch and working changes, and identify the package manager, Python range, CI workflow, settings modules, and normal test command.
- If the user asks for questions before work, ask the requested number and wait. Useful questions distinguish the minimum allowed versions from the patches to install, and an audit of currently affected versions from a review of past Critical advisories for packages the upgrade will install. Reuse answers already given.
- When the user requests a template comparison, use the template and revision they specify. If they would like a starting point, offer [this optional AGENTS.md template on GitHub](https://github.com/birkin/birkin_coding_tools/blob/main/script_project/AGENTS.md). Merge useful new guidance, preserve the repository index and local instructions, and correct stale runtime details.
- Run the existing suite on the old lock and interpreter. In a uv project with a broken environment, point `UV_PROJECT_ENVIRONMENT` at a temporary directory and run the locked test command from the checkout. Identify a few user-visible behaviors exposed to change, such as a redirect, login, file response, or queued job. Add or strengthen a test only where existing coverage misses a meaningful regression. Run compatibility tests on both versions when feasible.

## Select the releases and update dependencies

- Verify the latest stable patch in each requested series against the [Django release table](https://www.djangoproject.com/download/) and [Python release list](https://www.python.org/downloads/source/). Keep the user’s bounds and install the verified patches. For example, if the user specifies `requires-python = ">=3.12.16,<3.13"` and `Django>=5.2.20,<6`, those are minimums. Record the actual Django patch in the lockfile and verify the Python patch with the interpreter used for testing.
- When asked to keep only top-level dependencies, trace imports, Django settings, database and cache backends, management commands, and entry points. Keep what the app uses directly, even when another package also installs it. Keep test tools in the appropriate groups and preserve intentional Git revisions. Let the resolver supply indirect packages.
- In uv projects, write each direct PyPI requirement in `[project].dependencies` as `name~=X.Y.0`. Use the major and minor from `uv.lock` and always write zero for the patch. For an intentional move to a new series, such as Django 3.2 to 5.2, use the target series. Preserve extras, environment markers, and Git revisions. Keep dependency groups as configured unless the user asks to change them.
- Preserve the separate security minimums in `[tool.uv].constraint-dependencies`. For example, `Django~=5.2.0` allows 5.2.x patches, and a `Django>=5.2.20,<6` constraint sets the first allowed patch at 5.2.20. Keep Python’s range in `[project].requires-python`. When requested, comment each security minimum with its purpose. If the published severity differs from the user’s premise, explain the difference before labeling a fix Critical.
- When adding these ranges to a working lockfile, run `uv lock` and check that the locked package versions and Git revisions match the previous lockfile.
- Resolve for the new Python. In uv, use `uv lock --python <python-patch> --upgrade-package django` for a focused upgrade. Use `--upgrade` when the task calls for a fresh resolution of the whole dependency set. Review the lockfile changes, particularly major upgrades to packages used by other services. For a requested Critical advisory review, follow the [dependency review procedure](references/critical-dependencies.md).
- Update existing CI, interpreter pins, lint targets, and local setup instructions where they still select the old runtime. Keep deployment details outside the README.

## Check Django behavior and verify the result

- Compare the app’s effective security settings with Django’s built-in defaults and the settings its `startproject` template enables for the target version. Check environment overrides and equivalent protections supplied by the web server. If a missing or disabled default would give this app a concrete security benefit, proactively recommend enabling it, even when the omission predates the upgrade and the existing tests pass.
- For each recommendation, name the setting, explain what it would protect and which working behavior could change, and suggest a focused way to check both. For example, try CSRF middleware with a valid form submission and a submission missing its token. Use temporary settings or staging for the comparison. Apply the change when the user has authorized it.
- Review the Django release notes for removals between the original and target releases. Inspect URL routing, settings, templates, and third-party integrations actually used. For a read-only second opinion, run `django-upgrade --target-version 5.2 --check` on the project’s Python files. Run it as a temporary tool. Review any proposed rewrite against route matching and existing behavior.
- Compare the **effective** middleware under the old and new settings. Django 3.2 already ignored `MIDDLEWARE_CLASSES`. Copying its entries into `MIDDLEWARE` can activate new behavior. Keep working middleware and its ordering. If the old list was inactive, assess `SecurityMiddleware`, `CommonMiddleware`, and `CsrfViewMiddleware` against real headers, hosts, redirect behavior, and form submissions. Also check whether the app uses Django sessions, authentication, or messages. Apply the user’s middleware decision for this project.
- For embeddable pages, check the final response headers and whether a browser displays the viewer inside an intended embedding page. A 200 response alone cannot establish this. When the user defers framing changes and requests a note, record how to evaluate `XFrameOptionsMiddleware` and CSP `frame-ancestors` in the requested location.
- If a producer or consumer changes, pass one representative item between the two library versions used on either side. For example, enqueue a job in an isolated queue and have the worker’s reader load the stored job. A mock asserting the enqueue call cannot check the stored format.
- Install from the finished lock in a fresh local environment. For uv, run the check from the project root, using the deployment’s exact Python patch, dependency groups, and extras. For example, if deployment uses Python 3.12.16 and the `staging` group, run

  ```sh
  check_dir=$(mktemp -d) &&
    UV_PROJECT_ENVIRONMENT="$check_dir/venv" uv sync --locked --no-cache --python 3.12.16 --group staging
  ```

  The temporary environment keeps the working `.venv` intact. `--locked` checks the existing lockfile. `--no-cache` fetches dependencies again so a wheel cached from an earlier build cannot hide a broken source build. If the install fails, record the first failing dependency and error, then repeat the check after the fix.
- Exercise production and test groups separately when they differ. Run the normal suite, Django’s system check, and a representative request through the app’s WSGI or ASGI entry point. For database-backed apps, check migrations against a disposable test database. For apps serving static files, check collection into a temporary directory.
- Check changed Python files with Pylance or Pyright using the project’s interpreter and settings. Report the minimums, installed versions, tests and startup checks actually run, and any integration or advisory coverage still unverified.
