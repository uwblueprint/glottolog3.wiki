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

This endpoint takes some parameters to identify a language, as well as a new identifier, and adds the identifier to the language. It is a POST request to `/identifiers` and it takes a JSON body with the following fields (an example below):
```
{
	"glottocode": "baka1272",
	"language": "en",
	"name": "Test_011",
	"type": "name",
	"description": "lexvo"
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