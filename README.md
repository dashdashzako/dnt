# dnt

> [!WARNING]
> **This project is deprecated and no longer maintained.**
>
> "Do Not Track" is a deprecated browser feature: Safari and Firefox have dropped the setting, and most websites ignore the signal.
> If you still need to read it, `navigator.doNotTrack === '1'` is enough.
>
> See also [Global Privacy Control](https://globalprivacycontrol.org/) (`navigator.globalPrivacyControl`). It is not a drop-in replacement: it is mainly an opt-out from the sale and sharing of personal data.

[![codecov](https://codecov.io/gh/dashdashzako/dnt/branch/main/graph/badge.svg)](https://codecov.io/gh/dashdashzako/dnt)
[![npm version](https://img.shields.io/npm/v/@dashdashzako/dnt.svg)](https://www.npmjs.com/package/@dashdashzako/dnt)
![License type](https://img.shields.io/github/license/dashdashzako/dnt.svg)

Browser detection for the "Do Not Track" flag.

```shell
npm i @dashdashzako/dnt
```

## Usage

```ts
import { isDNTEnabled } from '@dashdashzako/dnt';

const doNotTrack = isDNTEnabled(window);
```

## License

[MIT](LICENSE)
