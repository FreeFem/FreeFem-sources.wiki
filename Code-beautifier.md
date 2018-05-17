# Code beautifier

[Uncrustify](http://uncrustify.sourceforge.net/) is used in FreeFem++ as code beautifier.

The configuration file is in `tools/.uncrustify`.

## Installation

Releases are available for Windows [here](https://sourceforge.net/projects/uncrustify/files/).

On MacOS and Linux, you can compile it using the source available [here](https://github.com/uncrustify/uncrustify).

## Usage

Use the following command line (in the root of the FreeFem-sources directory):
```
uncrutify -c tools/.uncrutify file --replace
```
Where `file` is a C or C++ file (`.c`, `.cpp`, `.h`, `.hpp`, ...)