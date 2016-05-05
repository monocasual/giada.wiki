Giada is based upon the following libraries:

* [RtAudio](https://www.music.mcgill.ca/~gary/rtaudio/);
* [RtMidi](https://www.music.mcgill.ca/~gary/rtmidi/);
* [FLTK](http://www.fltk.org/index.php);
* [Jansson](http://www.digip.org/jansson/);
* [Libsndfile](http://www.mega-nerd.com/libsndfile/);
* [Libsamplerate](http://www.mega-nerd.com/SRC/).

These libraries are statically linked: everything you need is inside the binary you have downloaded. Nevertheless things get little different whether you are using Windows or Linux version of Giada.

## Windows

You should be able to run Giada without troubles if you keep `pthreadGC2.dll` in the same directory where `giada_win.exe` is located. That dll is shipped with the zip package. Supported version: Windows XP or greater.

## OS X

Don't worry about a thing. Supported version: Mac OS X 10.5 or greater.

## Linux

Well, we lied: on Linux Libsndfile, Libsamplerate and Jansson are not statically linked. Moreover Giada relies on Jack to benefit of its advanced streaming functionalities. Those should not be a problem thanks to the comfortable <em>deb package</em> for Debian distros, which should take care of the missing dependencies. If you experience any troubles with our package you should also try binaries provided by the package manager of your favorite distribution. Giada is already available on Debian, Ubuntu, Arch Linux and many more.