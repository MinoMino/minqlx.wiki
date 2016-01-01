# Ubuntu 14.04
The instructions are pretty similar to Debian's, but you'll want to copy the line that adds the main repo in `sources.list` and replace `trusty` with `wily`. This will add 15.10's repo. Don't forget to remove it after installing Python 3.5.

If you get `unrecognized command line option ‘-fstack-protector-strong’` when you try to install pyzmq, it means you need to install GCC 4.9. Here's an e-mail with instructions on how to fix it that I wrote to someone that had the same issue:

```
I'm guessing that's Ubuntu 14.04 or something? In any case, you need GCC 4.9 to compile that dependency. The first answer here [https://askubuntu.com/questions/466651/how-do-i-use-the-latest-gcc-4-9-on-ubuntu-14-04] tells you how to install it on 14.04, but you still need to link x86_64-linux-gnu-gcc and x86_64-linux-gnu-g++ to the new ones.

So, after installing GCC 4.9, do:

which x86_64-linux-gnu-gcc (to get the path)
mv /path/to/x86_64-linux-gnu-gcc /path/to/x86_64-linux-gnu-gcc-4.8 (replace /path/to with the path you got earlier)
which gcc
ln -s /path/to/gcc /path/to/x86_64-linux-gnu-gcc

Then do the exact same thing, but with x86_64-linux-gnu-g++ and g++. It should compile after that.
```