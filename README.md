# CurseForge Studio

Independent Minecraft author workspace for macOS.

Our small, private team uses Studio to prepare Bedrock add-ons and Java mods. It puts the package, supported versions and release notes together so we can spot mistakes before a submission.

This public repository contains our project overview and the [website file](docs/index.html). The desktop application, credentials and team projects remain private.

## From draft to release

1. **Prepare.** Create a local Bedrock pack or bring in an existing Java mod project. Write the listing and create the public project through the official author dashboard.
2. **Check.** Inspect manifests, pack identifiers and loader metadata. Test the build in Minecraft and select compatible game versions.
3. **Review.** Check the intended file, channel and changelog. Studio compares the file fingerprint with the reviewed copy before uploading and records the outcome locally.

The included site has an interactive preview with sample data. Open [docs/index.html](docs/index.html) locally to explore how the release channel and manual hold affect a submission. The preview never connects to an account.

## API access and data handling

| Component | Purpose |
| --- | --- |
| Local dashboard | Prepare, inspect and review files on the operator’s Mac |
| MCP server | Provide project tools to the operator’s development assistant |
| Author Upload API | Look up game versions and submit authorized releases or file metadata edits |
| Requested catalog API | Read project details, download counts, file lists and changelogs for projects we manage |

We intend to request catalog data on demand during release reviews. The dashboard has no scheduled catalog crawl or persistent catalog cache. Optional local automation checks designated release folders or Git tags separately. We plan to confirm data-handling requirements before using catalog results with an assistant.

## Distribution and access

Studio is a noncommercial internal tool. We direct players to the original project pages on CurseForge. This website does not host, proxy or redistribute mods.

The operator stores credentials in macOS Keychain. This repository contains no credentials, live API requests, login forms or mod binaries.

This independent project is unaffiliated with CurseForge, Overwolf, Mojang and Microsoft.
