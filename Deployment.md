# Deployment

## Deploy

 - Push `release` branch and snapshot tag
```
    $ git checkout -b release origin/release
    $ git rebase master
    $ git push origin release
    $ git tag snapshot-NO
    $ git push origin snapshot-NO
```

 - Travis CI automatically deploys the built dmg file to GitHub releases.

## Setup

 - Refer to http://docs.travis-ci.com/user/deployment/releases/
 - Update `.travis.yml` in `release` branch
   - Use travis command if you need to update `api_key`, but it will reformat the all file, just please update `api_key:`.
```
    $ travis setup releases
```