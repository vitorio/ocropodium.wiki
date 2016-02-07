Instructions for installing the development version of OCRopus.

# Download and Install

Here are just the commands for downloading and installing OCRopus from scratch.

```

# pick one of the following

release="-r ocropus-0.4.4" # this selects release 0.4.4

release=""

# download everything

hg clone $release https://iulib.googlecode.com/hg/ iulib
hg clone $release https://ocropus.googlecode.com/hg/ ocropus
hg clone $release https://ocroswig.ocropus.googlecode.com/hg/ ocroswig
hg clone $release https://ocropy.ocropus.googlecode.com/hg/ ocropy
wget -nd http://openfst.cs.nyu.edu/twiki/pub/FST/FstDownload/openfst-1.1.tar.gz
hg clone $release https://pyopenfst.googlecode.com/hg/ pyopenfst
date;

# compile iulib

cd iulib
sudo sh uninstall
sudo sh ubuntu-packages 
scons -j 4 sdl=1
sudo scons -j 4 sdl=1 install
cd ..
date;

# compile ocropus

cd ocropus
sudo sh uninstall
sudo sh ubuntu-packages 
scons -j 4 omp=1
sudo scons -j 4 omp=1 install
cd ..
date;

# compile openfst 

tar -zxvf openfst-1.1.tar.gz 
cd openfst-1.1
./configure
make -j 4
sudo make install
cd ..
date;

# compile ocroswig

cd ocroswig
make
cd ..
date;

# compile ocropy

cd ocropy
sudo python setup.py install
cd ..
date;

# compile Python bindings for openfst

cd pyopenfst
make
cd ..
date;
```

You may have to update your LD_LIBRARY_PATH to include /usr/local/lib, for example:

```
export LD_LIBRARY_PATH=/usr/local/lib:/usr/lib:/lib
```

# Transcript

Here is a full transcript of the installation (lightly edited to remove some typos):

```
$ hg clone https://iulib.googlecode.com/hg/ iulib
requesting all changes
adding changesets
adding manifests
adding file changes
added 126 changesets with 402 changes to 213 files
updating working directory
197 files updated, 0 files merged, 0 files removed, 0 files unresolved
$ hg clone https://ocropus.googlecode.com/hg/ ocropus
requesting all changes
adding changesets
adding manifests
adding file changes
added 353 changesets with 1836 changes to 855 files
updating working directory
384 files updated, 0 files merged, 0 files removed, 0 files unresolved
$ hg clone https://ocroswig.ocropus.googlecode.com/hg/ ocroswig
requesting all changes
adding changesets
adding manifests
adding file changes
added 153 changesets with 312 changes to 96 files
updating working directory
72 files updated, 0 files merged, 0 files removed, 0 files unresolved
$ hg clone https://ocropy.ocropus.googlecode.com/hg/ ocropy
requesting all changes
adding changesets
adding manifests
adding file changes
added 2 changesets with 30 changes to 28 files
updating working directory
28 files updated, 0 files merged, 0 files removed, 0 files unresolved
$ wget -nd http://mohri-lt.cs.nyu.edu/twiki/pub/FST/FstDownload/openfst-1.1.tar.gz
--2010-03-04 00:25:50--  http://mohri-lt.cs.nyu.edu/twiki/pub/FST/FstDownload/openfst-1.1.tar.gz
Resolving mohri-lt.cs.nyu.edu... 128.122.20.18
Connecting to mohri-lt.cs.nyu.edu|128.122.20.18|:80... connected.
HTTP request sent, awaiting response... 200 OK
Length: 513404 (501K) [application/x-gzip]
Saving to: `openfst-1.1.tar.gz'

100%[======================================>] 513,404      116K/s   in 4.6s    

