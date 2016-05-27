# Ubuntu 14.04 and 15.04
For these two versions, you can add a fairly reputable PPA that maintains Python 3.5 builds with the following command:
```
sudo add-apt-repository ppa:fkrull/deadsnakes
```

After that you can go ahead and follow the instructions for Debian, but just ignore the parts about editing `sources.list` and references to `sid`, since that's Debian-specific.

**NOTE**: The deadsnakes PPA is not official and is instead maintained by a third-party. It is, however, quite reputable, so I wouldn't worry about it having malware or anything like that. An alternative is to use wily's repository to install the official `python3.5` package, but that could lead to dependency issues later down the line, so I would not recommend it. If you know what you're doing, you can also just compile Python from source. It's also possible to modify minqlx to use 3.4 instead (nothing earlier than that, though), but I can't guarantee you that it will be supported forever.

# Ubuntu 15.10 and Ubuntu 16.04
These two versions have an official package for Python 3.5, so it's probably the easiest of all popular distros to install minqlx on. Just go ahead and follow the instructions for Debian, but just ignore the parts about editing `sources.list` and references to `sid`, since that's Debian-specific.