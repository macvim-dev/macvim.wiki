# Deployment

## Deploy [![Build Status](https://travis-ci.org/macvim-dev/macvim.svg?branch=master)](https://travis-ci.org/macvim-dev/macvim)

 - Update `src/MacVim/Info.plist CFBundleVersion` to NUMBER.
 - Commit `src/MacVim/Info.plist` with meaningful commit log like [this](https://github.com/macvim-dev/macvim/releases/tag/snapshot-77) and push it.
 - Create `snapshot-NUMBER` tag and push the tag to the origin.
   - **Don't use `git push origin --tags`**!
```
    $ git tag snapshot-NUMBER
    $ git push origin snapshot-NUMBER
```

 - Travis CI automatically deploys the built dmg file to GitHub releases https://github.com/macvim-dev/macvim/releases/latest

## Setup

 - Refer to http://docs.travis-ci.com/user/deployment/releases/
 - Update `.travis.yml` in `master` branch
   - Use travis command if you need to update `api_key`, but it will reformat the all file, just please update `api_key:`.
```
    $ travis setup releases
```