# Pinned framework distributions
The four .tgz files are deliberate, bundled dependencies, not local runtime data.
Source: https://github.com/CraftOS-dev/Agent-App
Release: agent-app-framework 0.2.6, downloaded from npm with `npm pack`. The built files of the CLI and of adapter-core match Agent-App main at e84031a59378385e22fd6426d6bad2a48777709d.
Licence: MIT (licence texts are included in the distributions).
SHA-256: SHA256SUMS; npm also checks the package-lock integrity values.
Packages: @a2app/rules 0.2.2, @a2app/sdk 0.2.2, @a2app/adapter-core 0.2.2, agent-app-framework 0.2.6.
CraftBot bundles CLI 0.2.5, whose size check allows a screen 5,000 characters. adapter-core 0.2.1 cut screens at 2,000, so that check refused the app; 0.2.2 serves the full 5,000.
server.mjs, a2app-update.js and a2app-account.html are byte-identical to that release's standard blueprint-react-node. An installer replaces them with its own toolkit's copies.
Earlier releases pinned revision 5e9c7a1e28fd4742cbb49e49188d63031f35c145 (0.1.0-alpha.0). CraftBot's installer replaced server.mjs with its newer blueprint, which needs adapter-core 0.2.x, so those installs could not start.
