# Development conventions

## Deployment portability

The blog is deployed in two environments:

- Production: https://bilinsun.github.io/
- Preview: https://bilinsun02.github.io/BilinSun.github.io-fork-/

Keep source files independent of the deployment hostname and base path, except where explicitly required (for example, links from the preview notice to production).

### URL conventions

- Use Jekyll's `relative_url` filter for internal navigation and local assets, e.g. `{{ '/assets/example.png' | relative_url }}`.
- Use Jekyll's `post_url` tag when referencing other blog posts, e.g. `{% post_url 2026-12-07-Agent-siphonophores %}`.
- Use `absolute_url` when a fully qualified URL is required, such as for social sharing or metadata.
- Leave external URLs and fragment-only links unchanged.
- Do not hardcode the deployment base path or use bare root-relative paths for internal links and assets.

## Publishing workflow

1. Commit changes to the development fork.
2. Inspect the deployed preview website, including affected navigation and assets.
3. Open a pull request against the production repository.
4. Merge after validation.

The preview notice and search engine directives are conditional on the deployment repository. Keep these conditions intact so that production does not display the preview notice or inherit its indexing restrictions.
