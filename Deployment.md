# Deployment

## Deploy

 - Push `release` branch and snapshot tag

    $ git checkout -b release origin/release
    $ git rebase master
    $ git push origin release
    $ git tag snapshot-NO
    $ git push origin snapshot-NO

 - Travis CI automatically deploys the built dmg file to GitHub releases.

## Setup

 - Refer to http://docs.travis-ci.com/user/deployment/releases/
 - Update `.travis.yml` in `release` branch
   - Use travis command, but it reformats the file. just update `deploy:` section.

    $ travis setup releases