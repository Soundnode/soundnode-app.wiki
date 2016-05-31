# Building the `.deb` file

In order to build the debian package, we need to

1. Have [make](http://packages.ubuntu.com/de/xenial/build-essential)
   and [fpm](https://github.com/jordansissel/fpm) installed.
2. Run `make deb`

The two `*.deb` files can be found in `fpm/packages`. They are **not** signed.

[@JonasGroeger](https://github.com/JonasGroeger) maintains a repository at
[Packagecloud.io](https://packagecloud.io/JonasGroeger/soundnode) for ease of
installation.