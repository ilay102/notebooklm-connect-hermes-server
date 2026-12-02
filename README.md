# NotebookLM Headless Login

> A virtual-display workflow for signing in to notebooklm-py on a headless Linux host using Xvfb, noVNC, and Playwright.

This guide documents one browser-based login path for a server without a physical display. Current notebooklm-py releases also document [workstation login and headless-server cookie transfer](https://github.com/teng-lin/notebooklm-py/blob/main/docs/installation.md#d-headless-server-or-ci).

## When this workflow is useful

In some headless or non-interactive setups, a browser-based login can fail to start a display or wait for an ENTER keypress that the shell cannot provide. The workflow below supplies a virtual display, lets you complete Google sign-in through a private SSH tunnel, and saves the browser state after an authentication check.

## Prerequisites

- A Linux VPS with a non-root user, SSH access, and sudo access for package installation.
- pipx and the browser extra (`pipx install "notebooklm-py[browser]"`).
- A Google account with access to NotebookLM.
- Port 6080 kept **closed to the public internet**. noVNC and its VNC backend will listen on localhost only.

## 1. Install browser and display dependencies

```bash
~/.local/share/pipx/venvs/notebooklm-py/bin/python -m playwright install chromium
~/.local/share/pipx/venvs/notebooklm-py/bin/python -m playwright install-deps chromium
sudo apt-get install -y x11vnc xvfb novnc websockify
```

The first command installs Chromium for the pipx environment. The second may request sudo privileges for Linux system libraries.

## 2. Start a localhost-only virtual display

Run these commands on the VPS:

```bash
Xvfb :1 -screen 0 1280x1024x24 &
x11vnc -display :1 -forever -nopw -listen 127.0.0.1 -xkb &
websockify --web /usr/share/novnc/ 127.0.0.1:6080 127.0.0.1:5900 &
```

The VNC server has no password, so **do not expose either port**. Both listeners are bound to localhost, and access is provided through SSH.

From your own computer, open an SSH tunnel and keep it running while you sign in:

```bash
ssh -L 6080:127.0.0.1:6080 user@<YOUR_SERVER_IP>
```

Then open this URL in your local browser:

```text
http://127.0.0.1:6080/vnc.html?autoconnect=true
```

You should see the virtual desktop. The Chromium window appears when the script below starts.

## 3. Save and verify the browser session

Save the following as `/tmp/auto_save_session.py` on the VPS:

```python
import json
import os
import shutil
import subprocess
import time
from pathlib import Path

from playwright.sync_api import sync_playwright

base = Path.home() / ".notebooklm" / "profiles" / "default"
profile_dir = base / "browser_profile"
storage_path = base / "storage_state.json"
notebooklm_cli = shutil.which("notebooklm")

if notebooklm_cli is None:
    raise SystemExit("notebooklm is not on PATH; check the pipx installation.")

base.mkdir(mode=0o700, parents=True, exist_ok=True)

with sync_playwright() as playwright:
    context = playwright.chromium.launch_persistent_context(
        str(profile_dir),
        headless=False,
    )
    page = context.new_page()
    page.goto("https://notebooklm.google.com/")

    print("Complete Google sign-in in the tunneled noVNC browser.")
    while True:
        # The page URL and title are only a candidate signal, not proof of login.
        if page.url.startswith("https://notebooklm.google.com/") and "Sign in" not in page.title():
            context.storage_state(path=str(storage_path))
            os.chmod(storage_path, 0o600)

            probe = subprocess.run(
                [notebooklm_cli, "auth", "check", "--test", "--json"],
                capture_output=True,
                text=True,
                timeout=30,
            )
            try:
                result = json.loads(probe.stdout)
            except json.JSONDecodeError:
                result = {}

            checks = result.get("checks", {})
            if probe.returncode == 0 and result.get("status") == "ok" and checks.get("token_fetch") is True:
                print(f"Authenticated session saved to {storage_path}")
                break

        time.sleep(3)

    context.close()
```

Run it with the virtual display set:

```bash
DISPLAY=:1 ~/.local/share/pipx/venvs/notebooklm-py/bin/python /tmp/auto_save_session.py
```

Complete the Google sign-in in the noVNC browser. The script checks authentication through the CLI before reporting success.

**Treat `storage_state.json` as a credential.** It may contain cookies that can be used to access your account. Keep it owner-readable only; never commit, share, or log it.

## 4. Verify access

```bash
notebooklm auth check --test --json
notebooklm list
```

The authentication check should report `"status": "ok"` and `"token_fetch": true`. The list command should return your accessible notebooks.

## Optional: install the NotebookLM skill

```bash
notebooklm skill install
```

This command installs NotebookLM CLI guidance for compatible agent environments, including Claude Code.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Xvfb cannot start on display :1 | Check whether an Xvfb process already owns :1. Remove a lock file only after confirming no process is using it, or choose another display number. |
| noVNC does not connect | Keep the SSH tunnel open and confirm both local listeners are running. Do not open port 6080 publicly. |
| Authentication check does not pass | Wait for the authenticated NotebookLM interface to load fully, then retry the check. A URL or page title alone does not establish login. |
| Session expires later | Repeat the sign-in flow and verify it again. |

## How it works

```text
Local browser
    │  SSH tunnel to localhost:6080
    ▼
noVNC / websockify
    │  localhost VNC connection
    ▼
x11vnc → Xvfb :1 → Chromium / Playwright
                         │
                         ▼
                  Google sign-in
                         │
                         ▼
           storage_state.json (0600)
                         │
                         ▼
             notebooklm auth check --test
```

## License

Licensed under the MIT License. See [LICENSE](LICENSE).
