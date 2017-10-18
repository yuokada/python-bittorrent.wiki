Welcome to the python-bittorrent wiki!

------

```
% brew reinstall python --with-berkeley-db4
```

see: [Python package has no bsddb support · Issue #41875 · Homebrew/legacy-homebrew](https://github.com/Homebrew/legacy-homebrew/issues/41875 "Python package has no bsddb support · Issue #41875 · Homebrew/legacy-homebrew")


---------------

## これが正解


```
% brew install berkeley-db ; brew list berkeley-db

% YES_I_HAVE_THE_RIGHT_TO_USE_THIS_BERKELEY_DB_VERSION=1 BERKELEYDB_DIR=$(brew --cellar)/berkeley-db/6.2.32 pip install bsddb3
Collecting bsddb3
  Using cached bsddb3-6.2.5.tar.gz
Building wheels for collected packages: bsddb3
  Running setup.py bdist_wheel for bsddb3 ... done
  Stored in directory: /Users/callistoiv/Library/Caches/pip/wheels/72/4c/24/c969cae254f0da391c0891134b8daf97d272e36e23879e0def
Successfully built bsddb3
Installing collected packages: bsddb3
Successfully installed bsddb3-6.2.5
```


```
 ❯ BERKELEYDB_DIR=$(brew --cellar)/berkeley-db/6.2.32 pip install bsddb3                                                          [00:04:01]
Collecting bsddb3
  Using cached bsddb3-6.2.5.tar.gz
    Complete output from command python setup.py egg_info:
    Trying to use the Berkeley DB you specified...
    Detected Berkeley DB version 6.2 from db.h

    ******* COMPILATION ABORTED *******

    You are linking a Berkeley DB version licensed under AGPL3 or have a commercial license.

    AGPL3 is a strong copyleft license and derivative works must be equivalently licensed.

    You have two choices:

      1. If your code is AGPL3 or you have a commercial Berkeley DB license from Oracle, please, define the environment variable 'YES_I_HAVE_THE_RIGHT_TO_USE_THIS_BERKELEY_DB_VERSION' to any value, and try to install this python library again.

      2. In any other case, you have to link to a previous version of Berkeley DB. Remove Berlekey DB version 6.x and let this python library try to locate an older version of the Berkeley DB library in your system. Alternatively, you can define the environment variable 'BERKELEYDB_DIR', or 'BERKELEYDB_INCDIR' and 'BERKELEYDB_LIBDIR', with the path of the Berkeley DB you want to use and try to install this python library again.

    Sorry for the inconvenience. I am trying to protect you.

    More details:

        https://forums.oracle.com/message/11184885
        http://lists.debian.org/debian-legal/2013/07/

    ******* COMPILATION ABORTED *******


    ----------------------------------------
Command "python setup.py egg_info" failed with error code 1 in /private/var/folders/d9/8bnn6sfj32x6pv14t1k5hflw0000gq/T/pip-build-fTt1GE/bsddb3/
```

[Hacking OS X’s Python dbhash and bsddb modules to work | Marc Abramowitz](http://marc-abramowitz.com/archives/2007/11/28/hacking-os-xs-python-dbhash-and-bsddb-modules-to-work/ "Hacking OS X’s Python dbhash and bsddb modules to work | Marc Abramowitz")