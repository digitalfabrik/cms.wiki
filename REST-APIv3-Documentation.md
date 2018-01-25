# Multisites/Instances/Locations
Get all available or hidden locations
### REQUEST
```http
GET /wp-json/extensions/v3/sites/{live|hidden} HTTP/1.1
Host: web.integreat-app.de
```
### RESPONSE
```javascript
[
  {
    "id": Number,
    "name": String,
    "icon": String,           // url to icon
    "cover_image": String,    // url to cover_image
    "color": String,          // hex-representation of main color (currently #FFA000)
    "path": String,           // path to site (without host)
    "description": String     // usually the same as "name"
  },
  ...
]
```
# Languages
Get all available languages of a location
### REQUEST
```http
GET /{site}/de/wp-json/extensions/v3/languages HTTP/1.1
Host: web.integreat-app.de
```
### RESPONSE
```javascript
[
  {
    "id": Number,
    "code": String,                // language-code, e.g. "de" or "en"
    "native_name": String,
    "country_flag_url": String,    // url to flag-image
    "dir": String                  // reading direction {"ltr"|"rtl"}
  },
  ...
]
```
# Pages/Events/Disclaimer
### REQUEST
Get all pages/events/disclaimer
```http
GET /{site}/{language}/wp-json/extensions/v3/{pages|events|disclaimer} HTTP/1.1
Host: web.integreat-app.de
```
### RESPONSE
```javascript
[
  {
    "id": Number,
    "url": String,
    "title": String,
    "modified_gmt": String,    // date and time of the last modification ("YYYY-MM-DD HH:MM:SS")
    "excerpt": String,         // post summary (usually the first paragraph of the content without html tags)
    "content": String,
    "parent": Number,          // id of parent category
    "order": Number,
    "available_languages": {
      String: {                // language code of available language
        "id": Number,          // id of translated post
        "url": String          // url of translated post
      },
      ...
    },
    "thumbnail": String,
    "event": {                        // only present on event-endpoint
      "id": Number,
      "start_date": String,           // YYYY-MM-DD
      "end_date": String,             // YYYY-MM-DD
      "all_day": Boolean,
      "start_time": String,           // HH:MM:SS local time
      "end_time": String,             // HH:MM:SS local time
      "recurrence_id": Number|null
    },
    "location": {                     // only present on event-endpoint
      "id": Number|null,
      "name": String|null,
      "address": String|null,
      "town": String|null,
      "state": String|null,
      "postcode": String|null,
      "region": String|null,
      "country": String|null,
      "latitude": String|null,
      "longitude": String|null
    },
    "hash": String             // MD5-hash of post
  },
  ...
]
```
### REQUEST
Get only pages/events/disclaimer, which have been modified or deleted (send the ids and hashes of all local pages as json)
```http
POST /{site}/{language}/wp-json/extensions/v3/{pages|events|disclaimer} HTTP/1.1
Host: web.integreat-app.de
Content-Type: application/json
```
```javascript
[
  {
    "id": Number,
    "hash": String
  },
  ...
]
```
### RESPONSE
```javascript
{
  "deleted": [
    {
      "id": Number
    },
    ...
  ],
  "changed": [
    {
      "id": Number,
      "url": String,
      "title": String,
      "modified_gmt": String,    // date and time of the last modification ("YYYY-MM-DD HH:MM:SS")
      "excerpt": String,         // post summary (usually the first paragraph of the content without html tags)
      "content": String,
      "parent": Number,          // id of parent category
      "order": Number,
      "available_languages": {
        String: {                // language code of available language
          "id": Number,          // id of translated post
          "url": String          // url of translated post
        },
        ...
      },
      "thumbnail": String,
      "event": {                        // only present on event-endpoint
        "id": Number,
        "start_date": String,           // YYYY-MM-DD
        "end_date": String,             // YYYY-MM-DD
        "all_day": Boolean,
        "start_time": String,           // HH:MM:SS local time
        "end_time": String,             // HH:MM:SS local time
        "recurrence_id": Number|null
      },
      "location": {                     // only present on event-endpoint
        "id": Number|null,
        "name": String|null,
        "address": String|null,
        "town": String|null,
        "state": String|null,
        "postcode": String|null,
        "region": String|null,
        "country": String|null,
        "latitude": String|null,
        "longitude": String|null
      },
      "hash": String             // MD5-hash of post
    },
    ...
  ]
}
```
# Single Post
### REQUEST
Get a single post by id or url (only one of both parameters is required)
```http
GET /{site}/{language}/wp-json/extensions/v3/post?id={id}&url={url} HTTP/1.1
Host: web.integreat-app.de
````
### RESPONSE
````javascript
{
  "id": Number,
  "url": String,
  "title": String,
  "modified_gmt": String,    // date and time of the last modification ("YYYY-MM-DD HH:MM:SS")
  "excerpt": String,         // post summary (usually the first paragraph of the content without html tags)
  "content": String,
  "parent": Number,          // id of parent category
  "order": Number,
  "available_languages": {
    String: {                // language code of available language
      "id": Number,          // id of translated post
      "url": String          // url of translated post
    },
    ...
  },
  "thumbnail": String,
  "event": {                        // only present if post is event
    "id": Number,
    "start_date": String,           // YYYY-MM-DD
    "end_date": String,             // YYYY-MM-DD
    "all_day": Boolean,
    "start_time": String,           // HH:MM:SS local time
    "end_time": String,             // HH:MM:SS local time
    "recurrence_id": Number|null
  },
  "location": {                     // only present if post is event
    "id": Number|null,
    "name": String|null,
    "address": String|null,
    "town": String|null,
    "state": String|null,
    "postcode": String|null,
    "region": String|null,
    "country": String|null,
    "latitude": String|null,
    "longitude": String|null
  },
  "hash": String             // MD5-hash of post
}
````
# Extras
Get all extras for a specific location (information is retrieved from one backend-option, so some fields may be missing)
### REQUEST
```http
GET /{site}/{language}/wp-json/extensions/v3/extras HTTP/1.1
Host: web.integreat-app.de
````
### RESPONSE
````javascript
[
  {
    "alias": String,
    "name": String,
    "type": String,
    "enabled": Boolean,
    "extension": {
      "url": String
    }
  },
  ...
]
````