Welcome to the Software Architecture Final Project wiki!

Kyle Hardison & John Brown

# Localize Module Design Document

The Localize Module's goal is to allow a developer to translate strings without having to deal with all of the code overhead associated with the boost library. The Localize Module should be initialized alongside the Core, and it will present one object which all of a given application will use for its translations. 

## Localize Features
* Take string arguments from other locations, and translate them to the chosen language.
* Allow the selection of translation languages at runtime.
* Allow translations to arbitrary languages to occur, regardless of current language selection.

## Localize API
The Localize module will present a number of functions:
