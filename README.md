# Quod docs

Source for [docs.quod.bio](https://docs.quod.bio), built with [Mintlify](https://mintlify.com).

## Preview locally

```sh
npx mint dev
```

Open <http://localhost:3000>. Before opening a pull request, run:

```sh
npx mint validate
npx mint broken-links
```

## Editing

- `docs.json` holds the theme and navigation. Every page listed there is an `.mdx` file with `title` and `description` frontmatter.
- The source of truth is [`quod-bio/quod`](https://github.com/quod-bio/quod): `spec/SPEC.md`, `cli/src/` and `page/src/`. Verify commands, flags and fields there.
- Upload limits belong to hosted `quod.bio` publishing only. The open standard has no size limit.
- Drop the pre-release notices once `quod-bio` is on npm (`quickstart.mdx`) and hosted sign-in is live (`publishing/quod-hosted.mdx`).
