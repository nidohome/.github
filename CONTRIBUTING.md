# Contributing to Nido

Good that you're here. Nido is a young project, so a tested plugin, a clear bug report or a better sentence in a README makes a real difference.

- [Ways to help](#ways-to-help)
- [Where things live](#where-things-live)
- [Set up Nido](#set-up-nido)
- [Make a change](#make-a-change)
- [Open a pull request](#open-a-pull-request)
- [Using AI](#using-ai)
- [What Nido stands for](#what-nido-stands-for)
- [License](#license)

## Ways to help

**Report a bug.** Open an issue in the repo it belongs to. If you're not sure which one, take [nido-server](https://github.com/nidohome/nido-server/issues). Tell us what you did, what happened and what you expected. Remove passwords, tokens, addresses and private photos from logs and screenshots first.

**Report a security problem.** Never in a public issue. See [SECURITY.md](SECURITY.md).

**Suggest something.** Open an issue and describe the situation you want to solve, not only the solution.

**Build a plugin or theme.** Start with [nido-plugin-template](https://github.com/nidohome/nido-plugin-template) or [nido-themes](https://github.com/nidohome/nido-themes). It can stay in your own repo. To get it into the store, open an issue in nido-plugins or nido-themes with a link. We read all of the code before it goes in, and again with every new version.

**Test on real hardware.** NAS models, disks, lamps, locks: a short "works on my …" or "fails on my …" with the exact model helps a lot.

**Send code.** Small fixes can go straight into a pull request. For anything bigger, ask first in an issue or on [Discord](https://discord.gg/mFAbaxENmp), so you don't spend a weekend on something that doesn't fit.

## Where things live

| You want to change … | Repo |
| --- | --- |
| Devices, rooms, routines, storage, accounts, the API or the admin area | [nido-server](https://github.com/nidohome/nido-server) |
| The dashboard, or Photos, Files and Media in the browser | [nido-app-desktop](https://github.com/nidohome/nido-app-desktop) |
| Wall mode, photo backup and other native parts on Android | [nido-app-android](https://github.com/nidohome/nido-app-android) |
| Support for a brand or device | [nido-plugins](https://github.com/nidohome/nido-plugins) |
| A bundled theme | [nido-themes](https://github.com/nidohome/nido-themes) |

`packages/` exists in nido-server and nido-app-desktop. Always change it in nido-server, then run `npm run sync:shared` in nido-app-desktop.

## Set up Nido

You need [Node.js 24](https://nodejs.org) and Git. The repos have to sit next to each other:

```bash
mkdir nidohome && cd nidohome
git clone https://github.com/nidohome/nido-server.git
git clone https://github.com/nidohome/nido-plugins.git
git clone https://github.com/nidohome/nido-themes.git
git clone https://github.com/nidohome/nido-app-desktop.git
```

Build the web apps once:

```bash
cd nido-app-desktop
npm ci --ignore-scripts
npm run web
```

Then start the server:

```bash
cd ../nido-server
npm ci --ignore-scripts
npm run build
NIDO_WEB=../nido-app-desktop/web npm start
```

Open http://localhost:8080 and go through the setup. No smart devices around? Turn on the **Simulator** plugin and you get made-up ones to play with.

Your data ends up in `nido-server/data`. Delete that folder to start from scratch. Never commit it.

## Make a change

- **One thing per pull request.** Leave unrelated cleanups out.
- **Stay close to the code around you.** Nido has few dependencies on purpose. Ask before you add one.
- **Add a test** when you change how the server behaves. The tests are in `nido-server/server/test`.
- **Texts start in German.** Nido grew up in German, so the German text in the code is also the key for translations: `t('Gerät entfernen')`. Add the English version to the matching `lang/en.json`. If you don't speak German, write the text in English and say so in the pull request. We'll add the German one.
- **Everything else is in English:** commits, pull requests, READMEs, file names and new changelog entries.
- **Update the README** if your change makes it wrong. If the repo has a `CHANGELOG.md`, add a short entry at the top.

Run the checks before you push:

| Repo | Checks |
| --- | --- |
| nido-server | `npm run typecheck`, `npm run build`, `npm test` |
| nido-app-desktop | `npm run typecheck`, `npm run build` |
| nido-app-android | `npm run sync`, then `./gradlew assembleDebug` in `Nido/android` or `Control/android` |
| nido-plugins | `npm test` in nido-server, and try it with a real device if you have one |
| nido-themes | `node pack.mjs <theme>`, then look at it in the dashboard, the admin area and on a phone |

## Open a pull request

1. Fork the repo and create a branch.
2. Commit with a short message that says what changes, for example `Fix dimming for Shelly Gen 3`.
3. Open the pull request and fill in the template. For anything visible, add a picture from before and after.
4. Be honest about testing. "Not tested on a real lamp" is a perfectly good sentence.

Someone reads every pull request. This is a small project, so it can take a few days. We may ask for changes, and sometimes we say no because something doesn't fit Nido, even if the code is good.

## Using AI

Go ahead, we do too. Three rules:

- Say in the pull request what you used it for.
- Read and understand every line you submit. You answer the questions in the review.
- Run it yourself. Made-up test results, logs or security reports get closed.

## What Nido stands for

These points are not up for negotiation in a pull request:

- **Everything stays at home.** No feature may need a server of ours, an account with us or a subscription.
- **No tracking.** Nido doesn't collect statistics, not even anonymous ones.
- **Outside services only on request.** If something contacts the internet, it's off until someone turns it on, or it's clearly explained.
- **Doors stay shut when in doubt.** Nothing opens a lock without a person and a PIN.

## Be kind

Assume good intentions, criticize code and not people, and help others get started. We remove insults, harassment and discrimination, and the people who don't stop.

## License

Each repo has a `LICENSE` file: AGPL-3.0 for the server and apps, MIT for plugins, themes and the template. You keep the rights to your work. By opening a pull request you confirm that you may share it, and you release it under the license of that repo.

For the app repos you also allow the project to publish your contribution as part of the official Nido apps in app stores, whose terms don't fit the AGPL.
