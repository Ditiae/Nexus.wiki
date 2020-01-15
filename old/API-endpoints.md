#### Add download link to mod entry

Endpoint - https://www.tdpain.net/nexusapi/link/add/

Method - POST

Returns - HTTP 201 on success

Parameters:

- `mod_id` - **required** and can be a number with a decimal point. Value specified must already have been created using the create mod entry endpoint, otherwise "Invalid mod_id" will be returned from the API.
- `download_url` - **required**.
- `key` - **required**. Internal API authentication key.

#### Remove a download link from a mod entry

Endpoint - https://www.tdpain.net/nexusapi/link/remove/

Method - POST

Returns: HTTP 200 on success, HTTP 404 if `mod_id` not found

Parameters:

- `mod_id` - **required** and can be a number with a decimal point. Value specified must already have been created using the add link entry endpoint, otherwise "No entry exists with specified ID" will be returned from the API, along with a HTTP 400 error.
- `key` - **required**. Internal API authentication key.

#### Retrieve a download link for a mod entry

Endpoint - https://www.tdpain.net/nexusapi/link/select/

Method - POST

Returns - HTTP 200 on success, HTTP 404 if no entries exist

Parameters:

- `key` - **required**. Internal API authentication key.