Try out the API at http://uwbp-ontology.herokuapp.com/

# Search API

The endpoint currently takes GET requests to `/bp/api/search/` (official name pending) with the search term embedded in the query string as 'bpsearch' (official name pending).

Example: 

To search for 'anglais' we can do

`curl http://uwbp-ontology.herokuapp.com/bp/api/search?bpsearch=anglais`

This will return a list of JSON objects representing languoids with matching identifiers, so for this example, this is returned:

`[{"glottocode": "stan1293", "iso": "eng", "name": "English", "level": "language"}, {"glottocode": "midd1317", "iso": "enm", "name": "Middle English", "level": "language"}, {"glottocode": "tsha1245", "iso": "tsj", "name": "Tshangla", "level": "language"}]`

The search API currently does not support whole/partial matching or restriction to english identifiers only. Coming soon! 

# Languoid Admin Endpoints

To add a languoid, create a POST request to `/languoid` with sample payload below:
```
{
    "id": "test0000", # this is the alphanumeric code (glottocode, probably)
    "name": "Test",
    "level": "dialect",
    "status": "safe"
}
```
There are also longitute, latitude, hid, bookkeeping and newick fields. The endpoints to add children, descendants, macroareas and countries to languoids are coming soon.

You can also GET at `/languoid/{id}`, e.g. `/languoid/stan1293`.

# Identifier Admin Endpoints

**/identifiers** - this endpoint takes some parameters to manipulate identifiers for languages. 

**POST** request to `/identifiers` for adding, takes a JSON body with the following fields (an example below):
```
{
    "glottocode": "baka1272",
    "lang": "en",
    "name": "Test_011",
    "type": "name",
    "description": "lexvo" // Optional
}
```
This will return a JSON object with the following fields:
```
{
    "message": "Identifier successfully added.", // If successful
    "identifier": "Test_011", // This property will not exist if it errors
    "error": "err_msg" // Will exist if errors
}
```
**DELETE** request to `/identifiers` for deleting, takes a JSON body with the following fields (an example below):
```
{
    "glottocode": "baka1272",
    "lang": "en",
    "name": "Test_011",
    "type": "name",
    "description": "lexvo" // Optional
}
```
This will return a JSON object with the following fields:
```
{
    "message": "{num deleted} identifier(s) successfully deleted.", // If successful
    "identifier": "Test_011", // This property will not exist if it errors
    "error": "err_msg" // Will exist if errors
}
```
**POST** request to `/identifiers` for updating, takes a JSON body with the following fields (an example below):
```
{
    "old" : {
        "lang": "en",
        "name": "Test_011",
        "type": "name",
        "description": "lexvo" // Optional
    }, 
    "new": {
        // Any subset of the fields above that need to be updated
    }
}
```
This will return a JSON object with the following fields:
```
{
    "message": "{num updated} identifier(s) successfully updated.", // If successful
    "identifier": "Test_011", // This property will not exist if it errors
    "error": "err_msg" // Will exist if errors
}
```