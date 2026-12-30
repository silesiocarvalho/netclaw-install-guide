# netclaw-install-guide

NETCLAW INSTALL STEPS (for use with Cisco CML)
==============================================

------------------------------------------------------------
STEP 0. PREREQUISITES
-------------------------------------------------------------
0.1 NODE v26.15.1 via nvm v0.42.0 (no sudo)
    a) Download this file:
         cd ~/Downloads
         curl -fsSL -o nvm-install.sh https://raw.githubusercontent.com/nvm-sh/nvm/v0.42.0/install.sh
    b) Run it:
         bash nvm-install.sh
    c) Open a NEW terminal, then:
         nvm install 26.15.1
         nvm alias default 26.15.1
    d) Check the version installed:
         node --version
         npm --version
         npx --version

0.2 PYTHON 3.12.13 via uv (no sudo)
         uv python install 3.12.13
         export NETCLAW_PY="$(uv python find 3.12.13)"
         "$NETCLAW_PY" --version
         "$NETCLAW_PY" -m pip --version

0.3 TSHARK 4.6.4 (needs sudo; you run this one)
         sudo apt install tshark
    If it asks "Should non-superusers be able to capture packets?", choose No.
         tshark --version
    Must be installed BEFORE selecting Packet Buddy. The installer does not install it.

0.4 HAVE READY
    - An Anthropic API key (create it at platform.claude.com)
    - CML URL, username, password (a dedicated CML user)
    - Whether the CML certificate is self-signed

------------------------------------------------------------
STEP 1. GET THE CODE
------------------------------------------------------------
         git clone https://github.com/automateyournetwork/netclaw.git
         cd netclaw
         ./scripts/install.sh

------------------------------------------------------------
STEP 2. CONFIGURE .env
------------------------------------------------------------
         cp .env.example .env
    Edit .env. Uncomment and set these exact names:
         CML_URL=https://<your-cml-host>
         CML_USERNAME=<dedicated cml user>
         CML_PASSWORD=<password>
         CML_VERIFY_SSL=false
         NETCLAW_USERNAME=<device user>
         NETCLAW_PASSWORD=<device password>
         NETCLAW_ENABLE_PASSWORD=<enable password>
         PYATS_TESTBED_PATH=./testbed/testbed.yaml

------------------------------------------------------------
STEP 3. SETUP
------------------------------------------------------------
         ./scripts/setup.sh
    Suggested answers: testbed mode = static; skip the testbed editor;
    CML = same values as .env, "Verify SSL certificate?" = no.

------------------------------------------------------------
STEP 4. START AND TEST
------------------------------------------------------------
         openclaw tui --session netclaw-cml
    Or with a first message:
         openclaw tui --session netclaw-cml --message "List the labs on my CML server."
    Test: "List the labs on my CML server."

------------------------------------------------------------
UNINSTALL
------------------------------------------------------------
1. Remove OpenClaw's service and data:
         openclaw uninstall --all

2. Remove the command, the link and the repo:
         npm uninstall -g openclaw
         rm ~/.local/bin/netclaw
         rm -rf /home/silesio/netclaw/netclaw

3. Delete these two lines from ~/.bashrc:
         # OpenClaw Completion
         [ -f "/home/silesio/.openclaw/completions/openclaw.bash" ] && source "/home/silesio/.openclaw/completions/openclaw.bash"
