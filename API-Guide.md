Try out the API at http://uwbp-ontology.herokuapp.com/

# Search API

The endpoint currently takes GET requests to /bp/api/search/ (official name pending) with the search term embedded in the query string as 'bpsearch' (official name pending).

Example: 

To search for 'anglais' we can do

`curl http://localhost:6543/bp/api/search?bpsearch=anglais`

This will return a list of JSON objects representing languoids with matching identifiers, so for this example, this is returned:

`[{"glottocode": "stan1293", "iso": "eng", "name": "English", "level": "language"}, {"glottocode": "midd1317", "iso": "enm", "name": "Middle English", "level": "language"}, {"glottocode": "tsha1245", "iso": "tsj", "name": "Tshangla", "level": "language"}]`

The search API currently does not support whole/partial matching or restriction to english identifiers only. Coming soon! 

# Languoid Admin Endpoints

Coming soon.

# Identifier Admin Endpoints

Coming soon.