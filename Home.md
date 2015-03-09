# DFB3D build instructions

## Fetch the code

    git clone https://github.com/baltoboard/dfb3d.git
    cd dfb3d

## Generate build scripts

    autoreconf --verbose --install --force

## Configure and make

    ./configure; make

## Testing with .obj samples

    src/dfb3d --obj3d data/coke.obj

## Building on Ubuntu 14.04

To build on Ubuntu 14.04 check to have installed the autoconf, build-essentials, libdirectfb-dev packages and edit the file ~/.directfbrc as follow:

    system=x11
    force-windowed