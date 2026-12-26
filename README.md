# Langest

Hugo site, published at <https://langest.amenabar.de> from `main`.

## Local development

### One-time setup

1. Install Hugo and Dart Sass (the theme needs it to compile its styles):

   ```sh
   brew install hugo dart-sass
   ```

   The live site is built with the versions pinned in
   `.github/workflows/hugo.yml` (Hugo 0.173.1). Homebrew installs the latest
   release, so if a newer Hugo breaks the build locally, compare versions first.

2. Download the theme (a git submodule). Repeat this in every new clone or
   worktree, and after pulling a theme update; without it, pages render empty with "found no layout file" warnings:

   ```sh
   git submodule update --init --recursive
   ```

3. Map the local hostname:

   ```sh
   echo "127.0.0.1 langest.local" | sudo tee -a /etc/hosts
   ```

### Start the server

```sh
hugo server -D --baseURL http://langest.local/ --disableFastRender
```

Open <http://langest.local:1313/>. It serves whichever branch is checked out.

`-D` includes drafts, which the live site does not show. Leave it out to see
only what would be published.
