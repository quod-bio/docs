# Quod docs

Source for [docs.quod.bio](https://docs.quod.bio), built with [Mintlify](https://mintlify.com).

## Preview locally

```sh
npx mint dev
```

Open <http://localhost:3000>. Before opening a pull request, run:

```sh
npx mint validate
npx mint broken-links --check-anchors
```

## Editing

- `style.css` holds the Quod Design System 1.0 styling (Mintlify loads it automatically); `fonts/` self-hosts Archivo, Newsreader and IBM Plex Mono. It targets Mintlify's markup, so look at both themes after upgrading `mint`.
- `docs.json` holds the theme and navigation. Every page listed there is an `.mdx` file with `title` and `description` frontmatter.
- The source of truth is [`quod-bio/quod`](https://github.com/quod-bio/quod): `spec/SPEC.md`, `cli/src/`, `page/src/` and `python/src/`. Verify commands, flags, signatures and fields there.
- Upload limits belong to hosted `quod.bio` publishing only. The open standard has no size limit.
- Drop the npm pre-release notice in `quickstart.mdx` once `quod-bio` is on npm (Gate 4), and the PyPI one in `python/sdk.mdx` once it is on PyPI.

## Licence

These docs are licensed [CC BY 4.0](LICENSE). The fonts keep their own licences, in [`fonts/`](fonts/).