2010-03-04 00:25:54 (110 KB/s) - `openfst-1.1.tar.gz' saved [513404/513404]

$ hg clone https://pyopenfst.googlecode.com/hg/ pyopenfst
requesting all changes
adding changesets
adding manifests
adding file changes
added 34 changesets with 86 changes to 39 files
updating working directory
24 files updated, 0 files merged, 0 files removed, 0 files unresolved
$ ls
iulib  ocropus	ocropy	ocroswig  openfst-1.1.tar.gz  pyopenfst
$ cd iulib
/home/tmb/temp/iulib
$ ls
CHANGES   INSTALL     TODO	   components  imglib		utils
COPYING   OLD	      check-style  depcomp     missing		vidio
DIRS	  README      colib	   imgbits     ubuntu-packages
Doxyfile  SConstruct  commands	   imgio       uninstall
$ sudo sh uninstall
[sudo] password for tmb: 
$ sudo sh ubuntu-packages 
Reading package lists... Done
Building dependency tree       
Reading state information... Done
build-essential is already the newest version.
imagemagick is already the newest version.
libpng12-dev is already the newest version.
libjpeg62-dev is already the newest version.
libtiff4-dev is already the newest version.
libgif-dev is already the newest version.
libsdl-gfx1.2-dev is already the newest version.
libsdl-image1.2-dev is already the newest version.
libsdl1.2-dev is already the newest version.
libavcodec-dev is already the newest version.
libavdevice-dev is already the newest version.
libavformat-dev is already the newest version.
libavutil-dev is already the newest version.
libavfilter-dev is already the newest version.
0 upgraded, 0 newly installed, 0 to remove and 46 not upgraded.
$ scons -j 4 sdl=1
scons: Reading SConscript files ...
compiling with high optimization
Checking for png_byte in C library png... yes
Checking for jpeg_std_error() in C library jpeg... yes
Checking for inflate() in C library tiff... yes
Checking for C++ header file SDL/SDL_gfxPrimitives.h... yes
Checking for C++ header file SDL/SDL.h... yes
scons: done reading SConscript files.
scons: Building targets ...
g++ -o commands/iuedges.o -c -g -O3 -fPIC -Wall -D__warn_unused_result__=__far__ -g -fPIC -I. -Icolib -Iimglib -Iimgio -Iimgbits -Iutils -Icomponents -Ividio commands/iuedges.cc
g++ -o imglib/imglabels.os -c -g -O3 -fPIC -Wall -D__warn_unused_result__=__far__ -g -fPIC -fPIC -I. -Icolib -Iimglib -Iimgio -Iimgbits -Iutils -Icomponents -Ividio imglib/imglabels.cc
g++ -o imglib/imgmisc.os -c -g -O3 -fPIC -Wall -D__warn_unused_result__=__far__ -g -fPIC -fPIC -I. -Icolib -Iimglib -Iimgio -Iimgbits -Iutils -Icomponents -Ividio imglib/imgmisc.cc
g++ -o imglib/imgrescale.os -c -g -O3 -fPIC -Wall -D__warn_unused_result__=__far__ -g -fPIC -fPIC -I. -Icolib -Iimglib -Iimgio -Iimgbits -Iutils -Icomponents -Ividio imglib/imgrescale.cc
g++ -o imglib/imggraymorph.os -c -g -O3 -fPIC -Wall -D__warn_unused_result__=__far__ -g -fPIC -fPIC -I. -Icolib -Iimglib -Iimgio -Iimgbits -Iutils -Icomponents -Ividio imglib/imggraymorph.cc
g++ -o imglib/imgops.os -c -g -O3 -fPIC -Wall -D__warn_unused_result__=__far__ -g -fPIC -fPIC -I. -Icolib -Iimglib -Iimgio -Iimgbits -Iutils -Icomponents -Ividio imglib/imgops.cc
g++ -o imglib/imggauss.os -c -g -O3 -fPIC -Wall -D__warn_unused_result__=__far__ -g -fPIC -fPIC -I. -Icolib -Iimglib -Iimgio -Iimgbits -Iutils -Icomponents -Ividio imglib/imggauss.cc
g++ -o imglib/imgfilters.os -c -g -O3 -fPIC -Wall -D__warn_unused_result__=__far__ -g -fPIC -fPIC -I. -Icolib -Iimglib -Iimgio -Iimgbits -Iutils -Icomponents -Ividio imglib/imgfilters.cc
g++ -o imglib/imgedges.os -c -g -O3 -fPIC -Wall -D__warn_unused_result__=__far__ -g -fPIC -fPIC -I. -Icolib -Iimglib -Iimgio -Iimgbits -Iutils -Icomponents -Ividio imglib/imgedges.cc
g++ -o imglib/imgbrushfire.os -c -g -O3 -fPIC -Wall -D__warn_unused_result__=__far__ -g -fPIC -fPIC -I. -Icolib -Iimglib -Iimgio -Iimgbits -Iutils -Icomponents -Ividio imglib/imgbrushfire.cc
g++ -o imglib/imgtrace.os -c -g -O3 -fPIC -Wall -D__warn_unused_result__=__far__ -g -fPIC -fPIC -I. -Icolib -Iimglib -Iimgio -Iimgbits -Iutils -Icomponents -Ividio imglib/imgtrace.cc
g++ -o imglib/imgmap.os -c -g -O3 -fPIC -Wall -D__warn_unused_result__=__far__ -g -fPIC -fPIC -I. -Icolib -Iimglib -Iimgio -Iimgbits -Iutils -Icomponents -Ividio imglib/imgmap.cc
g++ -o imglib/imgthin.os -c -g -O3 -fPIC -Wall -D__warn_unused_result__=__far__ -g -fPIC -fPIC -I. -Icolib -Iimglib -Iimgio -Iimgbits -Iutils -Icomponents -Ividio imglib/imgthin.cc
g++ -o imglib/imgmorph.os -c -g -O3 -fPIC -Wall -D__warn_unused_result__=__far__ -g -fPIC -fPIC -I. -Icolib -Iimglib -Iimgio -Iimgbits -Iutils -Icomponents -Ividio imglib/imgmorph.cc
g++ -o imgbits/imgblit_c.os -c -g -O3 -fPIC -Wall -D__warn_unused_result__=__far__ -g -fPIC -fPIC -I. -Icolib -Iimglib -Iimgio -Iimgbits -Iutils -Icomponents -Ividio imgbits/imgblit_c.cc
g++ -o imgbits/imgbsmp.os -c -g -O3 -fPIC -Wall -D__warn_unused_result__=__far__ -g -fPIC -fPIC -I. -Icolib -Iimglib -Iimgio -Iimgbits -Iutils -Icomponents -Ividio imgbits/imgbsmp.cc
g++ -o imgbits/imgbits.os -c -g -O3 -fPIC -Wall -D__warn_unused_result__=__far__ -g -fPIC -fPIC -I. -Icolib -Iimglib -Iimgio -Iimgbits -Iutils -Icomponents -Ividio imgbits/imgbits.cc
g++ -o imgbits/imgblit.os -c -g -O3 -fPIC -Wall -D__warn_unused_result__=__far__ -g -fPIC -fPIC -I. -Icolib -Iimglib -Iimgio -Iimgbits -Iutils -Icomponents -Ividio imgbits/imgblit.cc
g++ -o imgbits/imgrle.os -c -g -O3 -fPIC -Wall -D__warn_unused_result__=__far__ -g -fPIC -fPIC -I. -Icolib -Iimglib -Iimgio -Iimgbits -Iutils -Icomponents -Ividio imgbits/imgrle.cc
g++ -o imgbits/imgbthin.os -c -g -O3 -fPIC -Wall -D__warn_unused_result__=__far__ -g -fPIC -fPIC -I. -Icolib -Iimglib -Iimgio -Iimgbits -Iutils -Icomponents -Ividio imgbits/imgbthin.cc
g++ -o imgio/autoinvert.os -c -g -O3 -fPIC -Wall -D__warn_unused_result__=__far__ -g -fPIC -fPIC -I. -Icolib -Iimglib -Iimgio -Iimgbits -Iutils -Icomponents -Ividio imgio/autoinvert.cc
g++ -o imgio/imgio.os -c -g -O3 -fPIC -Wall -D__warn_unused_result__=__far__ -g -fPIC -fPIC -I. -Icolib -Iimglib -Iimgio -Iimgbits -Iutils -Icomponents -Ividio imgio/imgio.cc
g++ -o imgio/io_jpeg.os -c -g -O3 -fPIC -Wall -D__warn_unused_result__=__far__ -g -fPIC -fPIC -I. -Icolib -Iimglib -Iimgio -Iimgbits -Iutils -Icomponents -Ividio imgio/io_jpeg.cc
g++ -o imgio/io_pbm.os -c -g -O3 -fPIC -Wall -D__warn_unused_result__=__far__ -g -fPIC -fPIC -I. -Icolib -Iimglib -Iimgio -Iimgbits -Iutils -Icomponents -Ividio imgio/io_pbm.cc
g++ -o imgio/io_png.os -c -g -O3 -fPIC -Wall -D__warn_unused_result__=__far__ -g -fPIC -fPIC -I. -Icolib -Iimglib -Iimgio -Iimgbits -Iutils -Icomponents -Ividio imgio/io_png.cc
g++ -o imgio/io_tiff.os -c -g -O3 -fPIC -Wall -D__warn_unused_result__=__far__ -g -fPIC -fPIC -I. -Icolib -Iimglib -Iimgio -Iimgbits -Iutils -Icomponents -Ividio imgio/io_tiff.cc
g++ -o components/components.os -c -g -O3 -fPIC -Wall -D__warn_unused_result__=__far__ -g -fPIC -fPIC -I. -Icolib -Iimglib -Iimgio -Iimgbits -Iutils -Icomponents -Ividio components/components.cc
g++ -o utils/dgraphics.os -c -g -O3 -fPIC -Wall -D__warn_unused_result__=__far__ -g -fPIC -fPIC -I. -Icolib -Iimglib -Iimgio -Iimgbits -Iutils -Icomponents -Ividio utils/dgraphics.cc
g++ -o utils/SDL_lines.os -c -g -O3 -fPIC -Wall -D__warn_unused_result__=__far__ -g -fPIC -fPIC -I. -Icolib -Iimglib -Iimgio -Iimgbits -Iutils -Icomponents -Ividio utils/SDL_lines.cc
g++ -o libiulib.so -shared imglib/imglabels.os imglib/imgmisc.os imglib/imgrescale.os imglib/imggraymorph.os imglib/imgops.os imglib/imggauss.os imglib/imgfilters.os imglib/imgedges.os imglib/imgbrushfire.os imglib/imgtrace.os imglib/imgmap.os imglib/imgthin.os imglib/imgmorph.os imgbits/imgblit_c.os imgbits/imgbsmp.os imgbits/imgbits.os imgbits/imgblit.os imgbits/imgrle.os imgbits/imgbthin.os imgio/autoinvert.os imgio/imgio.os imgio/io_jpeg.os imgio/io_pbm.os imgio/io_png.os imgio/io_tiff.os components/components.os utils/dgraphics.os utils/SDL_lines.os -L. -lpng -ljpeg -ltiff -lSDL -lSDL_gfx -lSDL_image
g++ -o commands/iuedges commands/iuedges.o -L. -lpng -ljpeg -ltiff -lSDL -lSDL_gfx -lSDL_image libiulib.so
scons: done building targets.
$ sudo scons -j 4 sdl=1 install
scons: Reading SConscript files ...
compiling with high optimization
Checking for png_byte in C library png... (cached) yes
Checking for jpeg_std_error() in C library jpeg... (cached) yes
Checking for inflate() in C library tiff... (cached) yes
Checking for C++ header file SDL/SDL_gfxPrimitives.h... (cached) yes
Checking for C++ header file SDL/SDL.h... (cached) yes
scons: done reading SConscript files.
scons: Building targets ...
Install file: "libiulib.so" as "/usr/local/lib/libiulib.so"
Install file: "utils/SDL_lines.h" as "/usr/local/include/iulib/SDL_lines.h"
Install file: "imgbits/bithacks.h" as "/usr/local/include/iulib/bithacks.h"
Install file: "imgio/autoinvert.h" as "/usr/local/include/iulib/autoinvert.h"
Install file: "components/components.h" as "/usr/local/include/iulib/components.h"
Install file: "utils/dgraphics.h" as "/usr/local/include/iulib/dgraphics.h"
Install file: "imgbits/imgbitptr.h" as "/usr/local/include/iulib/imgbitptr.h"
Install file: "imgbits/imgbits.h" as "/usr/local/include/iulib/imgbits.h"
Install file: "imglib/imgbrushfire.h" as "/usr/local/include/iulib/imgbrushfire.h"
Install file: "imglib/imgedges.h" as "/usr/local/include/iulib/imgedges.h"
Install file: "imglib/imgfilters.h" as "/usr/local/include/iulib/imgfilters.h"
Install file: "imglib/imggauss.h" as "/usr/local/include/iulib/imggauss.h"
Install file: "imglib/imggraymorph.h" as "/usr/local/include/iulib/imggraymorph.h"
Install file: "imgio/imgio.h" as "/usr/local/include/iulib/imgio.h"
Install file: "imglib/imglabels.h" as "/usr/local/include/iulib/imglabels.h"
Install file: "imglib/imglib.h" as "/usr/local/include/iulib/imglib.h"
Install file: "imglib/imgmap.h" as "/usr/local/include/iulib/imgmap.h"
Install file: "imglib/imgmisc.h" as "/usr/local/include/iulib/imgmisc.h"
Install file: "imglib/imgmorph.h" as "/usr/local/include/iulib/imgmorph.h"
Install file: "imglib/imgops.h" as "/usr/local/include/iulib/imgops.h"
Install file: "imglib/imgrescale.h" as "/usr/local/include/iulib/imgrescale.h"
Install file: "imgbits/imgrle.h" as "/usr/local/include/iulib/imgrle.h"
Install file: "imglib/imgthin.h" as "/usr/local/include/iulib/imgthin.h"
Install file: "imglib/imgtrace.h" as "/usr/local/include/iulib/imgtrace.h"
Install file: "imgio/io_jpeg.h" as "/usr/local/include/iulib/io_jpeg.h"
Install file: "imgio/io_pbm.h" as "/usr/local/include/iulib/io_pbm.h"
Install file: "imgio/io_png.h" as "/usr/local/include/iulib/io_png.h"
Install file: "imgio/io_tiff.h" as "/usr/local/include/iulib/io_tiff.h"
Install file: "imglib/iulib.h" as "/usr/local/include/iulib/iulib.h"
Install file: "vidio/vidio.h" as "/usr/local/include/iulib/vidio.h"
Install file: "colib/checks.h" as "/usr/local/include/colib/checks.h"
Install file: "colib/classifier.h" as "/usr/local/include/colib/classifier.h"
Install file: "colib/clib.h" as "/usr/local/include/colib/clib.h"
Install file: "colib/colib.h" as "/usr/local/include/colib/colib.h"
Install file: "colib/compat.h" as "/usr/local/include/colib/compat.h"
Install file: "colib/coords.h" as "/usr/local/include/colib/coords.h"
Install file: "colib/debugf.h" as "/usr/local/include/colib/debugf.h"
Install file: "colib/deprecation.h" as "/usr/local/include/colib/deprecation.h"
Install file: "colib/env.h" as "/usr/local/include/colib/env.h"
Install file: "colib/hash.h" as "/usr/local/include/colib/hash.h"
Install file: "colib/heap.h" as "/usr/local/include/colib/heap.h"
Install file: "colib/iarith.h" as "/usr/local/include/colib/iarith.h"
Install file: "colib/iustring.h" as "/usr/local/include/colib/iustring.h"
Install file: "colib/misc.h" as "/usr/local/include/colib/misc.h"
Install file: "colib/narray-binio.h" as "/usr/local/include/colib/narray-binio.h"
Install file: "colib/narray-ops.h" as "/usr/local/include/colib/narray-ops.h"
Install file: "colib/narray-util.h" as "/usr/local/include/colib/narray-util.h"
Install file: "colib/narray.h" as "/usr/local/include/colib/narray.h"
Install file: "colib/nbest.h" as "/usr/local/include/colib/nbest.h"
Install file: "colib/nustring.h" as "/usr/local/include/colib/nustring.h"
Install file: "colib/objlist.h" as "/usr/local/include/colib/objlist.h"
Install file: "colib/quicksort.h" as "/usr/local/include/colib/quicksort.h"
Install file: "colib/rowarrays.h" as "/usr/local/include/colib/rowarrays.h"
Install file: "colib/smartptr.h" as "/usr/local/include/colib/smartptr.h"
Install file: "colib/strbuf.h" as "/usr/local/include/colib/strbuf.h"
Install file: "colib/unionfind.h" as "/usr/local/include/colib/unionfind.h"
Install file: "colib/vec2.h" as "/usr/local/include/colib/vec2.h"
scons: done building targets.
$ cd ../ocropus
$ sudo sh uninstall
$ sudo sh ubuntu-packages 
Reading package lists... Done
Building dependency tree       
Reading state information... Done
build-essential is already the newest version.
imagemagick is already the newest version.
libpng12-dev is already the newest version.
libjpeg62-dev is already the newest version.
libtiff4-dev is already the newest version.
libgif-dev is already the newest version.
libsdl-gfx1.2-dev is already the newest version.
libsdl-image1.2-dev is already the newest version.
libsdl1.2-dev is already the newest version.
libavcodec-dev is already the newest version.
libavdevice-dev is already the newest version.
libavformat-dev is already the newest version.
libavutil-dev is already the newest version.
libavfilter-dev is already the newest version.
libgsl0-dev is already the newest version.
libblas-dev is already the newest version.
libsqlite3-dev is already the newest version.
python-dev is already the newest version.
swig1.3 is already the newest version.
zlib1g-dev is already the newest version.
The following extra packages will be installed:
  libleptonica tesseract-ocr-deu
The following NEW packages will be installed:
  libleptonica libleptonica-dev tesseract-ocr tesseract-ocr-deu
  tesseract-ocr-dev
0 upgraded, 5 newly installed, 0 to remove and 46 not upgraded.
Need to get 5366kB of archives.
After this operation, 15.4MB of additional disk space will be used.
Do you want to continue [Y/n]? y
Get:1 http://de.archive.ubuntu.com karmic/universe libleptonica 1.45-2 [389kB]
Get:2 http://de.archive.ubuntu.com karmic/universe libleptonica-dev 1.45-2 [788kB]
Get:3 http://de.archive.ubuntu.com karmic/universe tesseract-ocr-deu 2.00-1 [1376kB]
Get:4 http://de.archive.ubuntu.com karmic/universe tesseract-ocr 2.03-2ubuntu1 [909kB]
Get:5 http://de.archive.ubuntu.com karmic/universe tesseract-ocr-dev 2.03-2ubuntu1 [1903kB]
Fetched 5366kB in 4s (1260kB/s)
debconf: unable to initialize frontend: Dialog
debconf: (Dialog frontend will not work on a dumb terminal, an emacs shell buffer, or without a controlling terminal.)
debconf: falling back to frontend: Readline
Selecting previously deselected package libleptonica.
(Reading database ... 618814 files and directories currently installed.)
Unpacking libleptonica (from .../libleptonica_1.45-2_amd64.deb) ...
Selecting previously deselected package libleptonica-dev.
Unpacking libleptonica-dev (from .../libleptonica-dev_1.45-2_amd64.deb) ...
Selecting previously deselected package tesseract-ocr-deu.
Unpacking tesseract-ocr-deu (from .../tesseract-ocr-deu_2.00-1_all.deb) ...
Selecting previously deselected package tesseract-ocr.
Unpacking tesseract-ocr (from .../tesseract-ocr_2.03-2ubuntu1_amd64.deb) ...
Selecting previously deselected package tesseract-ocr-dev.
Unpacking tesseract-ocr-dev (from .../tesseract-ocr-dev_2.03-2ubuntu1_amd64.deb) ...
Processing triggers for man-db ...
Setting up libleptonica (1.45-2) ...

Setting up libleptonica-dev (1.45-2) ...
Setting up tesseract-ocr-deu (2.00-1) ...
Setting up tesseract-ocr (2.03-2ubuntu1) ...
Setting up tesseract-ocr-dev (2.03-2ubuntu1) ...
Processing triggers for libc-bin ...
ldconfig deferred processing now taking place
$ scons -j 4 omp=1
scons: Reading SConscript files ...
Checking for C++ library iulib... yes
Checking for C++ header file colib/colib.h... yes
Checking for C library dl... yes
Checking for C library gif... yes
Checking for C library tiff... yes
Checking for C library jpeg... yes
Checking for C library png... yes
Checking for C library SDL... yes
Checking for C library SDL_gfx... yes
scons: done reading SConscript files.
scons: Building targets ...
g++ -o commands/ocr-distance.o -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils commands/ocr-distance.cc
g++ -o ocr-layout/ocr-classify-zones.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-layout/ocr-classify-zones.cc
g++ -o ocr-layout/ocr-pageseg-xycut.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-layout/ocr-pageseg-xycut.cc
g++ -o ocr-layout/ocr-noisefilter.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-layout/ocr-noisefilter.cc
g++ -o ocr-layout/ocr-layout-rast.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-layout/ocr-layout-rast.cc
g++ -o ocr-layout/ocr-doc-clean-concomp.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-layout/ocr-doc-clean-concomp.cc
g++ -o ocr-layout/ocr-pageseg-wcuts.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-layout/ocr-pageseg-wcuts.cc
g++ -o ocr-layout/ocr-reading-order.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-layout/ocr-reading-order.cc
g++ -o ocr-layout/ocr-extract-gutters.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-layout/ocr-extract-gutters.cc
g++ -o ocr-layout/line-info.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-layout/line-info.cc
g++ -o ocr-layout/ocr-word-segmentation.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-layout/ocr-word-segmentation.cc
g++ -o ocr-layout/ocr-layout-smear.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-layout/ocr-layout-smear.cc
ocr-layout/line-info.cc: In function 'bool ocropus::get_extended_line_info(ocropus::TextLineExtended&, colib::intarray&)':
ocr-layout/line-info.cc:227: warning: 'bool ocropus::get_extended_line_info(float&, float&, float&, float&, float&, colib::intarray&)' is deprecated (declared at ocr-layout/line-info.cc:203)
ocr-layout/line-info.cc: In function 'bool ocropus::get_extended_line_info_using_ccs(ocropus::TextLineExtended&, colib::bytearray&)':
ocr-layout/line-info.cc:232: warning: 'bool ocropus::get_extended_line_info_using_ccs(float&, float&, float&, float&, float&, colib::bytearray&)' is deprecated (declared at ocr-layout/line-info.cc:214)
g++ -o ocr-layout/ocr-ctextline-rast-extended.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-layout/ocr-ctextline-rast-extended.cc
g++ -o ocr-layout/ocr-layout-rast1.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-layout/ocr-layout-rast1.cc
g++ -o ocr-layout/ocr-doc-clean.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-layout/ocr-doc-clean.cc
g++ -o ocr-layout/ocr-layout-1cp.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-layout/ocr-layout-1cp.cc
g++ -o ocr-layout/ocr-pageframe-rast.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-layout/ocr-pageframe-rast.cc
g++ -o ocr-layout/ocr-color-encode-layout.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-layout/ocr-color-encode-layout.cc
g++ -o ocr-layout/ocr-visualize-layout-rast.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-layout/ocr-visualize-layout-rast.cc
g++ -o ocr-layout/ocr-detect-columns.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-layout/ocr-detect-columns.cc
g++ -o ocr-layout/ocr-ctextline-rast.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-layout/ocr-ctextline-rast.cc
g++ -o ocr-layout/ocr-segmentations.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-layout/ocr-segmentations.cc
g++ -o ocr-layout/ocr-whitespace-cover.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-layout/ocr-whitespace-cover.cc
g++ -o ocr-layout/ocr-detect-paragraphs.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-layout/ocr-detect-paragraphs.cc
g++ -o ocr-layout/log-reg-data.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-layout/log-reg-data.cc
g++ -o ocr-layout/ocr-text-image-seg.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-layout/ocr-text-image-seg.cc
g++ -o ocr-layout/ocr-extract-rulings.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-layout/ocr-extract-rulings.cc
g++ -o ocr-layout/ocr-char-stats.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-layout/ocr-char-stats.cc
g++ -o ocr-layout/ocr-deskew-rast.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-layout/ocr-deskew-rast.cc
g++ -o ocr-binarize/ocr-binarize-range.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-binarize/ocr-binarize-range.cc
g++ -o ocr-binarize/ocr-binarize-otsu.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-binarize/ocr-binarize-otsu.cc
g++ -o ocr-binarize/ocr-binarize-sauvola.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-binarize/ocr-binarize-sauvola.cc
g++ -o ocr-binarize/ocr-cleanup.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-binarize/ocr-cleanup.cc
g++ -o ocr-pfst/ocrofst-io.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-pfst/ocrofst-io.cc
g++ -o ocr-pfst/ocrofst-util.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-pfst/ocrofst-util.cc
g++ -o ocr-pfst/ocrofst-impl.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-pfst/ocrofst-impl.cc
g++ -o ocr-pfst/beam-search.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-pfst/beam-search.cc
g++ -o ocr-pfst/a-star.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-pfst/a-star.cc
g++ -o ocr-pfst/lattice.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-pfst/lattice.cc
g++ -o ocr-pfst/ocrofst-heap.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-pfst/ocrofst-heap.cc
g++ -o ocr-commands/ocr-commands.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-commands/ocr-commands.cc
g++ -o ocr-commands/buildhtml.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-commands/buildhtml.cc
g++ -o ocr-commands/cinfo.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-commands/cinfo.cc
g++ -o ocr-commands/align.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-commands/align.cc
g++ -o ocr-commands/evaluation.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-commands/evaluation.cc
g++ -o ocr-commands/lines2fsts.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-commands/lines2fsts.cc
g++ -o ocr-commands/langmod.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-commands/langmod.cc
g++ -o ocr-line/glutils.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-line/glutils.cc
g++ -o ocr-line/glfmaps.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-line/glfmaps.cc
g++ -o ocr-line/glcuts.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-line/glcuts.cc
g++ -o ocr-line/glclass.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-line/glclass.cc
g++ -o ocr-line/linerec.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-line/linerec.cc
g++ -o ocr-line/glbits.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-line/glbits.cc
g++ -o ocr-lineseg/seg-cuts.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-lineseg/seg-cuts.cc
g++ -o ocr-lineseg/ocr-cseg-ccs.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-lineseg/ocr-cseg-ccs.cc
g++ -o ocr-lineseg/seg-ccs.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-lineseg/seg-ccs.cc
g++ -o ocr-lineseg/ocr-cseg-projection.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-lineseg/ocr-cseg-projection.cc
g++ -o ocr-lineseg/seg-skel.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-lineseg/seg-skel.cc
g++ -o ocr-lineseg/seg-eval.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-lineseg/seg-eval.cc
g++ -o ocr-voronoi/output.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-voronoi/output.cc
g++ -o ocr-voronoi/heap.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-voronoi/heap.cc
g++ -o ocr-voronoi/img_to_site.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-voronoi/img_to_site.cc
g++ -o ocr-voronoi/label_func.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-voronoi/label_func.cc
g++ -o ocr-voronoi/voronoi-pageseg.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-voronoi/voronoi-pageseg.cc
g++ -o ocr-voronoi/read_image.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-voronoi/read_image.cc
g++ -o ocr-voronoi/memory.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-voronoi/memory.cc
g++ -o ocr-voronoi/dinfo.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-voronoi/dinfo.cc
g++ -o ocr-voronoi/sites.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-voronoi/sites.cc
g++ -o ocr-voronoi/usage.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-voronoi/usage.cc
g++ -o ocr-voronoi/cline.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-voronoi/cline.cc
g++ -o ocr-voronoi/voronoi-ocropus.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-voronoi/voronoi-ocropus.cc
g++ -o ocr-voronoi/geometry.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-voronoi/geometry.cc
g++ -o ocr-voronoi/bit_func.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-voronoi/bit_func.cc
g++ -o ocr-voronoi/edgelist.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-voronoi/edgelist.cc
g++ -o ocr-voronoi/hash.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-voronoi/hash.cc
g++ -o ocr-voronoi/voronoi.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-voronoi/voronoi.cc
g++ -o ocr-voronoi/erase.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-voronoi/erase.cc
g++ -o ocr-voronoi/draw_line.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-voronoi/draw_line.cc
g++ -o ocr-utils/xml-entities.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-utils/xml-entities.cc
g++ -o ocr-utils/grouper.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-utils/grouper.cc
g++ -o ocr-utils/pagesegs.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-utils/pagesegs.cc
g++ -o ocr-utils/didegrade.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-utils/didegrade.cc
g++ -o ocr-utils/bookstore.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-utils/bookstore.cc
g++ -o ocr-utils/logger.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-utils/logger.cc
g++ -o ocr-utils/sysutil.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-utils/sysutil.cc
g++ -o ocr-utils/linesegs.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-utils/linesegs.cc
g++ -o ocr-utils/ocr-utils.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-utils/ocr-utils.cc
g++ -o ocr-utils/resource-path.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-utils/resource-path.cc
ocr-utils/ocr-utils.cc: In function 'void ocropus::crop_masked(colib::bytearray&, colib::bytearray&, colib::rectangle, colib::bytearray&, int, int)':
ocr-utils/ocr-utils.cc:49: warning: 'bool ocropus::background_seems_black(colib::bytearray&)' is deprecated (declared at ocr-utils/docproc.h:60)
ocr-utils/ocr-utils.cc:49: warning: 'bool ocropus::background_seems_black(colib::bytearray&)' is deprecated (declared at ocr-utils/docproc.h:60)
g++ -o ocr-utils/editdist.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-utils/editdist.cc
g++ -o ocr-utils/init-ocropus.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils ocr-utils/init-ocropus.cc
g++ -o version.os -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -fPIC -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils version.cc
g++ -o commands/ocropus.o -c -DDATADIR='"/usr/local/share/ocropus"' -g -fPIC -O2 -Wall -Wno-sign-compare -Wno-write-strings -Wno-unknown-pragmas -D__warn_unused_result__=__far__ -D_BACKWARD_BACKWARD_WARNING_H=1 -fopenmp -DHAVE_SQLITE3 -I/usr/local/include -Iocr-layout -Iocr-binarize -Iocr-pfst -Iocr-leptonica -Iocr-commands -Iocr-line -Iocr-lineseg -Iocr-voronoi -Iocr-utils commands/ocropus.cc
g++ -o libocropus.so -fopenmp -shared ocr-layout/ocr-classify-zones.os ocr-layout/ocr-pageseg-xycut.os ocr-layout/ocr-noisefilter.os ocr-layout/ocr-layout-rast.os ocr-layout/ocr-doc-clean-concomp.os ocr-layout/ocr-pageseg-wcuts.os ocr-layout/ocr-reading-order.os ocr-layout/ocr-extract-gutters.os ocr-layout/line-info.os ocr-layout/ocr-word-segmentation.os ocr-layout/ocr-layout-smear.os ocr-layout/ocr-ctextline-rast-extended.os ocr-layout/ocr-layout-rast1.os ocr-layout/ocr-doc-clean.os ocr-layout/ocr-layout-1cp.os ocr-layout/ocr-pageframe-rast.os ocr-layout/ocr-color-encode-layout.os ocr-layout/ocr-visualize-layout-rast.os ocr-layout/ocr-detect-columns.os ocr-layout/ocr-ctextline-rast.os ocr-layout/ocr-segmentations.os ocr-layout/ocr-whitespace-cover.os ocr-layout/ocr-detect-paragraphs.os ocr-layout/log-reg-data.os ocr-layout/ocr-text-image-seg.os ocr-layout/ocr-extract-rulings.os ocr-layout/ocr-char-stats.os ocr-layout/ocr-deskew-rast.os ocr-binarize/ocr-binarize-range.os ocr-binarize/ocr-binarize-otsu.os ocr-binarize/ocr-binarize-sauvola.os ocr-binarize/ocr-cleanup.os ocr-pfst/ocrofst-io.os ocr-pfst/ocrofst-util.os ocr-pfst/ocrofst-impl.os ocr-pfst/beam-search.os ocr-pfst/a-star.os ocr-pfst/lattice.os ocr-pfst/ocrofst-heap.os ocr-commands/ocr-commands.os ocr-commands/buildhtml.os ocr-commands/cinfo.os ocr-commands/align.os ocr-commands/evaluation.os ocr-commands/lines2fsts.os ocr-commands/langmod.os ocr-line/glutils.os ocr-line/glfmaps.os ocr-line/glcuts.os ocr-line/glclass.os ocr-line/linerec.os ocr-line/glbits.os ocr-lineseg/seg-cuts.os ocr-lineseg/ocr-cseg-ccs.os ocr-lineseg/seg-ccs.os ocr-lineseg/ocr-cseg-projection.os ocr-lineseg/seg-skel.os ocr-lineseg/seg-eval.os ocr-voronoi/output.os ocr-voronoi/heap.os ocr-voronoi/img_to_site.os ocr-voronoi/label_func.os ocr-voronoi/voronoi-pageseg.os ocr-voronoi/read_image.os ocr-voronoi/memory.os ocr-voronoi/dinfo.os ocr-voronoi/sites.os ocr-voronoi/usage.os ocr-voronoi/cline.os ocr-voronoi/voronoi-ocropus.os ocr-voronoi/geometry.os ocr-voronoi/bit_func.os ocr-voronoi/edgelist.os ocr-voronoi/hash.os ocr-voronoi/voronoi.os ocr-voronoi/erase.os ocr-voronoi/draw_line.os ocr-utils/xml-entities.os ocr-utils/grouper.os ocr-utils/pagesegs.os ocr-utils/didegrade.os ocr-utils/bookstore.os ocr-utils/logger.os ocr-utils/sysutil.os ocr-utils/linesegs.os ocr-utils/ocr-utils.os ocr-utils/resource-path.os ocr-utils/editdist.os ocr-utils/init-ocropus.os version.os -L/usr/local/lib -L. -liulib -liulib -ldl -ldl -ltiff -ljpeg -lpng -lgif -lgif -ltiff -ljpeg -lpng -lSDL -lSDL_gfx -lSDL -lSDL_gfx -lsqlite3
g++ -o commands/ocropus -fopenmp commands/ocropus.o -L/usr/local/lib -L. libocropus.so
g++ -o commands/ocr-distance -fopenmp commands/ocr-distance.o -L/usr/local/lib -L. libocropus.so
scons: done building targets.
$ sudo scons -j 4 omp=1 install
scons: Reading SConscript files ...
Checking for C++ library iulib... (cached) yes
Checking for C++ header file colib/colib.h... (cached) yes
Checking for C library dl... (cached) yes
Checking for C library gif... (cached) yes
Checking for C library tiff... (cached) yes
Checking for C library jpeg... (cached) yes
Checking for C library png... (cached) yes
Checking for C library SDL... (cached) yes
Checking for C library SDL_gfx... (cached) yes
scons: done reading SConscript files.
scons: Building targets ...
gunzip -9v < data/models/ocr-dict-case.fst.gz > /usr/local/share/ocropus/models/ocr-dict-case.fst
gunzip -9v < data/models/default.fst.gz > /usr/local/share/ocropus/models/default.fst
Install file: "commands/ocr-distance" as "/usr/local/bin/ocr-distance"
Install file: "commands/ocropus" as "/usr/local/bin/ocropus"
Install file: "libocropus.so" as "/usr/local/lib/libocropus.so"
Install file: "ocr-pfst/a-star.h" as "/usr/local/include/ocropus/a-star.h"
Install file: "ocr-utils/arraypaint.h" as "/usr/local/include/ocropus/arraypaint.h"
Install file: "ocr-utils/bookstore.h" as "/usr/local/include/ocropus/bookstore.h"
Install file: "ocr-voronoi/defs.h" as "/usr/local/include/ocropus/defs.h"
Install file: "ocr-voronoi/const.h" as "/usr/local/include/ocropus/const.h"
Install file: "ocr-utils/didegrade.h" as "/usr/local/include/ocropus/didegrade.h"
Install file: "ocr-utils/docproc.h" as "/usr/local/include/ocropus/docproc.h"
Install file: "ocr-utils/editdist.h" as "/usr/local/include/ocropus/editdist.h"
Install file: "ocr-utils/enumerator.h" as "/usr/local/include/ocropus/enumerator.h"
Install file: "ocr-voronoi/extern.h" as "/usr/local/include/ocropus/extern.h"
Install file: "ocr-pfst/fst-heap.h" as "/usr/local/include/ocropus/fst-heap.h"
Install file: "ocr-pfst/fst-io.h" as "/usr/local/include/ocropus/fst-io.h"
Install file: "ocr-voronoi/function.h" as "/usr/local/include/ocropus/function.h"
Install file: "ocr-line/glclass.h" as "/usr/local/include/ocropus/glclass.h"
Install file: "ocr-line/gldataset.h" as "/usr/local/include/ocropus/gldataset.h"
Install file: "ocr-line/glcuts.h" as "/usr/local/include/ocropus/glcuts.h"
Install file: "ocr-line/glfmaps.h" as "/usr/local/include/ocropus/glfmaps.h"
Install file: "ocr-line/glinerec.h" as "/usr/local/include/ocropus/glinerec.h"
Install file: "ocr-line/gliovecs.h" as "/usr/local/include/ocropus/gliovecs.h"
Install file: "ocr-line/glutils.h" as "/usr/local/include/ocropus/glutils.h"
Install file: "ocr-utils/grid.h" as "/usr/local/include/ocropus/grid.h"
Install file: "ocr-utils/grouper.h" as "/usr/local/include/ocropus/grouper.h"
Install file: "ocr-line/gsl.h" as "/usr/local/include/ocropus/gsl.h"
Install file: "ocr-utils/init-ocropus.h" as "/usr/local/include/ocropus/init-ocropus.h"
Install file: "ocr-pfst/lattice.h" as "/usr/local/include/ocropus/lattice.h"
Install file: "ocr-layout/line-info.h" as "/usr/local/include/ocropus/line-info.h"
Install file: "ocr-utils/linesegs.h" as "/usr/local/include/ocropus/linesegs.h"
Install file: "ocr-layout/log-reg-data.h" as "/usr/local/include/ocropus/log-reg-data.h"
Install file: "ocr-utils/logger.h" as "/usr/local/include/ocropus/logger.h"
Install file: "ocr-layout/ocr-char-stats.h" as "/usr/local/include/ocropus/ocr-char-stats.h"
Install file: "ocr-layout/ocr-classify-zones.h" as "/usr/local/include/ocropus/ocr-classify-zones.h"
Install file: "ocr-layout/ocr-color-encode-layout.h" as "/usr/local/include/ocropus/ocr-color-encode-layout.h"
Install file: "ocr-commands/ocr-commands.h" as "/usr/local/include/ocropus/ocr-commands.h"
Install file: "ocr-layout/ocr-ctextline-rast-extended.h" as "/usr/local/include/ocropus/ocr-ctextline-rast-extended.h"
Install file: "ocr-layout/ocr-ctextline-rast.h" as "/usr/local/include/ocropus/ocr-ctextline-rast.h"
Install file: "ocr-layout/ocr-deskew-rast.h" as "/usr/local/include/ocropus/ocr-deskew-rast.h"
Install file: "ocr-layout/ocr-detect-columns.h" as "/usr/local/include/ocropus/ocr-detect-columns.h"
Install file: "ocr-layout/ocr-detect-paragraphs.h" as "/usr/local/include/ocropus/ocr-detect-paragraphs.h"
Install file: "ocr-layout/ocr-doc-clean-concomp.h" as "/usr/local/include/ocropus/ocr-doc-clean-concomp.h"
Install file: "ocr-layout/ocr-doc-clean.h" as "/usr/local/include/ocropus/ocr-doc-clean.h"
Install file: "ocr-layout/ocr-extract-gutters.h" as "/usr/local/include/ocropus/ocr-extract-gutters.h"
Install file: "ocr-layout/ocr-extract-rulings.h" as "/usr/local/include/ocropus/ocr-extract-rulings.h"
Install file: "ocr-layout/ocr-layout-internal.h" as "/usr/local/include/ocropus/ocr-layout-internal.h"
Install file: "ocr-layout/ocr-layout-rast.h" as "/usr/local/include/ocropus/ocr-layout-rast.h"
Install file: "ocr-layout/ocr-layout-structs.h" as "/usr/local/include/ocropus/ocr-layout-structs.h"
Install file: "ocr-layout/ocr-layout.h" as "/usr/local/include/ocropus/ocr-layout.h"
Install file: "ocr-layout/ocr-noisefilter.h" as "/usr/local/include/ocropus/ocr-noisefilter.h"
Install file: "ocr-pfst/ocr-openfst.h" as "/usr/local/include/ocropus/ocr-openfst.h"
Install file: "ocr-layout/ocr-pageframe-rast.h" as "/usr/local/include/ocropus/ocr-pageframe-rast.h"
Install file: "ocr-layout/ocr-pageseg-wcuts.h" as "/usr/local/include/ocropus/ocr-pageseg-wcuts.h"
Install file: "ocr-layout/ocr-pageseg-xycut.h" as "/usr/local/include/ocropus/ocr-pageseg-xycut.h"
Install file: "ocr-layout/ocr-reading-order.h" as "/usr/local/include/ocropus/ocr-reading-order.h"
Install file: "ocr-pfst/ocr-pfst.h" as "/usr/local/include/ocropus/ocr-pfst.h"
Install file: "ocr-layout/ocr-segmentations.h" as "/usr/local/include/ocropus/ocr-segmentations.h"
Install file: "ocr-leptonica/ocr-text-image-seg-leptonica.h" as "/usr/local/include/ocropus/ocr-text-image-seg-leptonica.h"
Install file: "ocr-layout/ocr-text-image-seg.h" as "/usr/local/include/ocropus/ocr-text-image-seg.h"
Install file: "ocr-utils/ocr-utils.h" as "/usr/local/include/ocropus/ocr-utils.h"
Install file: "ocr-layout/ocr-visualize-layout-rast.h" as "/usr/local/include/ocropus/ocr-visualize-layout-rast.h"
Install file: "ocr-layout/ocr-whitespace-cover.h" as "/usr/local/include/ocropus/ocr-whitespace-cover.h"
Install file: "ocr-layout/ocr-word-segmentation.h" as "/usr/local/include/ocropus/ocr-word-segmentation.h"
Install file: "ocr-utils/ocrinterfaces.h" as "/usr/local/include/ocropus/ocrinterfaces.h"
Install file: "ocr-utils/ocropus.h" as "/usr/local/include/ocropus/ocropus.h"
Install file: "ocr-utils/pages.h" as "/usr/local/include/ocropus/pages.h"
Install file: "ocr-utils/pagesegs.h" as "/usr/local/include/ocropus/pagesegs.h"
Install file: "ocr-utils/queue.h" as "/usr/local/include/ocropus/queue.h"
Install file: "ocr-voronoi/read_image.h" as "/usr/local/include/ocropus/read_image.h"
Install file: "ocr-utils/resource-path.h" as "/usr/local/include/ocropus/resource-path.h"
Install file: "ocr-lineseg/seg-eval.h" as "/usr/local/include/ocropus/seg-eval.h"
Install file: "ocr-utils/segmentation.h" as "/usr/local/include/ocropus/segmentation.h"
Install file: "ocr-utils/sysutil.h" as "/usr/local/include/ocropus/sysutil.h"
Install file: "ocr-utils/tesseract.h" as "/usr/local/include/ocropus/tesseract.h"
Install file: "ocr-utils/stringutil.h" as "/usr/local/include/ocropus/stringutil.h"
Install file: "ocr-voronoi/voronoi-ocropus.h" as "/usr/local/include/ocropus/voronoi-ocropus.h"
Install file: "ocr-utils/xml-entities.h" as "/usr/local/include/ocropus/xml-entities.h"
Install file: "data/models/default.fst.gz" as "/usr/local/share/ocropus/models/default.fst.gz"
Install file: "data/models/default.model" as "/usr/local/share/ocropus/models/default.model"
Install file: "data/models/latin3-full.model" as "/usr/local/share/ocropus/models/latin3-full.model"
Install file: "data/models/ocr-dict-case.fst.gz" as "/usr/local/share/ocropus/models/ocr-dict-case.fst.gz"
Install file: "data/words/en-us" as "/usr/local/share/ocropus/words/en-us"
scons: done building targets.
$ cd ..
$ tar -zxvf openfst-1.1.tar.gz 
openfst-1.1/
openfst-1.1/src/
openfst-1.1/src/include/
openfst-1.1/src/include/fst/
openfst-1.1/src/include/fst/config.h.in
openfst-1.1/src/include/fst/arc.h
openfst-1.1/src/include/fst/determinize.h
openfst-1.1/src/include/fst/intersect.h
openfst-1.1/src/include/fst/queue.h
openfst-1.1/src/include/fst/statesort.h
openfst-1.1/src/include/fst/arcfilter.h
openfst-1.1/src/include/fst/dfs-visit.h
openfst-1.1/src/include/fst/invert.h
openfst-1.1/src/include/fst/randequivalent.h
openfst-1.1/src/include/fst/string-weight.h
openfst-1.1/src/include/fst/arcmerge.h
openfst-1.1/src/include/fst/difference.h
openfst-1.1/src/include/fst/lexicographic-weight.h
openfst-1.1/src/include/fst/randgen.h
openfst-1.1/src/include/fst/symbol-table.h
openfst-1.1/src/include/fst/arcsort.h
openfst-1.1/src/include/fst/encode.h
openfst-1.1/src/include/fst/lock.h
openfst-1.1/src/include/fst/random-weight.h
openfst-1.1/src/include/fst/synchronize.h
openfst-1.1/src/include/fst/arcsum.h
openfst-1.1/src/include/fst/epsnormalize.h
openfst-1.1/src/include/fst/log.h
openfst-1.1/src/include/fst/rational.h
openfst-1.1/src/include/fst/test-properties.h
openfst-1.1/src/include/fst/cache.h
openfst-1.1/src/include/fst/equal.h
openfst-1.1/src/include/fst/map.h
openfst-1.1/src/include/fst/register.h
openfst-1.1/src/include/fst/topsort.h
openfst-1.1/src/include/fst/closure.h
openfst-1.1/src/include/fst/equivalent.h
openfst-1.1/src/include/fst/matcher.h
openfst-1.1/src/include/fst/relabel.h
openfst-1.1/src/include/fst/union-find.h
openfst-1.1/src/include/fst/compact-fst.h
openfst-1.1/src/include/fst/expanded-fst.h
openfst-1.1/src/include/fst/minimize.h
openfst-1.1/src/include/fst/replace.h
openfst-1.1/src/include/fst/union.h
openfst-1.1/src/include/fst/compat.h
openfst-1.1/src/include/fst/factor-weight.h
openfst-1.1/src/include/fst/mutable-fst.h
openfst-1.1/src/include/fst/reverse.h
openfst-1.1/src/include/fst/util.h
openfst-1.1/src/include/fst/complement.h
openfst-1.1/src/include/fst/flags.h
openfst-1.1/src/include/fst/partition.h
openfst-1.1/src/include/fst/reweight.h
openfst-1.1/src/include/fst/vector-fst.h
openfst-1.1/src/include/fst/compose-filter.h
openfst-1.1/src/include/fst/float-weight.h
openfst-1.1/src/include/fst/product-weight.h
openfst-1.1/src/include/fst/rmepsilon.h
openfst-1.1/src/include/fst/verify.h
openfst-1.1/src/include/fst/compose.h
openfst-1.1/src/include/fst/fst-decl.h
openfst-1.1/src/include/fst/project.h
openfst-1.1/src/include/fst/rmfinalepsilon.h
openfst-1.1/src/include/fst/visit.h
openfst-1.1/src/include/fst/concat.h
openfst-1.1/src/include/fst/fst.h
openfst-1.1/src/include/fst/properties.h
openfst-1.1/src/include/fst/shortest-distance.h
openfst-1.1/src/include/fst/weight.h
openfst-1.1/src/include/fst/connect.h
openfst-1.1/src/include/fst/fstlib.h
openfst-1.1/src/include/fst/prune.h
openfst-1.1/src/include/fst/shortest-path.h
openfst-1.1/src/include/fst/const-fst.h
openfst-1.1/src/include/fst/heap.h
openfst-1.1/src/include/fst/push.h
openfst-1.1/src/include/fst/state-table.h
openfst-1.1/src/include/fst/main.h
openfst-1.1/src/include/fst/mains.h
openfst-1.1/src/include/fst/text-io.h
openfst-1.1/src/include/fst/slist.h
openfst-1.1/src/include/fst/pair-weight.h
openfst-1.1/src/include/fst/config.h
openfst-1.1/src/include/Makefile.am
openfst-1.1/src/include/Makefile.in
openfst-1.1/src/Makefile.am
openfst-1.1/src/Makefile.in
openfst-1.1/src/lib/
openfst-1.1/src/lib/Makefile.am
openfst-1.1/src/lib/Makefile.in
openfst-1.1/src/lib/compat.cc
openfst-1.1/src/lib/flags.cc
openfst-1.1/src/lib/fst.cc
openfst-1.1/src/lib/properties.cc
openfst-1.1/src/lib/symbol-table.cc
openfst-1.1/src/lib/util.cc
openfst-1.1/src/bin/
openfst-1.1/src/bin/Makefile.am
openfst-1.1/src/bin/Makefile.in
openfst-1.1/src/bin/main.cc
openfst-1.1/src/bin/fstarcsort.cc
openfst-1.1/src/bin/arcsort-main.h
openfst-1.1/src/bin/fstclosure.cc
openfst-1.1/src/bin/closure-main.h
openfst-1.1/src/bin/fstcompile.cc
openfst-1.1/src/bin/compile-main.h
openfst-1.1/src/bin/fstcompose.cc
openfst-1.1/src/bin/compose-main.h
openfst-1.1/src/bin/fstconcat.cc
openfst-1.1/src/bin/concat-main.h
openfst-1.1/src/bin/fstconnect.cc
openfst-1.1/src/bin/connect-main.h
openfst-1.1/src/bin/fstconvert.cc
openfst-1.1/src/bin/convert-main.h
openfst-1.1/src/bin/fstdeterminize.cc
openfst-1.1/src/bin/determinize-main.h
openfst-1.1/src/bin/fstdifference.cc
openfst-1.1/src/bin/difference-main.h
openfst-1.1/src/bin/fstdraw.cc
openfst-1.1/src/bin/draw-main.h
openfst-1.1/src/bin/fstencode.cc
openfst-1.1/src/bin/encode-main.h
openfst-1.1/src/bin/fstepsnormalize.cc
openfst-1.1/src/bin/epsnormalize-main.h
openfst-1.1/src/bin/fstequal.cc
openfst-1.1/src/bin/equal-main.h
openfst-1.1/src/bin/fstequivalent.cc
openfst-1.1/src/bin/equivalent-main.h
openfst-1.1/src/bin/fstinfo.cc
openfst-1.1/src/bin/info-main.h
openfst-1.1/src/bin/fstintersect.cc
openfst-1.1/src/bin/intersect-main.h
openfst-1.1/src/bin/fstinvert.cc
openfst-1.1/src/bin/invert-main.h
openfst-1.1/src/bin/fstmap.cc
openfst-1.1/src/bin/map-main.h
openfst-1.1/src/bin/fstminimize.cc
openfst-1.1/src/bin/minimize-main.h
openfst-1.1/src/bin/fstprint.cc
openfst-1.1/src/bin/print-main.h
openfst-1.1/src/bin/fstproject.cc
openfst-1.1/src/bin/project-main.h
openfst-1.1/src/bin/fstprune.cc
openfst-1.1/src/bin/prune-main.h
openfst-1.1/src/bin/fstpush.cc
openfst-1.1/src/bin/push-main.h
openfst-1.1/src/bin/fstrandgen.cc
openfst-1.1/src/bin/randgen-main.h
openfst-1.1/src/bin/fstrelabel.cc
openfst-1.1/src/bin/relabel-main.h
openfst-1.1/src/bin/fstreplace.cc
openfst-1.1/src/bin/replace-main.h
openfst-1.1/src/bin/fstreverse.cc
openfst-1.1/src/bin/reverse-main.h
openfst-1.1/src/bin/fstreweight.cc
openfst-1.1/src/bin/reweight-main.h
openfst-1.1/src/bin/fstrmepsilon.cc
openfst-1.1/src/bin/rmepsilon-main.h
openfst-1.1/src/bin/fstshortestdistance.cc
openfst-1.1/src/bin/shortest-distance-main.h
openfst-1.1/src/bin/fstshortestpath.cc
openfst-1.1/src/bin/shortest-path-main.h
openfst-1.1/src/bin/fstsynchronize.cc
openfst-1.1/src/bin/synchronize-main.h
openfst-1.1/src/bin/fsttopsort.cc
openfst-1.1/src/bin/topsort-main.h
openfst-1.1/src/bin/fstunion.cc
openfst-1.1/src/bin/union-main.h
openfst-1.1/src/test/
openfst-1.1/src/test/Makefile.am
openfst-1.1/src/test/Makefile.in
openfst-1.1/src/test/algo_test.cc
openfst-1.1/src/test/fst_test.cc
openfst-1.1/src/test/weight_test.cc
openfst-1.1/src/test/weight-tester.h
openfst-1.1/README
openfst-1.1/configure.ac
openfst-1.1/aclocal.m4
openfst-1.1/Makefile.am
openfst-1.1/Makefile.in
openfst-1.1/config.h.in
openfst-1.1/configure
openfst-1.1/AUTHORS
openfst-1.1/COPYING
openfst-1.1/INSTALL
openfst-1.1/NEWS
openfst-1.1/config.guess
openfst-1.1/config.sub
openfst-1.1/depcomp
openfst-1.1/install-sh
openfst-1.1/ltmain.sh
openfst-1.1/missing
$ cd openfst-1.1
/home/tmb/temp/openfst-1.1
$ make -j 4
make: *** No targets specified and no makefile found.  Stop.
$ configure
checking for a BSD-compatible install... /usr/bin/install -c
checking whether build environment is sane... yes
checking for a thread-safe mkdir -p... /bin/mkdir -p
checking for gawk... gawk
checking whether make sets $(MAKE)... yes
checking for g++... g++
checking for C++ compiler default output file name... a.out
checking whether the C++ compiler works... yes
checking whether we are cross compiling... no
checking for suffix of executables... 
checking for suffix of object files... o
checking whether we are using the GNU C++ compiler... yes
checking whether g++ accepts -g... yes
checking for style of include used by make... GNU
checking dependency style of g++... gcc3
checking build system type... x86_64-unknown-linux-gnu
checking host system type... x86_64-unknown-linux-gnu
checking for gcc... gcc
checking whether we are using the GNU C compiler... yes
checking whether gcc accepts -g... yes
checking for gcc option to accept ISO C89... none needed
checking dependency style of gcc... gcc3
checking for a sed that does not truncate output... /bin/sed
checking for grep that handles long lines and -e... /bin/grep
checking for egrep... /bin/grep -E
checking for ld used by gcc... /usr/bin/ld
checking if the linker (/usr/bin/ld) is GNU ld... yes
checking for /usr/bin/ld option to reload object files... -r
checking for BSD-compatible nm... /usr/bin/nm -B
checking whether ln -s works... yes
checking how to recognize dependent libraries... pass_all
checking how to run the C preprocessor... gcc -E
checking for ANSI C header files... yes
checking for sys/types.h... yes
checking for sys/stat.h... yes
checking for stdlib.h... yes
checking for string.h... yes
checking for memory.h... yes
checking for strings.h... yes
checking for inttypes.h... yes
checking for stdint.h... yes
checking for unistd.h... yes
checking dlfcn.h usability... yes
checking dlfcn.h presence... yes
checking for dlfcn.h... yes
checking how to run the C++ preprocessor... g++ -E
checking for g77... g77
checking whether we are using the GNU Fortran 77 compiler... yes
checking whether g77 accepts -g... yes
checking the maximum length of command line arguments... 1635000
checking command to parse /usr/bin/nm -B output from gcc object... ok
checking for objdir... .libs
checking for ar... ar
checking for ranlib... ranlib
checking for strip... strip
checking if gcc supports -fno-rtti -fno-exceptions... no
checking for gcc option to produce PIC... -fPIC
checking if gcc PIC flag -fPIC works... yes
checking if gcc static flag -static works... yes
checking if gcc supports -c -o file.o... yes
checking whether the gcc linker (/usr/bin/ld -m elf_x86_64) supports shared libraries... yes
checking whether -lc should be explicitly linked in... no
checking dynamic linker characteristics... GNU/Linux ld.so
checking how to hardcode library paths into programs... immediate
checking whether stripping libraries is possible... yes
checking if libtool supports shared libraries... yes
checking whether to build shared libraries... yes
checking whether to build static libraries... yes
configure: creating libtool
appending configuration tag "CXX" to libtool
checking for ld used by g++... /usr/bin/ld -m elf_x86_64
checking if the linker (/usr/bin/ld -m elf_x86_64) is GNU ld... yes
checking whether the g++ linker (/usr/bin/ld -m elf_x86_64) supports shared libraries... yes
checking for g++ option to produce PIC... -fPIC
checking if g++ PIC flag -fPIC works... yes
checking if g++ static flag -static works... yes
checking if g++ supports -c -o file.o... yes
checking whether the g++ linker (/usr/bin/ld -m elf_x86_64) supports shared libraries... yes
checking dynamic linker characteristics... GNU/Linux ld.so
(cached) (cached) checking how to hardcode library paths into programs... immediate
appending configuration tag "F77" to libtool
checking if libtool supports shared libraries... yes
checking whether to build shared libraries... yes
checking whether to build static libraries... yes
checking for g77 option to produce PIC... -fPIC
checking if g77 PIC flag -fPIC works... yes
checking if g77 static flag -static works... yes
checking if g77 supports -c -o file.o... yes
checking whether the g77 linker (/usr/bin/ld -m elf_x86_64) supports shared libraries... yes
checking dynamic linker characteristics... GNU/Linux ld.so
(cached) (cached) checking how to hardcode library paths into programs... immediate
checking for std::tr1::hash<long long unsigned>... yes
checking for __gnu_cxx::slist<int>... yes
configure: creating ./config.status
config.status: creating Makefile
config.status: creating src/Makefile
config.status: creating src/include/Makefile
config.status: creating src/lib/Makefile
config.status: creating src/bin/Makefile
config.status: creating src/test/Makefile
config.status: creating config.h
config.status: creating src/include/fst/config.h
config.status: src/include/fst/config.h is unchanged
config.status: executing depfiles commands
$ make -j 4
make  all-recursive
make[1]: Entering directory `/home/tmb/temp/openfst-1.1'
Making all in src
/home/tmb/temp/openfst-1.1/src
make[2]: Entering directory `/home/tmb/temp/openfst-1.1/src'
Making all in include
/home/tmb/temp/openfst-1.1/src/include
make[3]: Entering directory `/home/tmb/temp/openfst-1.1/src/include'
make[3]: Nothing to be done for `all'.
make[3]: Leaving directory `/home/tmb/temp/openfst-1.1/src/include'
Making all in lib
/home/tmb/temp/openfst-1.1/src/lib
make[3]: Entering directory `/home/tmb/temp/openfst-1.1/src/lib'
/bin/bash ../../libtool --tag=CXX   --mode=compile g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT compat.lo -MD -MP -MF .deps/compat.Tpo -c -o compat.lo compat.cc
/bin/bash ../../libtool --tag=CXX   --mode=compile g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT flags.lo -MD -MP -MF .deps/flags.Tpo -c -o flags.lo flags.cc
/bin/bash ../../libtool --tag=CXX   --mode=compile g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT fst.lo -MD -MP -MF .deps/fst.Tpo -c -o fst.lo fst.cc
/bin/bash ../../libtool --tag=CXX   --mode=compile g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT properties.lo -MD -MP -MF .deps/properties.Tpo -c -o properties.lo properties.cc
mkdir .libs
 g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst -I./../include -g -O2 -MT compat.lo -MD -MP -MF .deps/compat.Tpo -c compat.cc  -fPIC -DPIC -o .libs/compat.o
 g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst -I./../include -g -O2 -MT fst.lo -MD -MP -MF .deps/fst.Tpo -c fst.cc  -fPIC -DPIC -o .libs/fst.o
 g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst -I./../include -g -O2 -MT flags.lo -MD -MP -MF .deps/flags.Tpo -c flags.cc  -fPIC -DPIC -o .libs/flags.o
 g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst -I./../include -g -O2 -MT properties.lo -MD -MP -MF .deps/properties.Tpo -c properties.cc  -fPIC -DPIC -o .libs/properties.o
 g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst -I./../include -g -O2 -MT compat.lo -MD -MP -MF .deps/compat.Tpo -c compat.cc -o compat.o >/dev/null 2>&1
mv -f .deps/compat.Tpo .deps/compat.Plo
/bin/bash ../../libtool --tag=CXX   --mode=compile g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT symbol-table.lo -MD -MP -MF .deps/symbol-table.Tpo -c -o symbol-table.lo symbol-table.cc
 g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst -I./../include -g -O2 -MT properties.lo -MD -MP -MF .deps/properties.Tpo -c properties.cc -o properties.o >/dev/null 2>&1
 g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst -I./../include -g -O2 -MT symbol-table.lo -MD -MP -MF .deps/symbol-table.Tpo -c symbol-table.cc  -fPIC -DPIC -o .libs/symbol-table.o
 g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst -I./../include -g -O2 -MT flags.lo -MD -MP -MF .deps/flags.Tpo -c flags.cc -o flags.o >/dev/null 2>&1
mv -f .deps/properties.Tpo .deps/properties.Plo
/bin/bash ../../libtool --tag=CXX   --mode=compile g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT util.lo -MD -MP -MF .deps/util.Tpo -c -o util.lo util.cc
 g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst -I./../include -g -O2 -MT util.lo -MD -MP -MF .deps/util.Tpo -c util.cc  -fPIC -DPIC -o .libs/util.o
mv -f .deps/flags.Tpo .deps/flags.Plo
 g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst -I./../include -g -O2 -MT util.lo -MD -MP -MF .deps/util.Tpo -c util.cc -o util.o >/dev/null 2>&1
 g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst -I./../include -g -O2 -MT symbol-table.lo -MD -MP -MF .deps/symbol-table.Tpo -c symbol-table.cc -o symbol-table.o >/dev/null 2>&1
mv -f .deps/util.Tpo .deps/util.Plo
mv -f .deps/symbol-table.Tpo .deps/symbol-table.Plo
 g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst -I./../include -g -O2 -MT fst.lo -MD -MP -MF .deps/fst.Tpo -c fst.cc -o fst.o >/dev/null 2>&1
mv -f .deps/fst.Tpo .deps/fst.Plo
/bin/bash ../../libtool --tag=CXX   --mode=link g++  -g -O2 -version-info 0:0:0  -o libfst.la -rpath /usr/local/lib compat.lo flags.lo fst.lo properties.lo symbol-table.lo util.lo  
g++ -shared -nostdlib /usr/lib/gcc/x86_64-linux-gnu/4.4.1/../../../../lib/crti.o /usr/lib/gcc/x86_64-linux-gnu/4.4.1/crtbeginS.o  .libs/compat.o .libs/flags.o .libs/fst.o .libs/properties.o .libs/symbol-table.o .libs/util.o  -L/usr/lib/gcc/x86_64-linux-gnu/4.4.1 -L/usr/lib/gcc/x86_64-linux-gnu/4.4.1/../../../../lib -L/lib/../lib -L/usr/lib/../lib -L/usr/lib/gcc/x86_64-linux-gnu/4.4.1/../../.. -L/usr/lib/x86_64-linux-gnu -lstdc++ -lm -lc -lgcc_s /usr/lib/gcc/x86_64-linux-gnu/4.4.1/crtendS.o /usr/lib/gcc/x86_64-linux-gnu/4.4.1/../../../../lib/crtn.o  -Wl,-soname -Wl,libfst.so.0 -o .libs/libfst.so.0.0.0
(cd .libs && rm -f libfst.so.0 && ln -s libfst.so.0.0.0 libfst.so.0)
(cd .libs && rm -f libfst.so && ln -s libfst.so.0.0.0 libfst.so)
ar cru .libs/libfst.a  compat.o flags.o fst.o properties.o symbol-table.o util.o
ranlib .libs/libfst.a
creating libfst.la
(cd .libs && rm -f libfst.la && ln -s ../libfst.la libfst.la)
make[3]: Leaving directory `/home/tmb/temp/openfst-1.1/src/lib'
Making all in bin
/home/tmb/temp/openfst-1.1/src/bin
make[3]: Entering directory `/home/tmb/temp/openfst-1.1/src/bin'
/bin/bash ../../libtool --tag=CXX   --mode=compile g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT main.lo -MD -MP -MF .deps/main.Tpo -c -o main.lo main.cc
g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT fstarcsort.o -MD -MP -MF .deps/fstarcsort.Tpo -c -o fstarcsort.o fstarcsort.cc
g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT fstclosure.o -MD -MP -MF .deps/fstclosure.Tpo -c -o fstclosure.o fstclosure.cc
g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT fstcompile.o -MD -MP -MF .deps/fstcompile.Tpo -c -o fstcompile.o fstcompile.cc
mkdir .libs
 g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst -I./../include -g -O2 -MT main.lo -MD -MP -MF .deps/main.Tpo -c main.cc  -fPIC -DPIC -o .libs/main.o
 g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst -I./../include -g -O2 -MT main.lo -MD -MP -MF .deps/main.Tpo -c main.cc -o main.o >/dev/null 2>&1
mv -f .deps/main.Tpo .deps/main.Plo
g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT fstcompose.o -MD -MP -MF .deps/fstcompose.Tpo -c -o fstcompose.o fstcompose.cc
mv -f .deps/fstclosure.Tpo .deps/fstclosure.Po
g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT fstconcat.o -MD -MP -MF .deps/fstconcat.Tpo -c -o fstconcat.o fstconcat.cc
mv -f .deps/fstarcsort.Tpo .deps/fstarcsort.Po
g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT fstconnect.o -MD -MP -MF .deps/fstconnect.Tpo -c -o fstconnect.o fstconnect.cc
mv -f .deps/fstcompile.Tpo .deps/fstcompile.Po
g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT fstconvert.o -MD -MP -MF .deps/fstconvert.Tpo -c -o fstconvert.o fstconvert.cc
mv -f .deps/fstconvert.Tpo .deps/fstconvert.Po
g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT fstdeterminize.o -MD -MP -MF .deps/fstdeterminize.Tpo -c -o fstdeterminize.o fstdeterminize.cc
mv -f .deps/fstconcat.Tpo .deps/fstconcat.Po
g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT fstdifference.o -MD -MP -MF .deps/fstdifference.Tpo -c -o fstdifference.o fstdifference.cc
mv -f .deps/fstconnect.Tpo .deps/fstconnect.Po
g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT fstdraw.o -MD -MP -MF .deps/fstdraw.Tpo -c -o fstdraw.o fstdraw.cc
mv -f .deps/fstcompose.Tpo .deps/fstcompose.Po
g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT fstencode.o -MD -MP -MF .deps/fstencode.Tpo -c -o fstencode.o fstencode.cc
mv -f .deps/fstdraw.Tpo .deps/fstdraw.Po
g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT fstepsnormalize.o -MD -MP -MF .deps/fstepsnormalize.Tpo -c -o fstepsnormalize.o fstepsnormalize.cc
mv -f .deps/fstdifference.Tpo .deps/fstdifference.Po
g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT fstequal.o -MD -MP -MF .deps/fstequal.Tpo -c -o fstequal.o fstequal.cc
mv -f .deps/fstencode.Tpo .deps/fstencode.Po
g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT fstequivalent.o -MD -MP -MF .deps/fstequivalent.Tpo -c -o fstequivalent.o fstequivalent.cc
mv -f .deps/fstequal.Tpo .deps/fstequal.Po
g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT fstinfo.o -MD -MP -MF .deps/fstinfo.Tpo -c -o fstinfo.o fstinfo.cc
mv -f .deps/fstinfo.Tpo .deps/fstinfo.Po
g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT fstintersect.o -MD -MP -MF .deps/fstintersect.Tpo -c -o fstintersect.o fstintersect.cc
mv -f .deps/fstdeterminize.Tpo .deps/fstdeterminize.Po
g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT fstinvert.o -MD -MP -MF .deps/fstinvert.Tpo -c -o fstinvert.o fstinvert.cc
mv -f .deps/fstintersect.Tpo .deps/fstintersect.Po
g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT fstmap.o -MD -MP -MF .deps/fstmap.Tpo -c -o fstmap.o fstmap.cc
mv -f .deps/fstinvert.Tpo .deps/fstinvert.Po
g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT fstminimize.o -MD -MP -MF .deps/fstminimize.Tpo -c -o fstminimize.o fstminimize.cc
mv -f .deps/fstmap.Tpo .deps/fstmap.Po
g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT fstprint.o -MD -MP -MF .deps/fstprint.Tpo -c -o fstprint.o fstprint.cc
mv -f .deps/fstprint.Tpo .deps/fstprint.Po
g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT fstproject.o -MD -MP -MF .deps/fstproject.Tpo -c -o fstproject.o fstproject.cc
mv -f .deps/fstequivalent.Tpo .deps/fstequivalent.Po
g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT fstprune.o -MD -MP -MF .deps/fstprune.Tpo -c -o fstprune.o fstprune.cc
mv -f .deps/fstepsnormalize.Tpo .deps/fstepsnormalize.Po
g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT fstpush.o -MD -MP -MF .deps/fstpush.Tpo -c -o fstpush.o fstpush.cc
mv -f .deps/fstproject.Tpo .deps/fstproject.Po
g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT fstrandgen.o -MD -MP -MF .deps/fstrandgen.Tpo -c -o fstrandgen.o fstrandgen.cc
mv -f .deps/fstprune.Tpo .deps/fstprune.Po
g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT fstrelabel.o -MD -MP -MF .deps/fstrelabel.Tpo -c -o fstrelabel.o fstrelabel.cc
mv -f .deps/fstrandgen.Tpo .deps/fstrandgen.Po
g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT fstreplace.o -MD -MP -MF .deps/fstreplace.Tpo -c -o fstreplace.o fstreplace.cc
mv -f .deps/fstrelabel.Tpo .deps/fstrelabel.Po
g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT fstreverse.o -MD -MP -MF .deps/fstreverse.Tpo -c -o fstreverse.o fstreverse.cc
mv -f .deps/fstreverse.Tpo .deps/fstreverse.Po
g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT fstreweight.o -MD -MP -MF .deps/fstreweight.Tpo -c -o fstreweight.o fstreweight.cc
mv -f .deps/fstreplace.Tpo .deps/fstreplace.Po
g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT fstrmepsilon.o -MD -MP -MF .deps/fstrmepsilon.Tpo -c -o fstrmepsilon.o fstrmepsilon.cc
mv -f .deps/fstreweight.Tpo .deps/fstreweight.Po
g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT fstshortestdistance.o -MD -MP -MF .deps/fstshortestdistance.Tpo -c -o fstshortestdistance.o fstshortestdistance.cc
mv -f .deps/fstshortestdistance.Tpo .deps/fstshortestdistance.Po
g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT fstshortestpath.o -MD -MP -MF .deps/fstshortestpath.Tpo -c -o fstshortestpath.o fstshortestpath.cc
mv -f .deps/fstminimize.Tpo .deps/fstminimize.Po
g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT fstsynchronize.o -MD -MP -MF .deps/fstsynchronize.Tpo -c -o fstsynchronize.o fstsynchronize.cc
mv -f .deps/fstshortestpath.Tpo .deps/fstshortestpath.Po
g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT fsttopsort.o -MD -MP -MF .deps/fsttopsort.Tpo -c -o fsttopsort.o fsttopsort.cc
mv -f .deps/fstrmepsilon.Tpo .deps/fstrmepsilon.Po
g++ -DHAVE_CONFIG_H -I. -I../.. -I../../src/include/fst  -I./../include   -g -O2 -MT fstunion.o -MD -MP -MF .deps/fstunion.Tpo -c -o fstunion.o fstunion.cc
mv -f .deps/fsttopsort.Tpo .deps/fsttopsort.Po
/bin/bash ../../libtool --tag=CXX   --mode=link g++  -g -O2 -version-info 0:0:0  -o libfstmain.la -rpath /usr/local/lib main.lo  
mv -f .deps/fstunion.Tpo .deps/fstunion.Po
g++ -shared -nostdlib /usr/lib/gcc/x86_64-linux-gnu/4.4.1/../../../../lib/crti.o /usr/lib/gcc/x86_64-linux-gnu/4.4.1/crtbeginS.o  .libs/main.o  -L/usr/lib/gcc/x86_64-linux-gnu/4.4.1 -L/usr/lib/gcc/x86_64-linux-gnu/4.4.1/../../../../lib -L/lib/../lib -L/usr/lib/../lib -L/usr/lib/gcc/x86_64-linux-gnu/4.4.1/../../.. -L/usr/lib/x86_64-linux-gnu -lstdc++ -lm -lc -lgcc_s /usr/lib/gcc/x86_64-linux-gnu/4.4.1/crtendS.o /usr/lib/gcc/x86_64-linux-gnu/4.4.1/../../../../lib/crtn.o  -Wl,-soname -Wl,libfstmain.so.0 -o .libs/libfstmain.so.0.0.0
(cd .libs && rm -f libfstmain.so.0 && ln -s libfstmain.so.0.0.0 libfstmain.so.0)
(cd .libs && rm -f libfstmain.so && ln -s libfstmain.so.0.0.0 libfstmain.so)
ar cru .libs/libfstmain.a  main.o
ranlib .libs/libfstmain.a
creating libfstmain.la
mv -f .deps/fstsynchronize.Tpo .deps/fstsynchronize.Po
(cd .libs && rm -f libfstmain.la && ln -s ../libfstmain.la libfstmain.la)
/bin/bash ../../libtool --tag=CXX   --mode=link g++  -g -O2 -lm -ldl  -o fstarcsort fstarcsort.o ../lib/libfst.la libfstmain.la 
/bin/bash ../../libtool --tag=CXX   --mode=link g++  -g -O2 -lm -ldl  -o fstclosure fstclosure.o ../lib/libfst.la libfstmain.la 
/bin/bash ../../libtool --tag=CXX   --mode=link g++  -g -O2 -lm -ldl  -o fstcompile fstcompile.o ../lib/libfst.la libfstmain.la 
g++ -g -O2 -o .libs/fstcompile fstcompile.o  -lm -ldl ../lib/.libs/libfst.so ./.libs/libfstmain.so 
g++ -g -O2 -o .libs/fstclosure fstclosure.o  -lm -ldl ../lib/.libs/libfst.so ./.libs/libfstmain.so 
g++ -g -O2 -o .libs/fstarcsort fstarcsort.o  -lm -ldl ../lib/.libs/libfst.so ./.libs/libfstmain.so 
creating fstclosure
creating fstarcsort
/bin/bash ../../libtool --tag=CXX   --mode=link g++  -g -O2 -lm -ldl  -o fstcompose fstcompose.o ../lib/libfst.la libfstmain.la 
/bin/bash ../../libtool --tag=CXX   --mode=link g++  -g -O2 -lm -ldl  -o fstconcat fstconcat.o ../lib/libfst.la libfstmain.la 
creating fstcompile
/bin/bash ../../libtool --tag=CXX   --mode=link g++  -g -O2 -lm -ldl  -o fstconnect fstconnect.o ../lib/libfst.la libfstmain.la 
g++ -g -O2 -o .libs/fstconcat fstconcat.o  -lm -ldl ../lib/.libs/libfst.so ./.libs/libfstmain.so 
g++ -g -O2 -o .libs/fstcompose fstcompose.o  -lm -ldl ../lib/.libs/libfst.so ./.libs/libfstmain.so 
creating fstconcat
g++ -g -O2 -o .libs/fstconnect fstconnect.o  -lm -ldl ../lib/.libs/libfst.so ./.libs/libfstmain.so 
creating fstcompose
/bin/bash ../../libtool --tag=CXX   --mode=link g++  -g -O2 -lm -ldl  -o fstconvert fstconvert.o ../lib/libfst.la libfstmain.la 
/bin/bash ../../libtool --tag=CXX   --mode=link g++  -g -O2 -lm -ldl  -o fstdeterminize fstdeterminize.o ../lib/libfst.la libfstmain.la 
creating fstconnect
/bin/bash ../../libtool --tag=CXX   --mode=link g++  -g -O2 -lm -ldl  -o fstdifference fstdifference.o ../lib/libfst.la libfstmain.la 
g++ -g -O2 -o .libs/fstconvert fstconvert.o  -lm -ldl ../lib/.libs/libfst.so ./.libs/libfstmain.so 
g++ -g -O2 -o .libs/fstdeterminize fstdeterminize.o  -lm -ldl ../lib/.libs/libfst.so ./.libs/libfstmain.so 
creating fstconvert
/bin/bash ../../libtool --tag=CXX   --mode=link g++  -g -O2 -lm -ldl  -o fstdraw fstdraw.o ../lib/libfst.la libfstmain.la 
g++ -g -O2 -o .libs/fstdifference fstdifference.o  -lm -ldl ../lib/.libs/libfst.so ./.libs/libfstmain.so 
creating fstdeterminize
/bin/bash ../../libtool --tag=CXX   --mode=link g++  -g -O2 -lm -ldl  -o fstencode fstencode.o ../lib/libfst.la libfstmain.la 
creating fstdifference
/bin/bash ../../libtool --tag=CXX   --mode=link g++  -g -O2 -lm -ldl  -o fstepsnormalize fstepsnormalize.o ../lib/libfst.la libfstmain.la 
g++ -g -O2 -o .libs/fstdraw fstdraw.o  -lm -ldl ../lib/.libs/libfst.so ./.libs/libfstmain.so 
creating fstdraw
/bin/bash ../../libtool --tag=CXX   --mode=link g++  -g -O2 -lm -ldl  -o fstequal fstequal.o ../lib/libfst.la libfstmain.la 
g++ -g -O2 -o .libs/fstepsnormalize fstepsnormalize.o  -lm -ldl ../lib/.libs/libfst.so ./.libs/libfstmain.so 
g++ -g -O2 -o .libs/fstequal fstequal.o  -lm -ldl ../lib/.libs/libfst.so ./.libs/libfstmain.so 
creating fstequal
/bin/bash ../../libtool --tag=CXX   --mode=link g++  -g -O2 -lm -ldl  -o fstequivalent fstequivalent.o ../lib/libfst.la libfstmain.la 
creating fstepsnormalize
g++ -g -O2 -o .libs/fstencode fstencode.o  -lm -ldl ../lib/.libs/libfst.so ./.libs/libfstmain.so 
/bin/bash ../../libtool --tag=CXX   --mode=link g++  -g -O2 -lm -ldl  -o fstinfo fstinfo.o ../lib/libfst.la libfstmain.la 
creating fstencode
g++ -g -O2 -o .libs/fstequivalent fstequivalent.o  -lm -ldl ../lib/.libs/libfst.so ./.libs/libfstmain.so 
g++ -g -O2 -o .libs/fstinfo fstinfo.o  -lm -ldl ../lib/.libs/libfst.so ./.libs/libfstmain.so 
creating fstinfo
creating fstequivalent
/bin/bash ../../libtool --tag=CXX   --mode=link g++  -g -O2 -lm -ldl  -o fstintersect fstintersect.o ../lib/libfst.la libfstmain.la 
/bin/bash ../../libtool --tag=CXX   --mode=link g++  -g -O2 -lm -ldl  -o fstinvert fstinvert.o ../lib/libfst.la libfstmain.la 
/bin/bash ../../libtool --tag=CXX   --mode=link g++  -g -O2 -lm -ldl  -o fstmap fstmap.o ../lib/libfst.la libfstmain.la 
g++ -g -O2 -o .libs/fstmap fstmap.o  -lm -ldl ../lib/.libs/libfst.so ./.libs/libfstmain.so 
g++ -g -O2 -o .libs/fstinvert fstinvert.o  -lm -ldl ../lib/.libs/libfst.so ./.libs/libfstmain.so 
creating fstmap
creating fstinvert
g++ -g -O2 -o .libs/fstintersect fstintersect.o  -lm -ldl ../lib/.libs/libfst.so ./.libs/libfstmain.so 
creating fstintersect
/bin/bash ../../libtool --tag=CXX   --mode=link g++  -g -O2 -lm -ldl  -o fstminimize fstminimize.o ../lib/libfst.la libfstmain.la 
/bin/bash ../../libtool --tag=CXX   --mode=link g++  -g -O2 -lm -ldl  -o fstprint fstprint.o ../lib/libfst.la libfstmain.la 
/bin/bash ../../libtool --tag=CXX   --mode=link g++  -g -O2 -lm -ldl  -o fstproject fstproject.o ../lib/libfst.la libfstmain.la 
g++ -g -O2 -o .libs/fstprint fstprint.o  -lm -ldl ../lib/.libs/libfst.so ./.libs/libfstmain.so 
g++ -g -O2 -o .libs/fstproject fstproject.o  -lm -ldl ../lib/.libs/libfst.so ./.libs/libfstmain.so 
creating fstproject
g++ -g -O2 -o .libs/fstminimize fstminimize.o  -lm -ldl ../lib/.libs/libfst.so ./.libs/libfstmain.so 
creating fstprint
/bin/bash ../../libtool --tag=CXX   --mode=link g++  -g -O2 -lm -ldl  -o fstprune fstprune.o ../lib/libfst.la libfstmain.la 
/bin/bash ../../libtool --tag=CXX   --mode=link g++  -g -O2 -lm -ldl  -o fstrandgen fstrandgen.o ../lib/libfst.la libfstmain.la 
g++ -g -O2 -o .libs/fstprune fstprune.o  -lm -ldl ../lib/.libs/libfst.so ./.libs/libfstmain.so 
creating fstminimize
/bin/bash ../../libtool --tag=CXX   --mode=link g++  -g -O2 -lm -ldl  -o fstrelabel fstrelabel.o ../lib/libfst.la libfstmain.la 
creating fstprune
g++ -g -O2 -o .libs/fstrelabel fstrelabel.o  -lm -ldl ../lib/.libs/libfst.so ./.libs/libfstmain.so 
/bin/bash ../../libtool --tag=CXX   --mode=link g++  -g -O2 -lm -ldl  -o fstreplace fstreplace.o ../lib/libfst.la libfstmain.la 
creating fstrelabel
/bin/bash ../../libtool --tag=CXX   --mode=link g++  -g -O2 -lm -ldl  -o fstreverse fstreverse.o ../lib/libfst.la libfstmain.la 
g++ -g -O2 -o .libs/fstrandgen fstrandgen.o  -lm -ldl ../lib/.libs/libfst.so ./.libs/libfstmain.so 
g++ -g -O2 -o .libs/fstreplace fstreplace.o  -lm -ldl ../lib/.libs/libfst.so ./.libs/libfstmain.so 
creating fstrandgen
/bin/bash ../../libtool --tag=CXX   --mode=link g++  -g -O2 -lm -ldl  -o fstreweight fstreweight.o ../lib/libfst.la libfstmain.la 
creating fstreplace
/bin/bash ../../libtool --tag=CXX   --mode=link g++  -g -O2 -lm -ldl  -o fstrmepsilon fstrmepsilon.o ../lib/libfst.la libfstmain.la 
g++ -g -O2 -o .libs/fstreweight fstreweight.o  -lm -ldl ../lib/.libs/libfst.so ./.libs/libfstmain.so 
g++ -g -O2 -o .libs/fstreverse fstreverse.o  -lm -ldl ../lib/.libs/libfst.so ./.libs/libfstmain.so 
creating fstreweight
/bin/bash ../../libtool --tag=CXX   --mode=link g++  -g -O2 -lm -ldl  -o fstshortestdistance fstshortestdistance.o ../lib/libfst.la libfstmain.la 
creating fstreverse
g++ -g -O2 -o .libs/fstrmepsilon fstrmepsilon.o  -lm -ldl ../lib/.libs/libfst.so ./.libs/libfstmain.so 
/bin/bash ../../libtool --tag=CXX   --mode=link g++  -g -O2 -lm -ldl  -o fstshortestpath fstshortestpath.o ../lib/libfst.la libfstmain.la 
g++ -g -O2 -o .libs/fstshortestdistance fstshortestdistance.o  -lm -ldl ../lib/.libs/libfst.so ./.libs/libfstmain.so 
creating fstrmepsilon
/bin/bash ../../libtool --tag=CXX   --mode=link g++  -g -O2 -lm -ldl  -o fstsynchronize fstsynchronize.o ../lib/libfst.la libfstmain.la 
creating fstshortestdistance
/bin/bash ../../libtool --tag=CXX   --mode=link g++  -g -O2 -lm -ldl  -o fsttopsort fsttopsort.o ../lib/libfst.la libfstmain.la 
g++ -g -O2 -o .libs/fstsynchronize fstsynchronize.o  -lm -ldl ../lib/.libs/libfst.so ./.libs/libfstmain.so 
creating fstsynchronize
g++ -g -O2 -o .libs/fsttopsort fsttopsort.o  -lm -ldl ../lib/.libs/libfst.so ./.libs/libfstmain.so 
/bin/bash ../../libtool --tag=CXX   --mode=link g++  -g -O2 -lm -ldl  -o fstunion fstunion.o ../lib/libfst.la libfstmain.la 
creating fsttopsort
g++ -g -O2 -o .libs/fstunion fstunion.o  -lm -ldl ../lib/.libs/libfst.so ./.libs/libfstmain.so 
creating fstunion
g++ -g -O2 -o .libs/fstshortestpath fstshortestpath.o  -lm -ldl ../lib/.libs/libfst.so ./.libs/libfstmain.so 
creating fstshortestpath
mv -f .deps/fstpush.Tpo .deps/fstpush.Po
/bin/bash ../../libtool --tag=CXX   --mode=link g++  -g -O2 -lm -ldl  -o fstpush fstpush.o ../lib/libfst.la libfstmain.la 
g++ -g -O2 -o .libs/fstpush fstpush.o  -lm -ldl ../lib/.libs/libfst.so ./.libs/libfstmain.so 
creating fstpush
make[3]: Leaving directory `/home/tmb/temp/openfst-1.1/src/bin'
Making all in test
/home/tmb/temp/openfst-1.1/src/test
make[3]: Entering directory `/home/tmb/temp/openfst-1.1/src/test'
make[3]: Nothing to be done for `all'.
make[3]: Leaving directory `/home/tmb/temp/openfst-1.1/src/test'
make[3]: Entering directory `/home/tmb/temp/openfst-1.1/src'
make[3]: Nothing to be done for `all-am'.
make[3]: Leaving directory `/home/tmb/temp/openfst-1.1/src'
make[2]: Leaving directory `/home/tmb/temp/openfst-1.1/src'
make[2]: Entering directory `/home/tmb/temp/openfst-1.1'
make[2]: Nothing to be done for `all-am'.
make[2]: Leaving directory `/home/tmb/temp/openfst-1.1'
make[1]: Leaving directory `/home/tmb/temp/openfst-1.1'
$ sudo make install
Making install in src
make[1]: Entering directory `/home/tmb/temp/openfst-1.1/src'
Making install in include
make[2]: Entering directory `/home/tmb/temp/openfst-1.1/src/include'
make[3]: Entering directory `/home/tmb/temp/openfst-1.1/src/include'
make[3]: Nothing to be done for `install-exec-am'.
test -z "/usr/local/include" || /bin/mkdir -p "/usr/local/include"
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/arc.h' '/usr/local/include/fst/arc.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/determinize.h' '/usr/local/include/fst/determinize.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/intersect.h' '/usr/local/include/fst/intersect.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/queue.h' '/usr/local/include/fst/queue.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/statesort.h' '/usr/local/include/fst/statesort.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/arcfilter.h' '/usr/local/include/fst/arcfilter.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/dfs-visit.h' '/usr/local/include/fst/dfs-visit.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/invert.h' '/usr/local/include/fst/invert.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/randequivalent.h' '/usr/local/include/fst/randequivalent.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/string-weight.h' '/usr/local/include/fst/string-weight.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/arcmerge.h' '/usr/local/include/fst/arcmerge.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/difference.h' '/usr/local/include/fst/difference.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/lexicographic-weight.h' '/usr/local/include/fst/lexicographic-weight.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/randgen.h' '/usr/local/include/fst/randgen.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/symbol-table.h' '/usr/local/include/fst/symbol-table.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/arcsort.h' '/usr/local/include/fst/arcsort.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/encode.h' '/usr/local/include/fst/encode.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/lock.h' '/usr/local/include/fst/lock.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/random-weight.h' '/usr/local/include/fst/random-weight.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/synchronize.h' '/usr/local/include/fst/synchronize.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/arcsum.h' '/usr/local/include/fst/arcsum.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/epsnormalize.h' '/usr/local/include/fst/epsnormalize.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/log.h' '/usr/local/include/fst/log.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/rational.h' '/usr/local/include/fst/rational.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/test-properties.h' '/usr/local/include/fst/test-properties.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/cache.h' '/usr/local/include/fst/cache.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/equal.h' '/usr/local/include/fst/equal.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/map.h' '/usr/local/include/fst/map.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/register.h' '/usr/local/include/fst/register.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/topsort.h' '/usr/local/include/fst/topsort.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/closure.h' '/usr/local/include/fst/closure.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/equivalent.h' '/usr/local/include/fst/equivalent.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/matcher.h' '/usr/local/include/fst/matcher.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/relabel.h' '/usr/local/include/fst/relabel.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/union-find.h' '/usr/local/include/fst/union-find.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/compact-fst.h' '/usr/local/include/fst/compact-fst.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/expanded-fst.h' '/usr/local/include/fst/expanded-fst.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/minimize.h' '/usr/local/include/fst/minimize.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/replace.h' '/usr/local/include/fst/replace.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/union.h' '/usr/local/include/fst/union.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/compat.h' '/usr/local/include/fst/compat.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/factor-weight.h' '/usr/local/include/fst/factor-weight.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/mutable-fst.h' '/usr/local/include/fst/mutable-fst.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/reverse.h' '/usr/local/include/fst/reverse.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/util.h' '/usr/local/include/fst/util.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/complement.h' '/usr/local/include/fst/complement.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/flags.h' '/usr/local/include/fst/flags.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/partition.h' '/usr/local/include/fst/partition.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/reweight.h' '/usr/local/include/fst/reweight.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/vector-fst.h' '/usr/local/include/fst/vector-fst.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/compose-filter.h' '/usr/local/include/fst/compose-filter.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/float-weight.h' '/usr/local/include/fst/float-weight.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/product-weight.h' '/usr/local/include/fst/product-weight.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/rmepsilon.h' '/usr/local/include/fst/rmepsilon.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/verify.h' '/usr/local/include/fst/verify.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/compose.h' '/usr/local/include/fst/compose.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/fst-decl.h' '/usr/local/include/fst/fst-decl.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/project.h' '/usr/local/include/fst/project.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/rmfinalepsilon.h' '/usr/local/include/fst/rmfinalepsilon.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/visit.h' '/usr/local/include/fst/visit.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/concat.h' '/usr/local/include/fst/concat.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/fst.h' '/usr/local/include/fst/fst.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/properties.h' '/usr/local/include/fst/properties.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/shortest-distance.h' '/usr/local/include/fst/shortest-distance.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/weight.h' '/usr/local/include/fst/weight.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/connect.h' '/usr/local/include/fst/connect.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/fstlib.h' '/usr/local/include/fst/fstlib.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/prune.h' '/usr/local/include/fst/prune.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/shortest-path.h' '/usr/local/include/fst/shortest-path.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/const-fst.h' '/usr/local/include/fst/const-fst.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/heap.h' '/usr/local/include/fst/heap.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/push.h' '/usr/local/include/fst/push.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/state-table.h' '/usr/local/include/fst/state-table.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/main.h' '/usr/local/include/fst/main.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/mains.h' '/usr/local/include/fst/mains.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/text-io.h' '/usr/local/include/fst/text-io.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/slist.h' '/usr/local/include/fst/slist.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/pair-weight.h' '/usr/local/include/fst/pair-weight.h'
 /bin/bash /home/tmb/temp/openfst-1.1/install-sh -c -m 644 'fst/config.h' '/usr/local/include/fst/config.h'
make[3]: Leaving directory `/home/tmb/temp/openfst-1.1/src/include'
make[2]: Leaving directory `/home/tmb/temp/openfst-1.1/src/include'
Making install in lib
make[2]: Entering directory `/home/tmb/temp/openfst-1.1/src/lib'
make[3]: Entering directory `/home/tmb/temp/openfst-1.1/src/lib'
test -z "/usr/local/lib" || /bin/mkdir -p "/usr/local/lib"
 /bin/bash ../../libtool   --mode=install /usr/bin/install -c  'libfst.la' '/usr/local/lib/libfst.la'
/usr/bin/install -c .libs/libfst.so.0.0.0 /usr/local/lib/libfst.so.0.0.0
(cd /usr/local/lib && { ln -s -f libfst.so.0.0.0 libfst.so.0 || { rm -f libfst.so.0 && ln -s libfst.so.0.0.0 libfst.so.0; }; })
(cd /usr/local/lib && { ln -s -f libfst.so.0.0.0 libfst.so || { rm -f libfst.so && ln -s libfst.so.0.0.0 libfst.so; }; })
/usr/bin/install -c .libs/libfst.lai /usr/local/lib/libfst.la
/usr/bin/install -c .libs/libfst.a /usr/local/lib/libfst.a
chmod 644 /usr/local/lib/libfst.a
ranlib /usr/local/lib/libfst.a
PATH="$PATH:/sbin" ldconfig -n /usr/local/lib
----------------------------------------------------------------------
Libraries have been installed in:
   /usr/local/lib

If you ever happen to want to link against installed libraries
in a given directory, LIBDIR, you must either use libtool, and
specify the full pathname of the library, or use the `-LLIBDIR'
flag during linking and do at least one of the following:
   - add LIBDIR to the `LD_LIBRARY_PATH' environment variable
     during execution
   - add LIBDIR to the `LD_RUN_PATH' environment variable
     during linking
   - use the `-Wl,--rpath -Wl,LIBDIR' linker flag
   - have your system administrator add LIBDIR to `/etc/ld.so.conf'

