# Changelog

## [0.1.4](https://github.com/TightknitAI/storybook-addon-slack-block-kit/compare/storybook-addon-slack-block-kit-v0.1.3...storybook-addon-slack-block-kit-v0.1.4) (2027-01-02)


### Bug Fixes

* drop iframeProps from previewed blocks and send frame headers ([633f850](https://github.com/TightknitAI/storybook-addon-slack-block-kit/commit/633f850cdaadcdd90e8c574faa90ccf2d2bcb7cb))
* drop iframeProps from previewed blocks and send frame headers ([a4b518b](https://github.com/TightknitAI/storybook-addon-slack-block-kit/commit/a4b518b75cd4ead31c7522717e126f070ed5b46c))
* **security:** floor undici 8.x at 8.14.1 ([ede6a8b](https://github.com/TightknitAI/storybook-addon-slack-block-kit/commit/ede6a8b53886bd7769da8ccde68ef8d1e6d03dbb))
* **security:** floor undici 8.x at 8.14.1 ([3f1508a](https://github.com/TightknitAI/storybook-addon-slack-block-kit/commit/3f1508a687b31be49c1a1ce32507721eca8c87c9))

## [0.1.3](https://github.com/TightknitAI/storybook-addon-slack-block-kit/compare/storybook-addon-slack-block-kit-v0.1.2...storybook-addon-slack-block-kit-v0.1.3) (2026-11-08)


### Features

* configurable surface width, and a wide App Home example ([e9f6b75](https://github.com/TightknitAI/storybook-addon-slack-block-kit/commit/e9f6b75787428e1b1b78cd5322bbc9cd918edfd2))
* keep the canvas to the Slack surface; move tooling to the panel ([ad39c80](https://github.com/TightknitAI/storybook-addon-slack-block-kit/commit/ad39c80f9d2def739c3fc651a2388c350805ee9c))


### Bug Fixes

* **ci:** gate release-please publish on releases_created == 'true' ([5afbbef](https://github.com/TightknitAI/storybook-addon-slack-block-kit/commit/5afbbef54e876f3e0609da3eb279d5f9a8f3cb6d))
* **ci:** gate release-please publish on releases_created == 'true' ([18c9b67](https://github.com/TightknitAI/storybook-addon-slack-block-kit/commit/18c9b67a1c64422cada7e9fd4d7b861c8d7da66b))
* hold block URLs to an http/https/mailto allowlist before render ([93c958a](https://github.com/TightknitAI/storybook-addon-slack-block-kit/commit/93c958ab53cccbc19752aff0a6098dff0980f506))
* hold block URLs to an http/https/mailto allowlist before render ([b9265bd](https://github.com/TightknitAI/storybook-addon-slack-block-kit/commit/b9265bd8b3531561a36ddc7b3e641ce233f33513))
* **release:** publish from a main-only npm environment ([0892c3a](https://github.com/TightknitAI/storybook-addon-slack-block-kit/commit/0892c3a6f446df808477f2ff579d32c5e4e8fc6b))
* **release:** publish from a main-only npm environment ([bb240b8](https://github.com/TightknitAI/storybook-addon-slack-block-kit/commit/bb240b82b81d346bb8ed0e81b994a9492d000b62))
* render every block in Slack's current Block Kit reference ([191da11](https://github.com/TightknitAI/storybook-addon-slack-block-kit/commit/191da1113a5ba16598c060562d3409950b4629c7))
* stop preset from re-adding manager/preview entries ([b6889e0](https://github.com/TightknitAI/storybook-addon-slack-block-kit/commit/b6889e033ca891711062adf8f44bda2874ba1e94))
* stop preset re-adding manager/preview entries (duplicate preview import in consumers) ([06e2ef0](https://github.com/TightknitAI/storybook-addon-slack-block-kit/commit/06e2ef0a4f39fd8ceefcaffdb108cf89d3fda571))
* validate modal forms correctly and flag blocks that won't render on the current surface ([bdcaf68](https://github.com/TightknitAI/storybook-addon-slack-block-kit/commit/bdcaf68dce1a80a17de287a42241f4d8749a6fd7))
* **validation:** validate modal forms correctly and group surface errors ([75ceade](https://github.com/TightknitAI/storybook-addon-slack-block-kit/commit/75ceade2a1830e72bb2854c49797eae1c6974423))

## [0.1.2](https://github.com/TightknitAI/storybook-addon-slack-block-kit/compare/storybook-addon-slack-block-kit-v0.1.1...storybook-addon-slack-block-kit-v0.1.2) (2026-05-20)


### Bug Fixes

* **ci:** inline publish on releases_created via npm Trusted Publisher ([128ce80](https://github.com/TightknitAI/storybook-addon-slack-block-kit/commit/128ce80fe61ba3f669a84bc6e78342d470aebb09))
* **ci:** inline publish on releases_created via npm Trusted Publisher ([9ae551d](https://github.com/TightknitAI/storybook-addon-slack-block-kit/commit/9ae551d0e943eec7e85209655983c6e4dc119582))
* **ci:** publish via npx and tag prereleases explicitly ([5f511e4](https://github.com/TightknitAI/storybook-addon-slack-block-kit/commit/5f511e4d637f19fd8f928de19c6db5bbfadc97c8))
* **ci:** publish via npx and tag prereleases explicitly ([9813a30](https://github.com/TightknitAI/storybook-addon-slack-block-kit/commit/9813a30ea7a4b5ad460be4309ced60fee593c3dd))

## [0.1.1](https://github.com/TightknitAI/storybook-addon-slack-block-kit/compare/storybook-addon-slack-block-kit-v0.1.0...storybook-addon-slack-block-kit-v0.1.1) (2026-05-20)


### Features

* add a story per renderable Slack Block Kit block ([266d1af](https://github.com/TightknitAI/storybook-addon-slack-block-kit/commit/266d1afdafeba9b2f8398fd9b3677a9c648fcf39))
* add a story per renderable Slack Block Kit block ([c0aebe6](https://github.com/TightknitAI/storybook-addon-slack-block-kit/commit/c0aebe65dd65cc4017a60edf598a1ce51f363795))
* always render blocks inside a real Slack surface ([60398e1](https://github.com/TightknitAI/storybook-addon-slack-block-kit/commit/60398e19f6c1c4d1d2d9729b7e271d10a2ce7f58))
* initial scaffold of @tightknitai/storybook-addon-slack-block-kit ([81de116](https://github.com/TightknitAI/storybook-addon-slack-block-kit/commit/81de116506c0a4001976d4c008badeb04ff0674f))
* **preview:** canvas backdrop + visible Simulate feedback ([b673d9e](https://github.com/TightknitAI/storybook-addon-slack-block-kit/commit/b673d9e40c13ec131f8163efcf1762ab7bad722a))
* **preview:** canvas backdrop + visible Simulate feedback ([445fc3f](https://github.com/TightknitAI/storybook-addon-slack-block-kit/commit/445fc3f9a95c7031a12ca3bba0767af3e270ced4))
* **renderer:** use per-surface widths matching Slack ([4393dac](https://github.com/TightknitAI/storybook-addon-slack-block-kit/commit/4393dac5df63a2fe79995fe9d2c28a222dbf0093))
* **renderer:** use per-surface widths matching Slack ([4960f61](https://github.com/TightknitAI/storybook-addon-slack-block-kit/commit/4960f619f60adafafd8ef6493af864eaf55e889c))
* validation, interactions, App Home, and dev-loop ergonomics ([bb1276f](https://github.com/TightknitAI/storybook-addon-slack-block-kit/commit/bb1276fd7d7df127ffe9c4cba4b91f91e6da8f6f))
* validation, interactions, App Home, and dev-loop ergonomics ([bf0d45e](https://github.com/TightknitAI/storybook-addon-slack-block-kit/commit/bf0d45eb9a634e715a773a38a1cbd9ae7acfebdf))


### Bug Fixes

* **deploy:** build Storybook in wrangler before upload ([f075c55](https://github.com/TightknitAI/storybook-addon-slack-block-kit/commit/f075c55a9ec9a8476646bf4da61607037df5dbc5))
* **release:** sync release-please manifest to 0.1.0 ([42bf408](https://github.com/TightknitAI/storybook-addon-slack-block-kit/commit/42bf408886fe6fcce5b2c75c05f2ecd6abe14491))
* **release:** sync release-please manifest to 0.1.0 (stops 1.0.0 bump) ([1882411](https://github.com/TightknitAI/storybook-addon-slack-block-kit/commit/18824117243ac514a12c43381bab055b9dc69b19))


### Reverts

* drop wrangler build hook now that CF dashboard runs it ([7d62c32](https://github.com/TightknitAI/storybook-addon-slack-block-kit/commit/7d62c3266470ee11f9c6749783edf5651ac55b99))

## Changelog
