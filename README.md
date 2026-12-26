# netmapper-catalog

The future public list of extensions for
[NETMapper](https://github.com/NX1X/NETMapper). It will list first-party
extensions from NX1X LAB and community extensions from other authors.

> [!NOTE]
> **Status: planned, no code yet.** This repository holds the plan only.
> Everything here is a plan and can change.

## What it will be

- A list of entries, one per extension, kept in this repository.
- Each entry pins the image digest and the expected signer identity.
- The whole list is signed, so NETMapper can check it before it trusts it.
- The NETMapper website will show the list.

Community extensions stay in their authors' own repositories. The catalog
only lists them. An extension adds features and options to NETMapper Core.
It never replaces or changes a Core feature. Extensions are free.

## When

The catalog is planned for **NETMapper 1.1**, after 1.0. Until then, the
[Extensions page](https://netmapper.nx1xlab.dev/extensions) on the website
shows what is planned. [docs/PLAN.md](docs/PLAN.md) has the scope, the
phases and the open questions.

## Links

- NETMapper Core: <https://github.com/NX1X/NETMapper>
- Website: <https://netmapper.nx1xlab.dev>
- Roadmap: <https://netmapper.nx1xlab.dev/roadmap>

## Questions and ideas

Issues are off in this repository. For questions and ideas, open an issue in
[NX1X/NETMapper](https://github.com/NX1X/NETMapper/issues).

## License

[Apache-2.0](LICENSE). This covers the files in this repository: the
catalog data, the scripts and the docs. Each listed extension keeps its own
license. The listing terms for authors and users come before the catalog
opens.
