# CDL Assistant for Claude

Read-only Snowflake access with IAG Transform branding, inside Claude Code. Ask
questions about your data in plain English and get answers, charts, and on-brand
documents. Only `SELECT` queries ever run.

## Install — download one file

1. Open the **[latest release](https://github.com/IAG-Ent/CDL-Assistant/releases/latest)**
   and download **`cdl-assistant.zip`** (sign in with your IAG GitHub SSO if prompted).
2. Unzip it somewhere stable, e.g. `C:\Tools\cdl-assistant`.
3. Run setup from inside the unzipped folder:
   - **Windows (PowerShell):** `.\setup.ps1`
   - **Mac / Linux:** `./setup.sh`
4. Open Claude Code in the folder (`claude`) and ask: `list the tables`.
   The first query opens your Snowflake SSO login.

**Prerequisite:** Claude Code installed (the `claude` command).
Windows: `irm https://claude.ai/install.ps1 | iex` — Mac: `curl -fsSL https://claude.ai/install.sh | bash`

Setup installs `uv`, dependencies, and the IAG Transform brand skill, registers
the read-only Snowflake connection, and asks for your Snowflake details
(account, user, role, warehouse, database, schema). Authentication is SSO — no
password is stored.

## Updating

Download the latest release and re-run setup. Your local `.env` (credentials) is
never touched.

---
*Maintainer: Madhu Bhardwaj — madhusudan.bhardwaj@iairgroup.com*