See any operating system documentation about shared libraries for
more information, such as the ld(1) and ld.so(8) manual pages.
----------------------------------------------------------------------
make[3]: Nothing to be done for `install-data-am'.
make[3]: Leaving directory `/home/tmb/temp/openfst-1.1/src/lib'
make[2]: Leaving directory `/home/tmb/temp/openfst-1.1/src/lib'
Making install in bin
make[2]: Entering directory `/home/tmb/temp/openfst-1.1/src/bin'
make[3]: Entering directory `/home/tmb/temp/openfst-1.1/src/bin'
test -z "/usr/local/lib" || /bin/mkdir -p "/usr/local/lib"
 /bin/bash ../../libtool   --mode=install /usr/bin/install -c  'libfstmain.la' '/usr/local/lib/libfstmain.la'
/usr/bin/install -c .libs/libfstmain.so.0.0.0 /usr/local/lib/libfstmain.so.0.0.0
(cd /usr/local/lib && { ln -s -f libfstmain.so.0.0.0 libfstmain.so.0 || { rm -f libfstmain.so.0 && ln -s libfstmain.so.0.0.0 libfstmain.so.0; }; })
(cd /usr/local/lib && { ln -s -f libfstmain.so.0.0.0 libfstmain.so || { rm -f libfstmain.so && ln -s libfstmain.so.0.0.0 libfstmain.so; }; })
/usr/bin/install -c .libs/libfstmain.lai /usr/local/lib/libfstmain.la
/usr/bin/install -c .libs/libfstmain.a /usr/local/lib/libfstmain.a
chmod 644 /usr/local/lib/libfstmain.a
ranlib /usr/local/lib/libfstmain.a
PATH="$PATH:/sbin" ldconfig -n /usr/local/lib
----------------------------------------------------------------------
Libraries have been installed in:
   /usr/local/lib

If you ever happen to want to link against installed libraries
in a given directory, LIBDIR, you must either use libtool, and
specify the full pathname of the library, or use the `-LLIBDIR'
flag during linking and do at least one of the following:
   - add LIBDIR to the `LD_LIBRARY_PATH' environment variable
     during execution
   - add LIBDIR to the `LD_RUN_PATH' environment variable
     during linking
   - use the `-Wl,--rpath -Wl,LIBDIR' linker flag
   - have your system administrator add LIBDIR to `/etc/ld.so.conf'

