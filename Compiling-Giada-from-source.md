Compiling Giada from source requires a C++11-compatible compiler. The configure script inside the package, designed for Unix systems and MinGW (Windows) will help you to guess correct values for various system-dependent variables used during compilation. You have to pass it the `--target` parameter depending on your operating system:

```
./configure --target=[linux | osx | windows]
```

e.g. if you want to compile for Linux, do:

```
./configure --target=linux
```

When the script is done without errors, do:

```
make
```

to compile everything. If you wish to install Giada on Linux, become root and type

```
make install
```

to copy the binary file into /usr/local/bin path.

Optionally, if you want to run the test suite, just do:

```
make check
```

All unit tests are based on [Catch automated test framework](https://github.com/philsquared/Catch/), which supports several command-line options. Please take a look at [the official documentation](https://github.com/philsquared/Catch/blob/master/docs/command-line.md) to understand the gritty details. The command above will just run the entire test suite.

## Debug mode

You may wish to compile Giada in debug mode, which enables asserts. It is disabled by default. To do that, pass the additional flag `--enable-debug` to the configuration script.

## Dependencies

Giada is based upon several libraries, as listed in [Requirements](https://www.giadamusic.com/documentation/show/requirements) chapter, with a custom version of RtAudio shipped with the source package. Our hacked RtAudio provides Jack Transport support on Linux, a feature that you wouldn't find in the vanilla release. At the present moment November 2016, version 0.13.1 we suggest you to use the following versions:

* FLTK — 1.3.[0 or greater];
* Libsndfile — 1.0.25 or greater;
* Libsamplerate — 0.1.8 or greater;
* Jansson — 2.7 or greater;
* RtMidi — 2.1.1 or greater.

## How to enable VST support

In order to compile Giada with VST support you have to enable the feature via configure script. Add the following parameter:

```
--enable-vst
```

e.g. if you want to compile for Linux with VST support, do:

```
./configure --target=linux --enable-vst
```

### Missing VST headers!

You won't find any VST header into our source package, since we cannot distribute the SDK from Steinberg. To solve this issue:

1. go to the [Steinberg third-party developer support site](http://www.steinberg.net/en/company/developer.html), login into the developer zone and download VST Audio Plugins SDK (latest version);
1. create a new folder (if it does not exist yet) called vst inside giada-[version]-src/src/deps;
1. extract all files from the VST SDK package, browse to pluginterfaces/ (it's a directory), grab it and put it inside the new vst folder;
1. start compilation and cross your fingers (just kidding, everything will be alright).