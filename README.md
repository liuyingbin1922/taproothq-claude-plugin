# Taproot plugin for Claude

Taproot helps Claude search live tech jobs straight from company career boards and other attributed sources, find remote roles with visa sponsorship, tailor a CV against a specific vacancy, and keep an application tracking board up to date.

## What you can do with it

Ask Claude in natural language to:

- Find remote backend or design roles in Europe, filter by stack or salary, and get a shortlist with direct links.
- Search specifically for roles tagged with visa sponsorship and compare location or time-zone fit.
- Check whether shortlisted postings are still open before spending time on an application.
- Save jobs, update your application stages, and create a tailored CV for a vacancy using your real experience.

The plugin bundles three workflow skills (job search, remote and visa fit, and CV plus tracking) and connects to Taproot's hosted remote MCP server over streamable HTTP. It runs no local scripts, installs no packages, and reads no environment variables or files from your machine.

## Setup and authentication

1. Add this plugin from Claude's plugin directory, or load it directly in Claude Code from a local checkout.
2. Connect the bundled Taproot connector. Claude opens a browser window for OAuth 2.0 sign-in with PKCE to `https://taproothq.work`; sign in with your Taproot account (or create a free account) and approve access.
3. Start asking job search questions. Searching and browsing open postings are free; AI actions such as CV tailoring draw on your Taproot plan's daily allowance.

If your Claude surface also has a separately added Taproot connector, use one connection so tools are not duplicated.

## Data handling and privacy

All MCP requests go only to Taproot's own first-party endpoint at `https://taproothq.work/api/v1/mcp`. When tools are called, Claude sends the tool arguments (such as search keywords, filters, job slugs, CV edit instructions you asked for, or CV text you choose to add) to Taproot's servers so they can be answered. Account data such as your profile, CV copies, and tracked jobs is stored in your Taproot account so features like the tracking board and alerts work across devices. The plugin files themselves store nothing, keep no telemetry keys, and send nothing to third-party endpoints.

Read the full privacy policy at https://taproothq.work/privacy and terms at https://taproothq.work/terms. For support or review contact, use https://taproothq.work/support.
