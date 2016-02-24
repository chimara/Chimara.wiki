# Tentative build instructions for OSX

## Requirements

Use homebrew to install these:

 - GTK3
 - automake
 - autoconf
 - libtool
 - gobject-introspection
 - texinfo

Force homebrew to link libffi:

    brew link --force libffi

Force homebrew to link texinfo:

    brew link --overwrite --force texinfo

Now we can generate the `configure` script:

    sh autogen.sh

I haven't got gstreamer to work yet, so:

    ./configure --without-sound

Now build it:

    make

The GDB debugger is no longer the default on OSX. It can be installed through homebrew, but it requires a code-signing step in order to use it. OSX moved to LLDB instead, which is easier to use on this platform.
To start the player in a debugger:

    glibtool --mode=execute lldb player/.libs/chimara
