STomp is a web proxy that runs in the browser. You add it to your own site, and your visitors can open other websites inside frames on your page.

It is published on npm as [`@sysce/stomp`](https://www.npmjs.com/package/@sysce/stomp) and developed in [Fracital/powerMouse](https://github.com/Fracital/powerMouse). You can try it at [stomp.fracit.al](https://stomp.fracit.al).

## How it works

A service worker on your origin answers every request a proxied page makes. It rewrites HTML, CSS and JavaScript so the page runs inside your frame as if it were on its own origin. The actual network traffic goes through a transport (epoxy or libcurl) that runs in your page. The transport speaks the Wisp protocol to a relay such as [holyWisp](https://github.com/Fracital/holyWisp), and the relay opens the real TCP and UDP connections.

A request goes: proxied frame, service worker, controller (in your page), transport, Wisp relay, the website.

Three things make that work:

- `StompController`, the object your page creates. It talks to the service worker and owns the transport.
- The files in `dist/`, which you serve from a directory of your site (`/stomp/` by default).
- A Wisp relay. You can run your own or use the public one at `wss://holywisp.fracit.al/`.

## I want to...

- [Try STomp in five minutes](Bootstrapper-quickstart)
- [Add STomp to a site or server I already have](Install-into-an-existing-app)
- [Build a browser UI with tabs, an address bar and history](Embed-STomp-in-your-site)
- [Keep proxied pages away from my own origin](Origin-isolation)
- [Look up an option, method or event](Configure-STomp)
- [Choose a transport and run a Wisp relay](Transports-and-Wisp)
- [Put STomp in production](Deploy-STomp)
- [Fix something that does not work](Troubleshooting)
- [Move an old TOMP setup to STomp](Migrating-from-TOMP)

## History

STomp started in early 2022 as TOMP (toomanyproxies), the first implementation of the [TOMP specifications](https://github.com/tomphttp/specifications). Its successor, stompV1, shipped on npm as `@sysce/stomp` 1.0.0 to 2.0.0 from April 2022. Both used a bootstrapper script and a Bare server. The 2022 wiki had one page, a quickstart for the TOMP bootstrapper, and this wiki keeps that history.

The current STomp is a rewrite. It has no Bare server: requests travel over Wisp, and the proxy runs on the controller and service worker described above. [Migrating from TOMP](Migrating-from-TOMP) maps the old API to the current one.

The npm `latest` tag still points at 2.0.0, so `npm install @sysce/stomp` without a tag installs stompV1.

## Versions

The wiki describes `master`. Nightly builds of `master` are published as `@sysce/stomp@nightly`, each one only after CI passed on its commit. Pin the exact version you tested with:

```sh
npm install @sysce/stomp@nightly
```

The [README](https://github.com/Fracital/powerMouse#readme) has the API tables, and [docs/](https://github.com/Fracital/powerMouse/tree/master/docs) has design notes on single topics (HTTP cache, WebRTC, passkeys, the same-origin policy and others).
