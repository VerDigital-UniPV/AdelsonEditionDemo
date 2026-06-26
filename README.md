Prototype digital music edition for Bellini's _Adelson e Salvini_

# Adelson e Salvini Demo Edition

This repository contains a demo of the edition.

Fragments of the third number of the opera demonstrate the localized alternatives functionality. Navigate to N.3, and open the *Alternatives Selector* view.

The *Create PDF* function on the top right corner demonstrates the costomized edition builder.

# Build Procedure
<!-- This needs to be expanded to include Docker and eXist -->
1. In order to build an [EXPath Package](http://exist-db.org/exist/apps/doc/repo.xml) Apache ANT must be installed on your system.
2. Download the `AdelsonEditionDemo` code or clone it via git.
3. Then open the command line prompt and navigate to the `AdelsonEditionDemo` folder, e.g.
```terminal
cd /Users/Your-Username/GitHub/EditionExample
```
4. Then launch the build process by executing
```terminal
ant
```
This will generate a `dist` folder  in the Repository containing `AdelsonEditionDemo-VERSION.xar` (e.g. `AdelsonEditionDemo-0.1.xar`). This file can be uploaded to the _eXist-db_ instance running VerDigital's fork of [Edirom-Online](https://github.com/VerDigital-UniPV/Edirom-Online).


# License Information

This repository contains fragments of files protected by copyright and is made available for demonstrative purposes only.
