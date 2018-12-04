### Installing MacVim

For installing MacVim, it's recommended to use the official binary releases of Homebrew instead. See [[Installing]]. Below are instructions for building MacVim if you would like to modify it.

### How to get the MacVim source code

Open up Terminal and type (this requires that you have Git installed):

    $ git clone git://github.com/macvim-dev/macvim.git

(If you do not have Git installed the "Zip" button under the "Code" tab lets you download an archive containing the source code.)


### How to build MacVim

First clone the repo as above, then `configure` with the flags you want, e.g.:

    $ cd macvim/src
    $ ./configure --with-features=huge \
                  --enable-rubyinterp \
                  --enable-pythoninterp \
                  --enable-perlinterp \
                  --enable-cscope

**Note**: On Mac OS X versions where `gcc` is not an alias for `clang` (such as 10.7 or 10.8) you must set the environment variable `CC=clang` before calling `configure`, e.g. type `CC=clang ./configure` and then add any flags to `configure`.  If you want to build with `clang` on earlier platforms then you _have_ to switch `vim/MacVim/MacVim.xcodeproj` to clang too, else IPC between backend and GUI won't work.

Once this has finished, build the project:

    $ make

The resulting app bundle will reside under `MacVim/build/Release`.  To try it out quickly, type:

    $ open MacVim/build/Release/MacVim.app

To install MacVim, type

    $ open MacVim/build/Release

and drag the MacVim icon into your `Applications` folder.


#### Enabling extra features

You can enable extra Vim features by passing the appropriate flags to `configure`.  These are the parameters to `configure` you are most likely to want to enable:

*   All standard features: `--with-features=huge`
*   Cscope support: `--enable-cscope`
*   Python interpreter: `--enable-pythoninterp`
*   Ruby interpreter: `--enable-rubyinterp`
*   Perl interpreter: `--enable-perlinterp`
*   Universal binary: `--with-macarchs=ARCHS` (`ARCHS=x86_64,i386,ppc,..`, one
    or more items in quotation marks separated by spaces)
*   Mac OS X SDK version: `--with-macsdk=VER` (`VER=10.4,10.5,10.6,..`)

To see all available flags, type `./configure --help`.

### How to debug MacVim

If you would like to debug MacVim using Xcode, you first have to build Vim using `make` (see above). After you build the Vim binary, open `src/MacVim/MacVim.xcodeproj` and you can build, run, and debug MacVim code from within Xcode.