<div align="center">

# ngx-platform-utils

**Reactive platform detection for Angular, built on Signals.**
Browser, OS, device, network, preferences, capabilities and web features, all SSR-safe. No RxJS required.

[![npm version](https://img.shields.io/npm/v/ngx-platform-utils.svg?logo=npm)](https://www.npmjs.com/package/ngx-platform-utils)
[![npm downloads](https://img.shields.io/npm/dm/ngx-platform-utils.svg)](https://www.npmjs.com/package/ngx-platform-utils)
[![CI](https://github.com/carlosorbegoso/ngx-platform-utils/actions/workflows/ci.yml/badge.svg)](https://github.com/carlosorbegoso/ngx-platform-utils/actions/workflows/ci.yml)
[![license](https://img.shields.io/npm/l/ngx-platform-utils.svg)](./LICENSE)
[![stars](https://img.shields.io/github/stars/carlosorbegoso/ngx-platform-utils?style=flat&logo=github)](https://github.com/carlosorbegoso/ngx-platform-utils/stargazers)

</div>

---

## Why

Responsive layouts, dark mode, offline banners and feature checks usually mean a pile of `window.matchMedia`, `navigator` and event listeners, plus `isPlatformBrowser` guards so SSR does not break.

`ngx-platform-utils` gives you all of that as ready-to-use **Signals**: read them in templates or `computed()` and they update on their own.

## Quick start

```bash
npm install ngx-platform-utils
```

No module imports needed: every service is `providedIn: 'root'`.

```typescript
import { Component, inject } from '@angular/core';
import { PlatformService } from 'ngx-platform-utils';

@Component({
  selector: 'app-root',
  template: `
    @if (platform.device.isMobile()) {
      <app-mobile-nav />
    } @else {
      <app-desktop-nav />
    }

    @if (platform.preferences.isDarkMode()) {
      <div class="dark-theme">...</div>
    }

    @if (!platform.network.online()) {
      <div class="offline-banner">You are offline</div>
    }
  `,
})
export class AppComponent {
  readonly platform = inject(PlatformService);
}
```

## What you can detect

| Facade property | What it gives you |
|---|---|
| `device` | Screen size, orientation, mobile / tablet / desktop |
| `browser` | Browser name, version, engine |
| `os` | Operating system |
| `network` | Online / offline, connection type, downlink, RTT, save-data |
| `preferences` | Dark mode, reduced motion, high contrast, forced colors |
| `capabilities` | Memory, CPU cores, touch points, GPU |
| `visibility` | Tab visible / hidden |
| `storage` | localStorage, sessionStorage, cookies, IndexedDB availability |
| `features` | WebGL, WebRTC, Service Worker, Web Share, Clipboard and more |
| `mediaQuery` | Custom media queries and breakpoint helpers as Signals |

Every service can also be injected on its own, for example `DeviceInfoService` or `NetworkInfoService`.

## Custom media queries

```typescript
const mq = inject(ScreenMediaQueryService);

const isWide = mq.matchMedia('(min-width: 1200px)'); // Signal<boolean>
const isMd = mq.minWidth('MD');                      // min-width: 768px
const isMdLg = mq.between('MD', 'XL');               // 768px to 1279px
```

## SSR-safe by default

On the server every service returns sensible defaults (for example `desktop`, `landscape`, `online: true`, features `false`), so you do not need `isPlatformBrowser` checks around it. Use `platform.isBrowser` and `platform.isServer` when you do need to branch.

## Configuration

Breakpoints follow Tailwind CSS conventions and can be changed with `providePlatformConfig`:

```typescript
// app.config.ts
import { providePlatformConfig } from 'ngx-platform-utils';

export const appConfig = {
  providers: [
    providePlatformConfig({
      breakpoints: { SM: 480 },
      deviceBreakpoints: { MOBILE_MAX: 600, TABLET_MAX: 900 },
    }),
  ],
};
```

## Requirements

- Angular 22+
- TypeScript 5.9+

Still on Angular 21 or earlier? Stay on the 1.x line: `npm install ngx-platform-utils@^1`.

## Documentation

Full API reference for every service, models and the 1.x to 2.0 migration notes: [library docs](./projects/ngx-platform-utils/README.md).

## Contributing

Issues and PRs are welcome. See [CONTRIBUTING.md](./CONTRIBUTING.md). CI (build + tests) runs on every push and PR.

| Task | Command |
|------|---------|
| Install deps | `npm install` |
| Build the library | `npm run build` |
| Build (watch) | `npm run watch` |
| Run unit tests | `npm test` |

Releases are automated: bump the library version, update [`CHANGELOG.md`](./CHANGELOG.md) and push a `vX.Y.Z` tag. The workflow publishes to npm with Trusted Publishing (OIDC) and build provenance.

## Support

If this library saves you time, a ⭐ on the repo helps other Angular developers find it.

## License

[MIT](./LICENSE) © Carlos Orbegoso Loayza
