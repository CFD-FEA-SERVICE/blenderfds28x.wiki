[GEdit](https://wiki.gnome.org/Apps/Gedit) is a text editor for the GNOME desktop environment, Mac OS X and Microsoft Windows.

Designed as a general purpose text editor, gedit emphasizes simplicity and ease of use. It includes tools for editing source code and structured text such as markup languages. It is designed to have a clean, simple graphical user interface according to the philosophy of the GNOME project, and it is the default text editor for GNOME.

Released under the terms of the GNU General Public License, GEdit is free software.

### How to install GEdit FDS syntax highlight plugin

- Download the latest version from: https://github.com/firetools/blenderfds/tree/master/syntax-highlight
- In Linux, Copy the `fds.lang` file to the following locations:
   * `~/.local/share/gtksourceview-3.0/language-specs/`
   * `~/.local/share/gtksourceview-2.0/language-specs/`
   * `~/.local/share/gtksourceview-1.0/language-specs/`
- Run the `gedit` editor and enjoy FDS syntax highlighting.

[[images/syntax-highlighting/gedit.png]]

### License

This plugin is released under the GNU General Public License (GPL) 2016 by Emanuele Gissi, PhD.
