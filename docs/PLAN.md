# Plan: the NETMapper extension catalog

This is a plan, not a promise. No code exists yet. The design, the phases
and the versions can change before and during the work.

## Scope

The catalog will be a public, signed list of NETMapper extensions. It will
hold:

- **Entries:** one file per extension, with its name, author, version,
  source link, image digest, expected signer identity and requested
  permissions.
- **A signed index:** all entries in one file, with a signature made by the
  release workflow of this repository.
- **A signed revocation list:** extensions or versions that must not be used
  any more, with a reason.

The catalog lists first-party extensions from NX1X LAB and community
extensions. Community extensions stay in their authors' own repositories.

Not planned: a web service, user accounts or downloads hosted here. The
catalog is a list of files.

## Design principles

1. **Pinned by digest.** Each entry pins the exact image digest. A tag is
   only for display.
2. **Known signer.** Each entry names the expected signer identity. An
   install checks the image signature against that identity.
3. **Signed index.** NETMapper and the CLI check the signature of the index
   before they trust it.
4. **The website is only a viewer.** The website shows the list. The trust
   comes from the signatures, not from the website.
5. **Off by default.** The catalog tab inside NETMapper and the revocation
   check are off by default. They make a network request, so the admin
   turns them on.
6. **Honest permissions.** Each entry shows which data an extension reads and
   which hosts it may contact.
7. **No silent updates.** An update that asks for new permissions needs new
   approval from the admin. A new signer identity counts as a new extension.

## How an extension gets listed (planned)

1. The author opens a pull request with the entry.
2. Automatic checks run. The manifest must be valid, and the signature must
   match the declared identity. An SBOM must exist, and a vulnerability scan
   must find no critical or high findings.
3. A person reviews the entry. Do the permissions match the purpose?
4. After the merge, the release workflow signs the new index.
5. The website rebuilds from the index.

The proposed listing rule: only extensions with public source code under an
OSI-approved license.

## Trust levels (planned)

| Level | Meaning |
|---|---|
| First-party | Built and signed by NX1X LAB. |
| Reviewed | Listed in the catalog after review. |
| Unlisted | Installed by hand, not in the catalog. Off unless the admin allows it. |

## Phases

| Phase | What | Planned for |
|---|---|---|
| Before the catalog | The website Extensions page shows the planned first-party extensions. | Now |
| Extension preview | Extensions in their own container, installed by hand. No catalog yet. | NETMapper 0.6.0 |
| Catalog opens | Signed index, revocation list, website pages, an optional catalog tab in NETMapper, review process, updates with a list of changed permissions | NETMapper 1.1 |

## What users can expect

- Nothing to install yet. This repository has no entries.
- When the catalog opens, you can find, check, install, update and remove an
  extension without help.
- A revocation can turn off a harmful extension on installs that have the
  revocation check on.

## Open questions

- The listing terms for authors and users. They come before the catalog
  opens.
- The license for the catalog data.
- The exact file format of an entry and of the index.
- How long the cooldown is before NETMapper offers an update. The current
  proposal is 7 days, with an exception for security fixes.
- When a second reviewer joins, so that each change needs two people.
