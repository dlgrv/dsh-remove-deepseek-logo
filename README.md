# dsh-remove-deepseek-logo

![before and after](docs/preview.png)

A DeepSeek Harness (DSH) plugin that removes the logo, brand name, version string,
and the conversation hero fish from the sidebar. The logo row collapses completely,
so the sidebar starts at the New Session button.

## Install

```sh
npm i dsh-remove-deepseek-logo
```

or in DSH: **Settings → Plugins → Add plugin** → `dsh-remove-deepseek-logo`

or from source: `github:dlgrv/dsh-remove-deepseek-logo`

Then add `dsh-remove-deepseek-logo` to `dsh.profile.bundles` in your profile's
`package.json` and restart DSH.

## How it works

- Collapses the sidebar logo row and hides the conversation headline only
  when it contains the hero fish. No brand slots are replaced.

The plugin changes nothing on the host side: no model requests, sessions, or
tools are affected.

## Compatibility

Previously tested on DSH 0.2.2-rc.5. CSS selectors checked against the DSH
0.3.0-rc.1 Desktop bundle.

## Development

```sh
npm test
```

## Uninstall

Toggle the bundle off on the Plugins page and remove the package. The original
branding returns after a restart.

## License

MIT
