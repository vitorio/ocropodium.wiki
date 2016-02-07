# Introduction

The Segviewer is a very simple GUI for visualising the results of Ocropus's page segmentation components.  It allows you to open a PNG file and compare the segmentation results as line and paragraph highlights.

It was intended that component parameters would be accessible via the GUI (and not just the environment) but this has not yet been implemented.

![http://ocropodium.cerch.kcl.ac.uk/wp-uploads/2010/03/SegViewer-150x150.png](http://ocropodium.cerch.kcl.ac.uk/wp-uploads/2010/03/SegViewer.png)

# Prerequisites

 * (Ocropus](http://code.google.com/p/ocropus/) >= 0.4.4
 * [Iulib](http://code.google.com/p/iulib/)
 * Qt 4.6.1 (older versions might work)

# Building

The Segviewer links against Ocropus & Iulib so you need them installed first.  If Ocropus is in a non-standard location edit the segviewer.pro file accordingly, i.e:
```
INCLUDEPATH += /my/path/to/iulib/include

LIBS += /my/path/to/iulib/lib
```

```
hg clone https://segviewer.ocropodium.googlecode.com/hg/ segviewer
```

 * From the install directory, run qmake on the segviewer.pro file
```
qmake segviewer.pro
```

 * Run make
```
make
```

Assuming all goes well you should end up with a "segviewer" binary in the working directory.  There's no install script so just run it with:

```
./segviewer
```


# Usage

Assuming you've built it OK there should be a list of Ocropus's "ISegmentPage" components in the Segment menu.  Opening a PNG image should show you the segmentation results, with lines and paragraphs bounded by red and blue boxes respectively.