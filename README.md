# App releases

Windows and Android installers for my personal apps, and the small files those
apps read to find out whether a newer version exists. There is no source code here.

The apps need an account on my own system, so they are not useful to anyone else.

## Layout

Each app has its own folder and its own release tags:

- `<app>/latest.json`: the newest version of that app, with download links and signatures.
- Releases tagged `<app>-v<version>`, for example `shoply-v1.9.0`, hold the installers.

Installers are attached to releases, never committed to the repository.

An app must read its own `<app>/latest.json`. GitHub's "latest release" link covers
the whole repository, so it can point at a different app.

Nothing has been released yet.
