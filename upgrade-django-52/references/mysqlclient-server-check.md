# Try a mysqlclient release on a server

Offer this as a command the maintainer can run under the account and with the client-library settings used for deployment. Check the [mysqlclient release history](https://pypi.org/project/mysqlclient/#history) during the upgrade. Start with the newest stable, non-yanked release allowed by the target Python, Django, and security requirements. Test the same exact version in each required environment.

If the installed client libraries in any required environment rule out that version, try the next newest eligible release, including earlier patches in the same series. Skip a series if its documented minimum client-library version rules it out. For a missing build tool, incorrect settings, or a connection failure unrelated to the client libraries, resolve the cause and retry the same release. Stop at the first exact release confirmed in every required environment. Until then, keep the project’s known working range, such as 2.1.x for a project that requires older client libraries.

Prepare the command for the checkout. Fill in its directory relative to the directory containing `.env`, the intended Python patch, and published, exact package versions. Check the launcher and settings for the settings module, how the app loads `.env` (including interpolation), and which database alias uses mysqlclient. Include any other packages imported by those settings using additional pinned `--with` options. If the app uses mysqlclient only through a different library, use the build and import portion below or adapt the connection check to that library.

For the Django example, confirm the intended database address and name locally from the deployment configuration. A settings module name and the MySQL backend alone can match multiple databases. Review any settings import code, connection hooks, and MySQL initialization commands before describing a connection as read-only. Use a read-only database account when available. Keep credentials and private target details out of shared output.

Run the adapted command from the directory containing `.env`.

```sh
uv run --directory '<checkout>' --no-project --isolated --no-python-downloads \
  --python '<python-patch>' --no-cache --no-binary-package mysqlclient \
  --with 'mysqlclient==<candidate>' --with 'Django==<django-version>' \
  --with 'python-dotenv==<dotenv-version>' python -B - <<'PY'
import os
from importlib.metadata import version

from MySQLdb import _mysql

print("mysqlclient", version("mysqlclient"), "loaded with client library", _mysql.get_client_info(), flush=True)

from dotenv import load_dotenv
from django.conf import settings
from django.db import connections

expected_settings = "<settings-module>"
alias = "<database-alias>"
if not load_dotenv("../.env", override=True, interpolate=False):
    raise SystemExit("Could not load the expected .env")
os.environ.setdefault("DJANGO_SETTINGS_MODULE", expected_settings)
if os.environ["DJANGO_SETTINGS_MODULE"] != expected_settings:
    raise SystemExit("Unexpected Django settings module")
if settings.DATABASES.get(alias, {}).get("ENGINE") != "django.db.backends.mysql":
    raise SystemExit("Expected Django's mysqlclient backend for this alias")

connection = connections[alias]
try:
    with connection.cursor() as cursor:
        cursor.execute("SELECT FIND_IN_SET('NO_BACKSLASH_ESCAPES', @@SESSION.sql_mode)")
        row = cursor.fetchone()
        if row is None or row[0] is None:
            raise SystemExit("MySQL returned no SQL mode result")
        print("MySQL query succeeded. NO_BACKSLASH_ESCAPES is", "ON" if row[0] > 0 else "OFF")
finally:
    connection.close()
PY
```

uv uses the installed interpreter and temporary environments for this command. The shell needs no activation, and the project's `.venv`, dependency files, and lockfile stay as they are. uv may contact the package index. The cache and binary options force a fresh mysqlclient build against the libraries available to that account. For a build and import check alone, end the Python block immediately after the first `print` and omit the Django and python-dotenv requirements. That shorter check opens no database connection. [uv run options](https://docs.astral.sh/uv/reference/cli/#uv-run)

If the build fails, read the first compiler or package-discovery error. Missing headers or `pkg-config` can prevent a build. If the version line prints, the driver loaded its native client library. A later settings, network, or authentication failure leaves the database query unverified. If the query succeeds, either ON or OFF confirms that Django connected and read this session's setting. The query reads no application tables. Django can set connection options for this session when it opens the connection. Record the exact candidate and result for each server before reconsidering the dependency range. [mysqlclient build requirements](https://pypi.org/project/mysqlclient/) and [MySQL FIND_IN_SET](https://dev.mysql.com/doc/refman/8.4/en/string-functions.html#function_find-in-set)
