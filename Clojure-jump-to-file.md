clojure-jump-to-file lets you put your cursor on a line that contains a filename/line-number, press a single keystroke, and jump to that line in that file.

[Video](https://github.com/marick/Midje-videos/raw/master/jumping-to-location.mov)

The magic keypress is C-h j.

Because the JVM only tells you the filename of an error - not the path - you have to give Emacs a root of a directory tree to search for matching filenames. The first time you type the magic keypress, you'll be prompted. If you want to change the root thereafter, use M-x midje-root.

To use midje-mode, put the contents of the [emacs directory](http://github.com/marick/Midje/tree/master/emacs/) in this distribution somewhere where your emacs can find it, then add this to .emacs:

     (require 'clojure-jump-to-file)
