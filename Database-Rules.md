These rules are from [glottolog's DB consistency check script](https://github.com/uwblueprint/glottolog3/blob/master/glottolog3/scripts/check_db_consistency.py). These rules are not currently enforced upon adding a row. Made into a wiki for readability.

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

* Glottolog names lack problematic characters (see code for more details)
* Inactive languoids lack parent and children
* Bookkeeping languoids lack children (not sure what the difference between bookkeeping and inactive languoids are. Both seem to be stored but not considered usable)
* Treeclosuretable is correct (TODO: not sure what this means. Maybe that the language graph must be a tree?)