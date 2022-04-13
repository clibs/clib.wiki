[![Stand With Ukraine](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/banner2-direct.svg)](https://stand-with-ukraine.pp.ua)

# Clib 

[**Clib**][clib] is the Package manager for the C programming language. Basically is a suite of small C libraries that you can manually copy/paste into your projects, aimed at providing small, focused, discoverable “micro-libraries”.

### Resources

- [Installation](#installation)
- [Understanding `clib.json`](Explanation-of-clib.json)
- [Packages](Packages)
- [Command Line Interface](Command-Line-Interface)
- [Help](#help)
- [Articles](#articles)

### Installation

  Expects [libcurl](http://curl.haxx.se/libcurl/) to be installed and linkable.

  With [homebrew](https://github.com/Homebrew/homebrew):

```sh
$ brew install clib
```

  With git:

```sh
$ git clone https://github.com/clibs/clib.git /tmp/clib
$ cd /tmp/clib
$ make install
```

  Ubuntu:

```sh  
# install libcurl
$ sudo apt-get install libcurl4-gnutls-dev -qq
# clone
$ git clone https://github.com/clibs/clib.git /tmp/clib && cd /tmp/clib
# build
$ make
# put on path
$ sudo make install
```

  With [Docker](https://hub.docker.com/r/abranhe/clib):

```sh
$ docker pull abranhe/clib
```

### Help

- [clibs.org][web]
- [Stack Overflow][stackoverflow]
- [Gitter][gitter]

### Articles

  - [Introducing Clib](https://medium.com/code-adventures/b32e6e769cb3) - introduction to clib
  - [The Advent of Clib: the C Package Manager](http://blog.ashworth.in/2014/10/19/the-advent-of-clib-the-c-package-manager.html) - overview article about clib

[web]: https://clibs.org
[clib]: https://github.com/clibs/clib
[stackoverflow]: http://stackoverflow.com/questions/tagged/clib
[gitter]: https://gitter.im/clibs/clib