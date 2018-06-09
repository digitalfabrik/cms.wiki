# Locations/Multisites/Instances
### REQUEST
Get all locations (both live and hidden)
```http
GET /wp-json/extensions/v3/sites HTTP/1.1
Host: web.integreat-app.de
```
### RESPONSE
```javascript
[
  {
    "id": Number,                    // id of location
    "name": String,                  // prefix + name of location
    "icon": String,                  // url to icon
    "cover_image": String,           // url to cover_image
    "color": String,                 // hex-representation of main color (currently #FFA000)
    "path": String,                  // path to site (without host)
    "description": String            // description of location
    "live": Boolean                  // determines if the location is live or hidden
    "prefix": String|null            // prefix of location name, e.g. "Stadt"
    "name_without_prefix": String    // location name without prefix
    "plz": Number|null               // plz (Postleitzahl/ZIP) of location
    "extras": Boolean                // true if at least one extra is enabled
    "events": Boolean                // true if events are enabled
    "push-notifications": Boolean    // true if push-notifications are enabled
  },
  ...
]
```
### REQUEST
Get all live or hidden sites
```http
GET /wp-json/extensions/v3/sites/{live|hidden} HTTP/1.1
Host: web.integreat-app.de
```
### RESPONSE
```javascript
[
  {
    "id": Number,                    // id of location
    "name": String,                  // prefix + name of location
    "icon": String,                  // url to icon
    "cover_image": String,           // url to cover_image
    "color": String,                 // hex-representation of main color (currently #FFA000)
    "path": String,                  // path to site (without host)
    "description": String            // usually the same as "name"
    "prefix": String|null            // prefix of location name, e.g. "Stadt"
    "name_without_prefix": String    // location name without prefix
    "plz": Number|null               // plz (Postleitzahl/ZIP) of location
    "extras": Boolean                // true if at least one extra is enabled
    "events": Boolean                // true if events are enabled
    "push-notifications": Boolean    // true if push-notifications are enabled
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
    "parent": {
      "id": Number,            // id of parent post
      "url": String            // URL of parent post
    },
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
_Note:_ The disclaimer-endpoint will only return one post, not a list of posts.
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
      "parent": {
      "id": Number,              // id of parent post
      "url": String              // URL of parent post
    },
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
  "parent": {
      "id": Number,          // id of parent post
      "url": String          // URL of parent post
    },
  "order": Number,
  "available_languages": {
    String: {                // language code of available language
      "id": Number,          // id of translated post
      "url": String          // url of translated post
    },
    ...
  },
  "thumbnail": String,
  "hash": String             // MD5-hash of post
}
````
# Children of a Post
### REQUEST
Get all (direct) children of a post by id or url (only one of both parameters is required)
```http
GET /{site}/{language}/wp-json/extensions/v3/children?id={id}&url={url} HTTP/1.1
Host: web.integreat-app.de
````
### RESPONSE
````javascript
[
  {
    "id": Number,
    "url": String,
    "title": String,
    "modified_gmt": String,    // date and time of the last modification ("YYYY-MM-DD HH:MM:SS")
    "excerpt": String,         // post summary (usually the first paragraph of the content without html tags)
    "content": String,
    "parent": {
        "id": Number,          // id of parent post
        "url": String          // URL of parent post
    },
    "order": Number,
    "available_languages": {
      String: {                // language code of available language
        "id": Number,          // id of translated post
        "url": String          // url of translated post
      },
      ...
    },
    "thumbnail": String,
    "hash": String             // MD5-hash of post
  },
  ...
]
````
# Parents of a Post
### REQUEST
Get all (up to the root-page) parents of a post by id or url (only one of both parameters is required)
```http
GET /{site}/{language}/wp-json/extensions/v3/parents?id={id}&url={url} HTTP/1.1
Host: web.integreat-app.de
````
### RESPONSE
````javascript
[
  {
    "id": Number,
    "url": String,
    "title": String,
    "modified_gmt": String,    // date and time of the last modification ("YYYY-MM-DD HH:MM:SS")
    "excerpt": String,         // post summary (usually the first paragraph of the content without html tags)
    "content": String,
    "parent": {
        "id": Number,          // id of parent post
        "url": String          // URL of parent post
    },
    "order": Number,
    "available_languages": {
      String: {                // language code of available language
        "id": Number,          // id of translated post
        "url": String          // url of translated post
      },
      ...
    },
    "thumbnail": String,
    "hash": String             // MD5-hash of post
  },
  ...
]
````
# Extras
Get all enabled extras for a specific location
### REQUEST
```http
GET /{site}/{language}/wp-json/extensions/v3/extras HTTP/1.1
Host: web.integreat-app.de
````
### RESPONSE
````javascript
[
  {
    "name": String,         // name of extra
    "alias": String,        // alias of extra
    "url": String,          // url to extra
    "post": {               // post-data (key & value pairs) for url (if needed) as json-object
      String: String,
      ...
    }|null,
    "thumbnail": String,    // url of thumbnail
  },
  ...
]
````
# Feedback
##  Page/Event/Disclaimer
Feedback about a single page, event or disclaimer
### REQUEST
```http
POST /{site}/{language}/wp-json/extensions/v3/feedback HTTP/1.1
Host: web.integreat-app.de
Content-Type: application/json
````
````javascript
[
  {
    "id": Number|null,             // if of the page/event (either id or url is required)
    "permalink": String|null,      // permalink of the page/event (either id or url is required)
    "comment": String,             // your message (either comment or rating is required)
    "rating": 'up'|'down'|null,    // up- or downvote (either comment or rating is required)
  },
  ...
]
````
##  Extra
Feedback to a specific extra
### REQUEST
```http
POST /{site}/{language}/wp-json/extensions/v3/feedback/extra HTTP/1.1
Host: web.integreat-app.de
Content-Type: application/json
````
````javascript
[
  {
    "alias": String,               // alias of the extra you want to comment on (required)
    "comment": String,             // your message (either comment or rating is required)
    "rating": 'up'|'down'|null,    // up- or downvote (either comment or rating is required)
  },
  ...
]
````
##  Search
Feedback about a search result
### REQUEST
```http
POST /{site}/{language}/wp-json/extensions/v3/feedback/search HTTP/1.1
Host: web.integreat-app.de
Content-Type: application/json
````
````javascript
[
  {
    "query": String,               // query string of the search you want to comment on (required)
    "comment": String,             // your message (either comment or rating is required)
    "rating": 'up'|'down'|null,    // up- or downvote (either comment or rating is required)
  },
  ...
]
````
##  Cities
Feedback to all available cities / about the city-list
### REQUEST
```http
POST /{site}/{language}/wp-json/extensions/v3/feedback/cities HTTP/1.1
Host: web.integreat-app.de
Content-Type: application/json
````
````javascript
[
  {
    "comment": String,             // your message (either comment or rating is required)
    "rating": 'up'|'down'|null,    // up- or downvote (either comment or rating is required)
  },
  ...
]
````
##  Categories
Feedback to the main categories of a city, e.g. which category is missing
### REQUEST
```http
POST /{site}/{language}/wp-json/extensions/v3/feedback/categories HTTP/1.1
Host: web.integreat-app.de
Content-Type: application/json
````
````javascript
[
  {
    "comment": String,             // your message (either comment or rating is required)
    "rating": 'up'|'down'|null,    // up- or downvote (either comment or rating is required)
  },
  ...
]
````
##  Extras
Feedback to all available extras, e.g. which extra is missing
### REQUEST
```http
POST /{site}/{language}/wp-json/extensions/v3/feedback/extras HTTP/1.1
Host: web.integreat-app.de
Content-Type: application/json
````
````javascript
[
  {
    "comment": String,             // your message (either comment or rating is required)
    "rating": 'up'|'down'|null,    // up- or downvote (either comment or rating is required)
  },
  ...
]
````
##  Events
Feedback to all available events, e.g. which type of events are missing
### REQUEST
```http
POST /{site}/{language}/wp-json/extensions/v3/feedback/events HTTP/1.1
Host: web.integreat-app.de
Content-Type: application/json
````
````javascript
[
  {
    "comment": String,             // your message (either comment or rating is required)
    "rating": 'up'|'down'|null,    // up- or downvote (either comment or rating is required)
  },
  ...
]
````
# Test API with WebApp
To use any API URL with the WebApp, use the following JavaScript console command:
```window.localStorage.set('api-url', 'your test api url')```