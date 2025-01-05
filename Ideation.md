## The Gap:
I speak and develop using English. In previous projects I've needed to deploy programs to regions where English was not the primary language. I needed, but did not have, a simple tool to aid in internationalization/localization for text output, GUI labels, etc.

## The Goal:
I want a self-contained Matlab class that will replace pre-defined strings from the development language with appropriate strings from other languages as defined by an external library. 

To the operator this may appear as translation - but in fact it is simply a lookup table. There is no expectation that this project will tackle the complexities of actual language translation. Actual translation requires significant context for choosing the appropriate words to match intent between languages - it is expected that the developer (perhaps with assistance) will tackle the actual translation task through other means.

## Implementation Plans:
The pre-defined library should be accessible to facilitate the addition of new languages or to modify choices as appropriate for the locale.  The assumption is that co-developers familiar with the locale may be tasked with translating after an application is deployed and wish to modify the translations independently of the main program. 

Several options are possible for the library format, among them: CSV text file, JSON text file, Excel Notebook, SQL database (likely MYSQL for simplicity).
* CSV is quite rudimentary but is easy to edit in text programs or in Excel
* JSON offers much more elaborate data objects but is easily corrupted when editing
* Excel offers similar structure to CSV but limits us to a particular application
* SQL is by far the most robust but would require an additional tool for modifying the library
For this reason I will use a CSV text file.

It is acceptable, and indeed likely, that some fields in the library will be empty/NULL for some languages. This simply indicates the default string should be used and should not result in an error.

The first column of the external library is reserved for the development language and will be used as the lookup key for other languages.

This implementation will be limited to text strings. It will not attempt to translate common numerical formats (i.e. "12,340.00" in US/UK to "12  340,00" in other regions).

The class should default to using the input string as output if either (1) the external library is inaccessible, or (2) the external library does not have an entry for the given string. A settings flag may determine if the application externally logs a warning event in these cases. If any error occurs within the class the class should be as unobtrusive as possible and simply return the input string.

The class should support event-listeners for logging purposes. The class should broadcast an event when major changes, warnings, or errors occur. These may be acted on by external listeners as the developer deems appropriate. 

The class should have a method to enable/disable a listener to its own events and, when enabled, output the event message to the terminal. This will facilitate development/debug and serve as an example for developers of external applications.

The class should have a method that processes a typical Matlab GUI tree. Given (A) an input handle (probably, though not necessarily, the base figure) and (B) a target language; the method should examine known string fields for the given component type and translate them as configured. It should then recursively process any children components until the tree is exhausted. [PROBLEM] - how will the class know what the development language should be? We will have to use the current active language as the lookup instead of the default column.
[1/2/2025] New plan - we will add a dynamic property to each ui component.
This will have the name: [OriginalName]BF, and be used to store/update the development string. A listener attached to this dynamic property will update the property [OriginalName] when the BF property is changed.

Can we handle compound strings from multiple parts? It will complicate the lookup process.
Can we track the input/output strings (or groups of strings) and use these to map back in forth? Basically compound strings will become dynamic keys added to the library but kept in memory instead of the external library file.

Can we handle complex strings with html styling? Could we treat it as a compound string?

The class should have a method to return the list of all languages available in the library.

The class should have a method to return the current active language.

The class should have a method to return the system language preference.

The default language choice is simply the development language. The lookup should use the default values (first column) from the library as a means of testing that the process is working. If logging is enabled developers might use this to quickly determine which strings are not present in the current library.

Languages should ideally be defined to match some external reference like i18n etc.
[1/2/205] https://en.wikipedia.org/wiki/List_of_ISO_639_language_codes

The library may need a boolean field to indicate that a given string should not be translated. It may be that we add strings to the library at one point but for some reason do not want them acted on in practice.

Strings are often padded with leading and/or trailing spaces for layout. We should ignore these during lookup but preserve them in output.

The class should have a development flag to create/append a new library, adding entries when they don't match current keys.

The class should have a development flag to automatically query a web service (likely Google Translate) to translate new keys when they are added to the library. Enabling this should warn about potential privacy and corporate IP issues and confirm the user wishes to proceed. Ideally this will be commandline when toggled from the commandline, otherwise modal popup.

