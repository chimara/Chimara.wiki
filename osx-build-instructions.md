# Tentative build instructions for OSX

## Requirements

Use homebrew to install these:

 - GTK3
 - automake
 - autoconf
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