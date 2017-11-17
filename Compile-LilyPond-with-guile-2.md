LilyDev 5 uses guile-2 (guile-1.8 has been removed from Debian stretch), but the master repository of LilyPond is not ready for this change yet. The work to port LilyPond to guile-2 happens on the branch called `guile-v2-work`.

Here's how to compile LilyPond with guile-2:

```
cd $LILYPOND_GIT
git checkout dev/guile-v2-work
./autogen.sh --noconfigure
mkdir build/
cd build/
../configure --enable-guile2
make -j3
```
