# Jorsys
Content for the website [jorsys.org](https://jorsys.org).

This repository contains the Markdown-esque content for the Jorsys website, which is built using [Incunable](https://github.com/sjoblom/incunable).

## News posts about new releases

The `check_releases` script checks GitHub for new releases of a number of projects, and writes a news post to `content/news/` for each project that has any. It figures out what is new from the release links in the existing news posts, so it keeps no state of its own. Read through the posts it writes before committing them.

```bash
./check_releases --dry-run   # Print the posts without writing them
./check_releases
```

The projects, and the description of each that goes into the posts, are listed at the top of the script.

## Building the Site

First, pre-generate content with the `generate_content` script, then build the site using Incunable.

### Building when Incunable is installed locally

```bash
./generate_content
rm -rf output
incunable content output resources templates
```

### Building with Docker

```bash
./generate_content
rm -rf output
mkdir output # If the output directory does not exist, Docker will create it but it will be owned by root
docker run --rm --user $(id -u):$(id -g) -v $(pwd)/content:/content -v $(pwd)/output:/output -v $(pwd)/resources:/resources -v $(pwd)/templates:/templates incunable:v1.9.2 /content /output /resources /templates
```

### The 404 page

The web host serves `404.html` for missing pages in any directory (e.g. `/warcraft2/not-found.html`), so its relative links would break. The build in `statichost.yml` therefore injects `<base href="/" />` into `404.html` after Incunable has run, making all of its links resolve from the site root.
