# Set up VideoFlow in Claude Code

In Claude Code, type:

```text
/plugin marketplace add mrcritical/videoflow-plugin
/plugin install videoflow@videoflow
```

Choose where to install it when Claude Code asks; installing it for
yourself is fine. If Claude Code says to run `/reload-plugins`, run it.

Type `/mcp`, select the VideoFlow server, and choose the option to sign in
(**Authenticate**). Sign in with Google using the account that will own
your flows.

Then ask Claude to set up VideoFlow for your site. Claude checks where you
left off, so you can say the same in a new chat at any point.

If your account is waiting for approval, watch your email. After approval,
reconnect VideoFlow: start a fresh Claude Code session so it loads every
tool, then ask Claude again.

After you confirm your notification inbox, go back to Claude and say so.
After you upload a recording, go back to Claude and say it's uploaded.
Claude adds the video to the flow and tells you what's next.
