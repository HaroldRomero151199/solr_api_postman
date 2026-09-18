# Solr API Postman Collection

This repository contains a Postman collection for interacting with a Solr instance using basic authentication.

The collection includes requests for:

- Inspecting schema fields
- Viewing field types
- Updating field definitions
- Exporting documents from a core
- Testing Solr endpoints through Postman

## Project Purpose

This project is intended to make it easier to test and document Solr API calls in a reusable and organized way using Postman. It is especially useful for developers working with Solr-managed indexes and needing a fast way to validate schema changes, queries, and exports.

## Repository Structure

```text
.
├── collections/
│   └── solr.postman_collection.json
├── postman/
│   └── globals/
└── README.md
```


Included Requests
The Postman collection includes examples such as:

fields – retrieves schema fields from a Solr core
fieldsTypes – lists the available field types
updateField – updates a field definition in the schema
export – exports documents from the configured Solr cor

Prerequisites
Before using this collection, make sure you have:

Postman installed
Access to a running Solr instance
Valid credentials for the Solr API
The name of the Solr core you want to query
Setup
Clone the repository:

git clone https://github.com/HaroldRomero151199/solr_api_postman.git
cd solr_api_postman

Open the collection file:

collections/solr.postman_collection.json
Import it into Postman.

Configure the environment variables or Postman globals:

host
username
password
core
Example values:


{
  "host": "https://app.solr.com/solr",
  "username": "solr",
  "password": "SolrRocks",
  "core": "core"
}
