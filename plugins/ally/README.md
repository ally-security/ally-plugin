# Ally Security

Connect Claude Code or Codex to Ally to review tabletop reports, check recording
processing, browse scenario templates, and prepare Quest exercises. Sign in
through the client's OAuth prompt with your Ally account. Customer tools require
a paid workspace or active trial. Your role in each workspace determines what
you can read and change.

Start with “List my Ally organizations” or “Show the latest tabletop reports
for my workspace.” To make a change, specify the workspace, record, and intended
edit. Restoring an entire report discards all of its corrections. Importing a
recording sends its URL and meeting details to Ally and starts processing.
Only provide recordings you are authorized to share.

The plugin connects to `https://api.app.ally.security/mcp`. Keep access tokens
out of prompts and configuration files. The bundled scenario validators run
locally with Node.js. Creating and editing reusable global templates requires
separate scenario management permission.

See the [installation guide](https://github.com/ally-security/ally-plugin#readme)
or contact [Ally support](mailto:support@ally.security).
