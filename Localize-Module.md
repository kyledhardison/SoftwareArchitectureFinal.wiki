Welcome to the Software Architecture Final Project wiki!

Kyle Hardison & John Brown

# Localize Module Design Document

The Localize Module's goal is to allow a developer to translate strings without having to deal with all of the code overhead associated with the boost library. 

## Localize Overview

Localize provides a layer of abstraction for handling string localization. Rather than having to track strings and locale status across an entire application with many calls to the boost locale library, these settings can be handled persistently with few calls to Localize.

Localize should be initialized and uninitialized by the Core. During initialization, it creates a singleton which all future calls to the module will interact with. 

All translation data should be stored within the Localize module prior to building. This provides a convenient place to seek out translation data, and prevents redundancy in the case of several modules using the same strings.

## Localize Features
* Take string arguments from other locations, and translate them to the chosen language.
* Allow the selection of translation languages at runtime.
* Allow 'one-off' translations to arbitrary languages to occur, regardless of current language selection.
* Allow the user to get and set the locale dynamically at runtime

## Localize API
The Localize module will present a number of functions:
* extern JOURNALING_API bool InitializeLocalize();
    * Create the Localize Singleton, initialize translation
* extern JOURNALING_API bool UnnitializeLocalize();
    * Destroy the Localize Singleton
* extern JOURNALING_API Localize* GetInstance();
    * Return the Singleton, or NULL if no singleton exists
* extern JOURNALING_API bool SetLocale(std::string locale);
    * Set the locale dynamically. 
    * Return True if successful, False if not
* extern JOURNALING_API std::string GetLocale();
    * Return the currently set locale
* extern JOURNALING_API bool Translate(std::string* str);
    * Translate str in place
    * Return True if translation was successful, False if not
* extern JOURNALING_API bool TranslateLocale(std::string* str, std::string locale);
    * Translate str in place to the locale specified by locale
    * Return True if translation was successful, False if not
    * Note: This does NOT persistently set the locale, it is a one-off translation

## UML Diagram
An example diagram covering initialization, uninitialization, and how a normal module would use Localize:
![](https://github.com/kyledhardison/SoftwareArchitectureFinal/blob/main/UML/Localize.png)