See any operating system documentation about shared libraries for
more information, such as the ld(1) and ld.so(8) manual pages.
----------------------------------------------------------------------
test -z "/usr/local/bin" || /bin/mkdir -p "/usr/local/bin"
  /bin/bash ../../libtool   --mode=install /usr/bin/install -c 'fstarcsort' '/usr/local/bin/fstarcsort'
/usr/bin/install -c .libs/fstarcsort /usr/local/bin/fstarcsort
  /bin/bash ../../libtool   --mode=install /usr/bin/install -c 'fstclosure' '/usr/local/bin/fstclosure'
/usr/bin/install -c .libs/fstclosure /usr/local/bin/fstclosure
  /bin/bash ../../libtool   --mode=install /usr/bin/install -c 'fstcompile' '/usr/local/bin/fstcompile'
/usr/bin/install -c .libs/fstcompile /usr/local/bin/fstcompile
  /bin/bash ../../libtool   --mode=install /usr/bin/install -c 'fstcompose' '/usr/local/bin/fstcompose'
/usr/bin/install -c .libs/fstcompose /usr/local/bin/fstcompose
  /bin/bash ../../libtool   --mode=install /usr/bin/install -c 'fstconcat' '/usr/local/bin/fstconcat'
/usr/bin/install -c .libs/fstconcat /usr/local/bin/fstconcat
  /bin/bash ../../libtool   --mode=install /usr/bin/install -c 'fstconnect' '/usr/local/bin/fstconnect'
/usr/bin/install -c .libs/fstconnect /usr/local/bin/fstconnect
  /bin/bash ../../libtool   --mode=install /usr/bin/install -c 'fstconvert' '/usr/local/bin/fstconvert'
/usr/bin/install -c .libs/fstconvert /usr/local/bin/fstconvert
  /bin/bash ../../libtool   --mode=install /usr/bin/install -c 'fstdeterminize' '/usr/local/bin/fstdeterminize'
/usr/bin/install -c .libs/fstdeterminize /usr/local/bin/fstdeterminize
  /bin/bash ../../libtool   --mode=install /usr/bin/install -c 'fstdifference' '/usr/local/bin/fstdifference'
/usr/bin/install -c .libs/fstdifference /usr/local/bin/fstdifference
  /bin/bash ../../libtool   --mode=install /usr/bin/install -c 'fstdraw' '/usr/local/bin/fstdraw'
/usr/bin/install -c .libs/fstdraw /usr/local/bin/fstdraw
  /bin/bash ../../libtool   --mode=install /usr/bin/install -c 'fstencode' '/usr/local/bin/fstencode'
/usr/bin/install -c .libs/fstencode /usr/local/bin/fstencode
  /bin/bash ../../libtool   --mode=install /usr/bin/install -c 'fstepsnormalize' '/usr/local/bin/fstepsnormalize'
