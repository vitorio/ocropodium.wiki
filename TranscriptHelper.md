#labels Featured
# Introduction

This is a little GUI utility for generating and corrected ground-truth transcripts for use with Ocropus's "trainseg" mode.  Originally written for testing Ocropus on handwritten material, it also allows you to manually segment a line of text into it's component characters and export a ".cseg.png" image.

![http://ocropodium.cerch.kcl.ac.uk/wp-uploads/2010/03/Screenshot-0001-020018.png-150x150.png](http://ocropodium.cerch.kcl.ac.uk/wp-uploads/2010/03/Screenshot-0001-020018.png.png)

At the moment its main use case would be:

 * You want to generate some ground-truth data for use with Ocropus's "trainseg" mode
 * For this you'll eventually need:
   # a set of line images (the output from Ocropus "pages2lines")
   # a set of corresponding "cseg.txt" PNGs, encoded with each character a distinct colour
   # a set of corresponding "gt.txt" text files, with the same number of characters (minus spaces) as encoded in the CSeg file

For text with distinct character shapes (say, typewritten "aligned" text), you would do this:

 * run Ocropus book2pages, pages2lines, lines2fsts, and fsts2text on an image to generate a bookstore and (imperfect) transcript
 * run Tshelper, open the bookstore, and manually correct the transcripts:
   # if the transcript for a line is correct, hit Ctrl-Enter to write it as a ground-truth "gt.txt" file and advance to the next line
   # rinse and repeat, correcting the transcript as necessary
 * Create a character segmentation file by running Ocropus in "align" mode.  It will complain if there are any missing ".gt.txt" ground truth transcripts.
 * Run Ocropus "trainseg" on the bookstore
 * If there are any "transcript doesn't agree with cseg" errors you can use Tshelper to manually segment the mismatching line by dropping dividers between the characters until the transcript gets highlighted green.  Then export the manual segmentation as the new cseg.

   






## Prerequisites

 * Qt 4.6.1 (though earlier versions might work)

## Building the source

 * Check out the source
```
hg clone https://tshelper.ocropodium.googlecode.com/hg/ tshelper
```

 * From the install directory, run qmake on the tshelper.pro file
```
qmake tshelper.pro
```

 * Run make
```
make
```

Assuming all goes well you should end up with a "tshelper" binary in the working directory.  There's no install script so just run it with:

```
./tshelper <bookstore-directory>
```


# Usage

## Basic Transcript Correction
 * Open a bookstore by going to File -> Open Bookstore and browsing to the directory
 * The left/right arrow keys let you move between lines
 * Typing in a transcript and hitting Ctrl-Enter will save the text as a gt.txt and move to the next line

## Manual CSeg Creation
 * Open a bookstore
 * Press to 1 key to enter draw mode
 * Click in the gaps between each character to mark the segments
 * Click "Export GT" to save the transcript and the character segmentation PNG (beware, it will overwrite existing files)
 
## More on Marking Segments
 * Use the whitespace-guess button to add dividers based on whitespace, which can save you some work
 * There are three mouse modes: Draw, Move, and Delete.  Use the 1, 2, 3 keys to switch between them
 * Holding down the Alt modifier when moving the mouse rotates the mouse marker
 * Clicking on the divider nodes lets you move the just the node and not the whole line
 * Double-clicking on the line adds a new node, which you can drag around freely to segment more tricky characters

# Defects

There are lots of bugs; I'll try and fix them if anyone is interested enough in using it.   The big ones:

 * The bookstore loading is poor and won't scale well.  It's slow and loads line names into memory so large bookstores are not recommended.  You can cancel loading before it's completed and work with just the loaded pages though.
 * The mouse handling when manipulating dividers is a rather flakey
 * Lots more...