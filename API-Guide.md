Try out the API at http://uwbp-ontology.herokuapp.com/

# Search API

The endpoint currently takes GET requests to `/bp/api/search/` (official name pending) with the search term embedded in the query string as 'bpsearch' (official name pending).

Example: 

To search for 'anglais' we can do

`curl http://uwbp-ontology.herokuapp.com/search?q=anglais&multilingual=true`

The multilingual flag is required since 'anglais' is a non-english identifier. This will return a list of JSON objects representing languoids with matching identifiers, so for this example, this is returned:

`[{"glottocode": "stan1293", "iso": "eng", "name": "English", "matched_identifiers": ["Anglais moderne", "anglais"], "level": "language"}, {"glottocode": "midd1317", "iso": "enm", "name": "Middle English", "matched_identifiers": ["Moyen anglais", "anglais moyen (1100-1500)"], "level": "language"}, {"glottocode": "tsha1245", "iso": "tsj", "name": "Tshangla", "matched_identifiers": ["Tshanglaish"], "level": "language"}]`

To restrict the search to whole word matches of the search term to language identifiers, the namequerytype flag should be set to whole, i.e. `/search?q=anglais&multilingual=true&namequerytype=whole`

# Languoid Admin Endpoints

### GET
`/languoid/{id}`, e.g. `/languoid/stan1293` 

### POST
To add a languoid, create a POST request to `/languoid` with sample payload below:
```
{
    "id": "test0000", # this is the alphanumeric code (glottocode, probably)
    "name": "Test",
    "level": "dialect",
    "status": "safe"
}
```
There are also longitute, latitude, hid, bookkeeping and newick fields. 
To add a descendant, create a POST request to '/languoid/{glottocode}/descendant` with sample payload:
```
{
    "descendant": "test0000"
}
```
To add a child, create a POST request to '/languoid/{glottocode}/child` with sample payload:
```
{
    "child": "test0000"
}
```

### PUT
To change a languoid, create a PUT request to `/languoid/{id}` with sample payload:
```
{
    "name": "Test",
    "latitude": 0,
    "longitude": 0
}
```

### DELETE
To delete a languoid, simply create a DELETE request to `/languoid/{id}`. This renders the languoid inactive and thus will not show up in search queries or requests.

# Identifier Admin Endpoints

**/identifiers** - this endpoint takes some parameters to manipulate identifiers for languages. 

**POST** request to `/identifier` for adding, takes a JSON body with the following fields (an example below):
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
**PUT** request to `/identifiers` for updating, takes a JSON body with the following fields (an example below):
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