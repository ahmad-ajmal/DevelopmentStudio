# Pinned framework distributions
The four .tgz files are deliberate, bundled dependencies, not local runtime data.
Source: https://github.com/CraftOS-dev/Agent-App
Revision: ba5eb5ea848d90d6a3d07d25c5e5790fd5383a7d (the revision CraftBot bundles)
Licence: MIT (licence texts are included in the distributions).
SHA-256: SHA256SUMS; npm also checks the package-lock integrity values.
Packages: @a2app/rules 0.2.1, @a2app/sdk 0.2.1, @a2app/adapter-core 0.2.1, agent-app-framework 0.2.5.
Built from that revision with its own build and pack scripts (pnpm 9.15.0, frozen lockfile, no install scripts). The CLI's files match CraftBot's bundled distribution of the same revision.
server.mjs, a2app-update.js and a2app-account.html are byte-identical to that revision's standard blueprint-react-node, as its installer and adapter-sync write them.
Earlier releases pinned revision 5e9c7a1e28fd4742cbb49e49188d63031f35c145 (0.1.0-alpha.0). CraftBot's installer replaced server.mjs with its newer blueprint, which needs adapter-core 0.2.x, so those installs could not start.