/usr/bin/install -c .libs/fstepsnormalize /usr/local/bin/fstepsnormalize
  /bin/bash ../../libtool   --mode=install /usr/bin/install -c 'fstequal' '/usr/local/bin/fstequal'
/usr/bin/install -c .libs/fstequal /usr/local/bin/fstequal
  /bin/bash ../../libtool   --mode=install /usr/bin/install -c 'fstequivalent' '/usr/local/bin/fstequivalent'
/usr/bin/install -c .libs/fstequivalent /usr/local/bin/fstequivalent
  /bin/bash ../../libtool   --mode=install /usr/bin/install -c 'fstinfo' '/usr/local/bin/fstinfo'
/usr/bin/install -c .libs/fstinfo /usr/local/bin/fstinfo
  /bin/bash ../../libtool   --mode=install /usr/bin/install -c 'fstintersect' '/usr/local/bin/fstintersect'
/usr/bin/install -c .libs/fstintersect /usr/local/bin/fstintersect
  /bin/bash ../../libtool   --mode=install /usr/bin/install -c 'fstinvert' '/usr/local/bin/fstinvert'
/usr/bin/install -c .libs/fstinvert /usr/local/bin/fstinvert
  /bin/bash ../../libtool   --mode=install /usr/bin/install -c 'fstmap' '/usr/local/bin/fstmap'
