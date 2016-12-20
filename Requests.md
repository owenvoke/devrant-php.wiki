# REQUEST

The Base API is accessed from the <https://www.devrant.io/api> domain. All data is sent and received in the JSON format and all API requests require authentication.

## HTTP VERBS

Verb   | Description
------ | -------------------------------------------
HEAD   | Query HTTP headers
GET    | Retrieve resources
POST   | Creates resources or execute custom actions
PUT    | Partial update of resources
DELETE | Delete resources

### QUERY PARAMETERS

There are many cases where you need to load data related to the resource being requested, so query parameters can be added to the API calls to provide this data.