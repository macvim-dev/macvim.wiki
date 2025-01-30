# Installing MacVim

## Main Options

1. Using [binary release](https://github.com/macvim-dev/macvim/releases/latest) is recommended. MacVim will automatically check for updates and prompt for installation.
2. Use [Homebrew](https://brew.sh/). Download it and do `brew install macvim` in a terminal.

## Other methods

 - _Build yourself:_ See [[Building]] for how to build MacVim yourself.
 - _Other package managers:_ See [![Packaging status](https://repology.org/badge/tiny-repos/macvim.svg)](https://repology.org/project/macvim/versions) for other package managers that could be used to install MacVim.
 - _Nightly builds:_ If you would like a build of the latest development version, visit [![MacVim GitHub CI](https://github.com/macvim-dev/macvim/actions/workflows/ci-macvim.yaml/badge.svg)](https://github.com/macvim-dev/macvim/actions/workflows/ci-macvim.yaml?query=branch%3Amaster+is%3Asuccess+event%3Apush), select the newest run, and download MacVim.dmg from it (you need to be logged in to GitHub).
   - _Note:_ This version of MacVim is not signed/notarized and is intended for testing only. You will have to manually go to macOS Security settings and [allow it to be run](https://support.apple.com/en-ca/guide/mac-help/mh40616/mac), or use the terminal command `xattr -d com.apple.quarantine MacVim.app`. Only do this if you are comfortable with in-development builds and want to try out the latest work-in-progress features and fixes.
   - You can also do the same in the terminal by using the GitHub command-line tool [`gh`](https://github.com/cli/cli):

         GH_REPO=macvim-dev/macvim gh run download \
             $(curl "https://api.github.com/repos/macvim-dev/macvim/actions/workflows/ci-macvim.yaml/runs?per_page=1&branch=master&event=push&status=success" | jq ".workflow_runs[0].id") \
             -n MacVim.dmg
