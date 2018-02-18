# Languoids

[Languoid model source code.](https://github.com/clld/glottolog3/blob/master/glottolog3/models.py#L205) Note that it inherits from CLLD's `CustomModelMixin` and `Language`. [Here is a useful example of adding a languoid](https://github.com/uwblueprint/glottolog3/blob/master/glottolog3/initdb.py#L251)

Languoid properties:

* id
* hid ("the id of a language in Harald's classification", not sure what this is)
* name (string representing glottocode)
* bookkeeping (boolean representing whether languoid is "retired" and only exists for bookkeeping purposes)
* newick (not sure what data structure they use here, see [Newick format on Wikipedia](https://en.wikipedia.org/wiki/Newick_format))
* latitude
* longitude
* status (LanguoidStatus, representing endangerment status)
* level (LanguoidLevel, e.g. family, language, or dialect)
* father (Languoid)

# Identifiers

The identifier's model exists at the clld level. [Useful code example for adding an identifier](https://github.com/uwblueprint/glottolog3/blob/master/glottolog3/initdb.py#L233). An identifier is associated with a languoid through a separate LanguageIdentifier table.

Identifier properties:

* id
* name
* type (string, e.g. "iso-693-3", "name")
* description
* lang (string, defaults to "en")

# Rules

These rules are from [glottolog's DB consistency check script](https://github.com/uwblueprint/glottolog3/blob/master/glottolog3/scripts/check_db_consistency.py). These rules are not currently enforced upon adding a row. Made into a wiki for readability. For more details about any rule, look at the script file.

### Most relevant rules:

* Each family node has a unique set of member languages
* Father of a dialect is a language or dialect
* Family has at least one subfamily or language
* Family has at least two languages
* Languoids have correct child family/language/dialect counts. (Every languoid has a property for counting its different types of children)
* Languoids have correct top-level family. (TODO: not sure what this means at a glance)
* Active languoids do not share iso639-3 identifiers
* Languoid has its name as Glottolog identifier (the name property is just a string, and not explicitly an identifier)
* Among active languages Glottolog names are unique

### Potentially relevant rules:

* Glottolog names lack problematic characters
* Inactive languoids lack parent and children
* Bookkeeping languoids lack children (not sure what the difference between bookkeeping and inactive languoids are. Both seem to be stored but not in use)
* Treeclosuretable is correct (TODO: not sure what this means. Maybe that the language graph must be a tree?)