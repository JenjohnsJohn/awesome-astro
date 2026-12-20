# awesome-astro

Astro resources and an evaluation exercise.

**Developer preview · MIT**

## Reference shelf

- [docs.astro.build](https://docs.astro.build/)
- [docs.astro.build/en/guides/content-collections](https://docs.astro.build/en/guides/content-collections/)
- [astro.build/integrations](https://astro.build/integrations/)
- [withastro/astro](https://github.com/withastro/astro)

## Practical comparison

Publish two validated Markdown posts and hydrate only a search box. Remove a required title to prove the build fails.

Compare shipped script size before and after adding the interactive island.

Record both implementations, input fixtures, exact versions and observed results in a pull request. The [resource file](resources.json) is searchable with `python3 check.py keyword`. Checks validate local formatting and README coverage. External availability and versions need separate review.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