/usr/bin/install -c .libs/fstmap /usr/local/bin/fstmap
  /bin/bash ../../libtool   --mode=install /usr/bin/install -c 'fstminimize' '/usr/local/bin/fstminimize'
/usr/bin/install -c .libs/fstminimize /usr/local/bin/fstminimize
  /bin/bash ../../libtool   --mode=install /usr/bin/install -c 'fstprint' '/usr/local/bin/fstprint'
/usr/bin/install -c .libs/fstprint /usr/local/bin/fstprint
  /bin/bash ../../libtool   --mode=install /usr/bin/install -c 'fstproject' '/usr/local/bin/fstproject'
/usr/bin/install -c .libs/fstproject /usr/local/bin/fstproject
  /bin/bash ../../libtool   --mode=install /usr/bin/install -c 'fstprune' '/usr/local/bin/fstprune'
/usr/bin/install -c .libs/fstprune /usr/local/bin/fstprune
  /bin/bash ../../libtool   --mode=install /usr/bin/install -c 'fstpush' '/usr/local/bin/fstpush'
/usr/bin/install -c .libs/fstpush /usr/local/bin/fstpush
  /bin/bash ../../libtool   --mode=install /usr/bin/install -c 'fstrandgen' '/usr/local/bin/fstrandgen'
/usr/bin/install -c .libs/fstrandgen /usr/local/bin/fstrandgen
  /bin/bash ../../libtool   --mode=install /usr/bin/install -c 'fstrelabel' '/usr/local/bin/fstrelabel'
/usr/bin/install -c .libs/fstrelabel /usr/local/bin/fstrelabel
  /bin/bash ../../libtool   --mode=install /usr/bin/install -c 'fstreplace' '/usr/local/bin/fstreplace'
/usr/bin/install -c .libs/fstreplace /usr/local/bin/fstreplace
  /bin/bash ../../libtool   --mode=install /usr/bin/install -c 'fstreverse' '/usr/local/bin/fstreverse'
/usr/bin/install -c .libs/fstreverse /usr/local/bin/fstreverse
  /bin/bash ../../libtool   --mode=install /usr/bin/install -c 'fstreweight' '/usr/local/bin/fstreweight'
/usr/bin/install -c .libs/fstreweight /usr/local/bin/fstreweight
  /bin/bash ../../libtool   --mode=install /usr/bin/install -c 'fstrmepsilon' '/usr/local/bin/fstrmepsilon'
/usr/bin/install -c .libs/fstrmepsilon /usr/local/bin/fstrmepsilon
  /bin/bash ../../libtool   --mode=install /usr/bin/install -c 'fstshortestdistance' '/usr/local/bin/fstshortestdistance'
/usr/bin/install -c .libs/fstshortestdistance /usr/local/bin/fstshortestdistance
  /bin/bash ../../libtool   --mode=install /usr/bin/install -c 'fstshortestpath' '/usr/local/bin/fstshortestpath'
/usr/bin/install -c .libs/fstshortestpath /usr/local/bin/fstshortestpath
  /bin/bash ../../libtool   --mode=install /usr/bin/install -c 'fstsynchronize' '/usr/local/bin/fstsynchronize'
/usr/bin/install -c .libs/fstsynchronize /usr/local/bin/fstsynchronize
  /bin/bash ../../libtool   --mode=install /usr/bin/install -c 'fsttopsort' '/usr/local/bin/fsttopsort'
/usr/bin/install -c .libs/fsttopsort /usr/local/bin/fsttopsort
  /bin/bash ../../libtool   --mode=install /usr/bin/install -c 'fstunion' '/usr/local/bin/fstunion'
