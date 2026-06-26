# Integra Markets SDKs

Official client libraries for the
[Integra Markets API](https://docs.integramarkets.app) — commodity-aware
sentiment analysis and prediction-market connectors.

```bash
# Python
pip install integra-markets

# TypeScript / JavaScript
npm install @integra-markets/sdk
```

Both clients are auto-generated from the API's OpenAPI spec, then
metadata-hardened and shipped via the GitHub Actions workflow in
`.github/workflows/publish-sdks.yml`.

## Repository layout

```
python/        Python client (PyPI: integra-markets)
typescript/    TypeScript client (npm: @integra-markets/sdk)
```

Each subdirectory is a standalone, publishable package. See
[`python/README.md`](python/README.md) and
[`typescript/README.md`](typescript/README.md) for usage docs.

## Release process

1. Bump the version in three places (must match):
   - `python/setup.py` → `VERSION = "x.y.z"`
   - `python/pyproject.toml` → `version = "x.y.z"`
   - `typescript/package.json` → `"version": "x.y.z"`
2. Commit, push, then:
   ```bash
   git tag sdk-v0.x.y
   git push origin sdk-v0.x.y
   ```
3. The publish workflow verifies the tag matches the package version
   and publishes both packages in parallel.

## Source of truth

These SDKs are regenerated from the API spec in the Integra Markets
backend repository. Hand-edits to the generated files (`python/integra_markets/`,
`typescript/src/`) get overwritten on the next regeneration — make
non-generated changes (metadata, README, workflow, license) at the
repo root or in `*.md` files only.

## License

Apache-2.0. See [LICENSE](LICENSE).

## Links

- API documentation: <https://docs.integramarkets.app>
- Main product site: <https://integramarkets.app>
- Issues: <https://github.com/Centori/integra-markets-sdk/issues>