/usr/bin/install -c .libs/fstunion /usr/local/bin/fstunion
make[3]: Nothing to be done for `install-data-am'.
make[3]: Leaving directory `/home/tmb/temp/openfst-1.1/src/bin'
make[2]: Leaving directory `/home/tmb/temp/openfst-1.1/src/bin'
Making install in test
make[2]: Entering directory `/home/tmb/temp/openfst-1.1/src/test'
make[3]: Entering directory `/home/tmb/temp/openfst-1.1/src/test'
make[3]: Nothing to be done for `install-exec-am'.
make[3]: Nothing to be done for `install-data-am'.
make[3]: Leaving directory `/home/tmb/temp/openfst-1.1/src/test'
make[2]: Leaving directory `/home/tmb/temp/openfst-1.1/src/test'
make[2]: Entering directory `/home/tmb/temp/openfst-1.1/src'
make[3]: Entering directory `/home/tmb/temp/openfst-1.1/src'
make[3]: Nothing to be done for `install-exec-am'.
make[3]: Nothing to be done for `install-data-am'.
make[3]: Leaving directory `/home/tmb/temp/openfst-1.1/src'
make[2]: Leaving directory `/home/tmb/temp/openfst-1.1/src'
make[1]: Leaving directory `/home/tmb/temp/openfst-1.1/src'
make[1]: Entering directory `/home/tmb/temp/openfst-1.1'
make[2]: Entering directory `/home/tmb/temp/openfst-1.1'
make[2]: Nothing to be done for `install-exec-am'.
make[2]: Nothing to be done for `install-data-am'.
make[2]: Leaving directory `/home/tmb/temp/openfst-1.1'
make[1]: Leaving directory `/home/tmb/temp/openfst-1.1'
$ cd ../ocroswig
$ make
rm -rf *.so *.cxx *.o iulib.py ocropus.py *_wrap.cpp *_wrap.h *_wrap.cxx build *.pyc *.err *~
python setup.py build
running build
running build_py
file iulib.py (for module iulib) not found
file ocropus.py (for module ocropus) not found
file iulib.py (for module iulib) not found
file ocropus.py (for module ocropus) not found
running build_ext
building '_iulib' extension
swigging iulib.i to iulib_wrap.cpp
swig -python -c++ -I/usr/local/include -o iulib_wrap.cpp iulib.i
creating build
creating build/temp.linux-x86_64-2.6
gcc -pthread -fno-strict-aliasing -DNDEBUG -g -fwrapv -O2 -Wall -Wstrict-prototypes -fPIC -I/usr/local/include -I/usr/include/python2.6 -c iulib_wrap.cpp -o build/temp.linux-x86_64-2.6/iulib_wrap.o
cc1plus: warning: command line option "-Wstrict-prototypes" is valid for Ada/C/ObjC but not for C++
creating build/lib.linux-x86_64-2.6
g++ -pthread -shared -Wl,-O1 -Wl,-Bsymbolic-functions build/temp.linux-x86_64-2.6/iulib_wrap.o -liulib -ltiff -lpng -ljpeg -lSDL -lSDL_gfx -lSDL_image -lm -o build/lib.linux-x86_64-2.6/_iulib.so
building '_ocropus' extension
swigging ocropus.i to ocropus_wrap.cpp
swig -python -c++ -I/usr/local/include -o ocropus_wrap.cpp ocropus.i
ocropus.i:399: Warning(302): Identifier 'load_component_' redefined (ignored),
ocropus.i:384: Warning(302): previous definition of 'load_component_'.
gcc -pthread -fno-strict-aliasing -DNDEBUG -g -fwrapv -O2 -Wall -Wstrict-prototypes -fPIC -I/usr/local/include -I/usr/include/python2.6 -c ocropus_wrap.cpp -o build/temp.linux-x86_64-2.6/ocropus_wrap.o
cc1plus: warning: command line option "-Wstrict-prototypes" is valid for Ada/C/ObjC but not for C++
g++ -pthread -shared -Wl,-O1 -Wl,-Bsymbolic-functions build/temp.linux-x86_64-2.6/ocropus_wrap.o -locropus -liulib -ltiff -lpng -ljpeg -lSDL -lSDL_gfx -lSDL_image -lm -o build/lib.linux-x86_64-2.6/_ocropus.so
sudo python setup.py install
running install
running build
running build_py
copying iulib.py -> build/lib.linux-x86_64-2.6
copying ocropus.py -> build/lib.linux-x86_64-2.6
running build_ext
running install_lib
copying build/lib.linux-x86_64-2.6/iulib.py -> /usr/local/lib/python2.6/dist-packages
copying build/lib.linux-x86_64-2.6/_iulib.so -> /usr/local/lib/python2.6/dist-packages
copying build/lib.linux-x86_64-2.6/ocropus.py -> /usr/local/lib/python2.6/dist-packages
copying build/lib.linux-x86_64-2.6/_ocropus.so -> /usr/local/lib/python2.6/dist-packages
byte-compiling /usr/local/lib/python2.6/dist-packages/iulib.py to iulib.pyc
byte-compiling /usr/local/lib/python2.6/dist-packages/ocropus.py to ocropus.pyc
running install_egg_info
Removing /usr/local/lib/python2.6/dist-packages/iulib-0.4.egg-info
Writing /usr/local/lib/python2.6/dist-packages/iulib-0.4.egg-info
$ cd ..
$ ls
iulib  ocropus	ocropy	ocroswig  openfst-1.1  openfst-1.1.tar.gz  pyopenfst
$ cd ocropy
/home/tmb/temp/ocropy
$ sudo python setup.py install
[sudo] password for tmb: 
running install
running build
running build_py
creating build
creating build/lib.linux-x86_64-2.6
creating build/lib.linux-x86_64-2.6/ocropy
copying ocropy/models.py -> build/lib.linux-x86_64-2.6/ocropy
copying ocropy/simplerec.py -> build/lib.linux-x86_64-2.6/ocropy
copying ocropy/ocrobook.py -> build/lib.linux-x86_64-2.6/ocropy
copying ocropy/dbtables.py -> build/lib.linux-x86_64-2.6/ocropy
copying ocropy/binnednn.py -> build/lib.linux-x86_64-2.6/ocropy
copying ocropy/fstutils.py -> build/lib.linux-x86_64-2.6/ocropy
copying ocropy/lang.py -> build/lib.linux-x86_64-2.6/ocropy
copying ocropy/utils.py -> build/lib.linux-x86_64-2.6/ocropy
copying ocropy/components.py -> build/lib.linux-x86_64-2.6/ocropy
copying ocropy/improc.py -> build/lib.linux-x86_64-2.6/ocropy
copying ocropy/isolatedcc.py -> build/lib.linux-x86_64-2.6/ocropy
copying ocropy/__init__.py -> build/lib.linux-x86_64-2.6/ocropy
running build_scripts
creating build/scripts-2.6
copying and adjusting ocropus-ctrain -> build/scripts-2.6
copying and adjusting ocropus-cedit -> build/scripts-2.6
copying and adjusting ocropus-calign -> build/scripts-2.6
copying and adjusting ocropus-cluster-coverage -> build/scripts-2.6
copying ocropus-cedit.glade -> build/scripts-2.6
copying and adjusting ocropus-dbinfo -> build/scripts-2.6
copying and adjusting ocropus-extract-csegs -> build/scripts-2.6
copying and adjusting ocropus-cluster-csegs -> build/scripts-2.6
copying and adjusting ocropus-pages -> build/scripts-2.6
copying and adjusting ocropus-linerec -> build/scripts-2.6
changing mode of build/scripts-2.6/ocropus-ctrain from 644 to 755
changing mode of build/scripts-2.6/ocropus-cedit from 644 to 755
changing mode of build/scripts-2.6/ocropus-calign from 644 to 755
changing mode of build/scripts-2.6/ocropus-cluster-coverage from 644 to 755
changing mode of build/scripts-2.6/ocropus-cedit.glade from 644 to 755
changing mode of build/scripts-2.6/ocropus-dbinfo from 644 to 755
changing mode of build/scripts-2.6/ocropus-extract-csegs from 644 to 755
changing mode of build/scripts-2.6/ocropus-cluster-csegs from 644 to 755
changing mode of build/scripts-2.6/ocropus-pages from 644 to 755
changing mode of build/scripts-2.6/ocropus-linerec from 644 to 755
running install_lib
creating /usr/local/lib/python2.6/dist-packages/ocropy
copying build/lib.linux-x86_64-2.6/ocropy/models.py -> /usr/local/lib/python2.6/dist-packages/ocropy
copying build/lib.linux-x86_64-2.6/ocropy/simplerec.py -> /usr/local/lib/python2.6/dist-packages/ocropy
copying build/lib.linux-x86_64-2.6/ocropy/ocrobook.py -> /usr/local/lib/python2.6/dist-packages/ocropy
copying build/lib.linux-x86_64-2.6/ocropy/dbtables.py -> /usr/local/lib/python2.6/dist-packages/ocropy
copying build/lib.linux-x86_64-2.6/ocropy/binnednn.py -> /usr/local/lib/python2.6/dist-packages/ocropy
copying build/lib.linux-x86_64-2.6/ocropy/fstutils.py -> /usr/local/lib/python2.6/dist-packages/ocropy
copying build/lib.linux-x86_64-2.6/ocropy/lang.py -> /usr/local/lib/python2.6/dist-packages/ocropy
copying build/lib.linux-x86_64-2.6/ocropy/utils.py -> /usr/local/lib/python2.6/dist-packages/ocropy
copying build/lib.linux-x86_64-2.6/ocropy/components.py -> /usr/local/lib/python2.6/dist-packages/ocropy
copying build/lib.linux-x86_64-2.6/ocropy/improc.py -> /usr/local/lib/python2.6/dist-packages/ocropy
copying build/lib.linux-x86_64-2.6/ocropy/isolatedcc.py -> /usr/local/lib/python2.6/dist-packages/ocropy
copying build/lib.linux-x86_64-2.6/ocropy/__init__.py -> /usr/local/lib/python2.6/dist-packages/ocropy
byte-compiling /usr/local/lib/python2.6/dist-packages/ocropy/models.py to models.pyc
byte-compiling /usr/local/lib/python2.6/dist-packages/ocropy/simplerec.py to simplerec.pyc
byte-compiling /usr/local/lib/python2.6/dist-packages/ocropy/ocrobook.py to ocrobook.pyc
byte-compiling /usr/local/lib/python2.6/dist-packages/ocropy/dbtables.py to dbtables.pyc
byte-compiling /usr/local/lib/python2.6/dist-packages/ocropy/binnednn.py to binnednn.pyc
byte-compiling /usr/local/lib/python2.6/dist-packages/ocropy/fstutils.py to fstutils.pyc
byte-compiling /usr/local/lib/python2.6/dist-packages/ocropy/lang.py to lang.pyc
byte-compiling /usr/local/lib/python2.6/dist-packages/ocropy/utils.py to utils.pyc
byte-compiling /usr/local/lib/python2.6/dist-packages/ocropy/components.py to components.pyc
byte-compiling /usr/local/lib/python2.6/dist-packages/ocropy/improc.py to improc.pyc
byte-compiling /usr/local/lib/python2.6/dist-packages/ocropy/isolatedcc.py to isolatedcc.pyc
byte-compiling /usr/local/lib/python2.6/dist-packages/ocropy/__init__.py to __init__.pyc
running install_scripts
copying build/scripts-2.6/ocropus-ctrain -> /usr/local/bin
copying build/scripts-2.6/ocropus-cedit -> /usr/local/bin
copying build/scripts-2.6/ocropus-calign -> /usr/local/bin
copying build/scripts-2.6/ocropus-cluster-coverage -> /usr/local/bin
copying build/scripts-2.6/ocropus-cedit.glade -> /usr/local/bin
copying build/scripts-2.6/ocropus-dbinfo -> /usr/local/bin
copying build/scripts-2.6/ocropus-extract-csegs -> /usr/local/bin
copying build/scripts-2.6/ocropus-cluster-csegs -> /usr/local/bin
copying build/scripts-2.6/ocropus-pages -> /usr/local/bin
copying build/scripts-2.6/ocropus-linerec -> /usr/local/bin
changing mode of /usr/local/bin/ocropus-ctrain to 755
changing mode of /usr/local/bin/ocropus-cedit to 755
changing mode of /usr/local/bin/ocropus-calign to 755
changing mode of /usr/local/bin/ocropus-cluster-coverage to 755
changing mode of /usr/local/bin/ocropus-cedit.glade to 755
changing mode of /usr/local/bin/ocropus-dbinfo to 755
changing mode of /usr/local/bin/ocropus-extract-csegs to 755
changing mode of /usr/local/bin/ocropus-cluster-csegs to 755
changing mode of /usr/local/bin/ocropus-pages to 755
changing mode of /usr/local/bin/ocropus-linerec to 755
running install_data
copying 2m2-reject.cmodel -> /usr/local/share/ocropus/models
copying multi3.cmodel -> /usr/local/share/ocropus/models
creating /usr/local/share/ocropus/gui
copying ocropus-cedit.glade -> /usr/local/share/ocropus/gui
running install_egg_info
Writing /usr/local/lib/python2.6/dist-packages/ocropy-0.1.egg-info
$ cd ../pyopenfst/
$ ls
Makefile	    dict-costs		 openfst_templates.i  setup.py
ascii.voc	    openfst.i		 openfst_typedefs.i   test-openfst.py
dict-1000words	    openfst_iterators.i  openfst_weights.i    test-openfst0.py
dict-1000words.fst  openfst_symtab.i	 scripts
$ make
python setup.py build
running build
running build_py
file openfst.py (for module openfst) not found
file openfst.py (for module openfst) not found
running build_ext
building '_openfst' extension
swigging openfst.i to openfst_wrap.cpp
swig -python -c++ -o openfst_wrap.cpp openfst.i
creating build
creating build/temp.linux-x86_64-2.6
gcc -pthread -fno-strict-aliasing -DNDEBUG -g -fwrapv -O2 -Wall -Wstrict-prototypes -fPIC -I/usr/include/python2.6 -c openfst_wrap.cpp -o build/temp.linux-x86_64-2.6/openfst_wrap.o
cc1plus: warning: command line option "-Wstrict-prototypes" is valid for Ada/C/ObjC but not for C++
openfst_wrap.cpp: In function 'char* GetString(fst::StdMutableFst*, int)':
openfst_wrap.cpp:3391: warning: comparison between signed and unsigned integer expressions
openfst_wrap.cpp: In function 'wchar_t* WGetString(fst::StdMutableFst*, int)':
openfst_wrap.cpp:3416: warning: comparison between signed and unsigned integer expressions
openfst_wrap.cpp: In function 'PyObject* _wrap_new_LogVectorFst(PyObject*, PyObject*)':
openfst_wrap.cpp:8719: warning: 'argv[0]' may be used uninitialized in this function
openfst_wrap.cpp: In function 'PyObject* _wrap_Invert(PyObject*, PyObject*)':
openfst_wrap.cpp:14180: warning: 'argv[0]' may be used uninitialized in this function
openfst_wrap.cpp: In function 'PyObject* _wrap_new_StdVectorFst(PyObject*, PyObject*)':
openfst_wrap.cpp:5788: warning: 'argv[0]' may be used uninitialized in this function
openfst_wrap.cpp: In function 'PyObject* _wrap_TopSort(PyObject*, PyObject*)':
openfst_wrap.cpp:15236: warning: 'argv[0]' may be used uninitialized in this function
openfst_wrap.cpp: In function 'PyObject* _wrap_Copy(PyObject*, PyObject*)':
openfst_wrap.cpp:16249: warning: 'argv[0]' may be used uninitialized in this function
openfst_wrap.cpp: In function 'PyObject* _wrap_Connect(PyObject*, PyObject*)':
openfst_wrap.cpp:13604: warning: 'argv[0]' may be used uninitialized in this function
openfst_wrap.cpp: In function 'PyObject* _wrap_Verify(PyObject*, PyObject*)':
openfst_wrap.cpp:15482: warning: 'argv[0]' may be used uninitialized in this function
openfst_wrap.cpp: In function 'PyObject* _wrap_Minimize(PyObject*, PyObject*)':
openfst_wrap.cpp:14284: warning: 'argv[0]' may be used uninitialized in this function
openfst_wrap.cpp: In function 'PyObject* _wrap_RmEpsilon(PyObject*, PyObject*)':
openfst_wrap.cpp:14966: warning: 'argv[0]' may be used uninitialized in this function
creating build/lib.linux-x86_64-2.6
g++ -pthread -shared -Wl,-O1 -Wl,-Bsymbolic-functions build/temp.linux-x86_64-2.6/openfst_wrap.o -lfst -o build/lib.linux-x86_64-2.6/_openfst.so
sudo python setup.py install
[sudo] password for tmb: 
running install
running build
running build_py
copying openfst.py -> build/lib.linux-x86_64-2.6
running build_ext
running install_lib
copying build/lib.linux-x86_64-2.6/openfst.py -> /usr/local/lib/python2.6/dist-packages
copying build/lib.linux-x86_64-2.6/_openfst.so -> /usr/local/lib/python2.6/dist-packages
byte-compiling /usr/local/lib/python2.6/dist-packages/openfst.py to openfst.pyc
running install_egg_info
Removing /usr/local/lib/python2.6/dist-packages/openfst-0.4.egg-info
Writing /usr/local/lib/python2.6/dist-packages/openfst-0.4.egg-info
$ 
```