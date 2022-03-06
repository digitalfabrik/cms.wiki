# Sending the Development Header
To prevent tracking of API calls during tests and development, use the "X-Integreat-Development" header. Example:
````
curl -H "X-Integreat-Development: true"  \
https://cms.integreat-app.de/testumgebung/de/wp-json/extensions/v3/pages
````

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
    "description": String,           // description of location
    "live": Boolean,                 // determines if the location is live or hidden
    "prefix": String|null,           // prefix of location name, e.g. "Stadt"
    "name_without_prefix": String,   // location name without prefix
    "plz": Number|null,              // plz (Postleitzahl/ZIP) of location
    "extras": Boolean,               // true if at least one extra is enabled
    "events": Boolean,               // true if events are enabled
    "pois": Boolean,                 // true if points of interest are enabled
    "push_notifications": Boolean,   // true if push-notifications are enabled
    "tunews": Boolean,               // true if TüNews are enabled
    "longitude": Number|null,        // longitude of the geographic center of the city/county
    "latitude": Number|null,         // latitude of the geographic center of the city/county
    "bounding_box": []|null,         // list of two coordinates
    "aliases": null|{                     // value can also be NULL
        "alias1": {                  // name of a city alias (smaller municipality within a county)
            "longitude": Number,          // longitude of the geographic center of the city/county alias
            "latitude": Number,           // latitude of the geographic center of the city/county alias
        },
        ...
     }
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
    "push_notifications": Boolean    // true if push-notifications are enabled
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
# Pages/Events/Locations/Disclaimer
### REQUEST
Get all pages/events/locations/disclaimer
```http
GET /{site}/{language}/wp-json/extensions/v3/{pages|events|locations|disclaimer} HTTP/1.1
Host: web.integreat-app.de
```
### RESPONSE
```javascript
[
  {
    "id": Number,
    "url": String,             // url to post
    "path": String,            // path to post (url without host)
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
      "recurrence_id": Number|null,
      "timezone": String              // Olson timezone or UTC manual offset
    },
    "location": {                     // only present on event- or location-endpoint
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
Get only pages/events/disclaimer, which have been modified (includes created) or deleted (send the ids/paths and hashes of all local pages as json). Either ids or paths are required, but cannot be mixed in the same request.
```http
POST /{site}/{language}/wp-json/extensions/v3/{pages|events|disclaimer} HTTP/1.1
Host: web.integreat-app.de
Content-Type: application/json
```
```javascript
[
  {
    "id": Number | "path": String,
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
      "id": Number | "path": String
    },
    ...
  ],
  "changed": [
    {
    ... (see GET-request above for details to the parameters of a post)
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
    ... (see request above for details to the parameters of a post)
}
````
# Children of a Post
### REQUEST
Get all descendants of a post by `{id}` or `{url}` (only one of both parameters is required) and the post itself. The default `depth` is 1, that means only direct children are returned. If more descendants are needed, the depth can be increased. If neither `id` nor `url` is provided, the root nodes will be returned.
```http
GET /{site}/{language}/wp-json/extensions/v3/children?id={id}&url={url}&depth={integer} HTTP/1.1
Host: web.integreat-app.de
````
### RESPONSE
````javascript
[
  {
    ... (see request above for details to the parameters of a post)
  },
  ...
]
````
If neither `id` nor `url` is set, the root pages will be returned.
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
    ... (see request above for details to the parameters of a post)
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
    "alias": String,        // alias (slug) of extra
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
##  Legacy-Endpoint for Page/Event/Disclaimer
This is a legacy endpoint. Use the endpoints for page, event, imprint page resp.
Feedback about a single page, event or disclaimer (also called "imprint page")
### REQUEST
```http
POST /{site}/{language}/wp-json/extensions/v3/feedback HTTP/1.1
Host: web.integreat-app.de
Content-Type: multipart/form-data or application/x-www-form-urlencoded
````
````javascript
"permalink": String|null,      // permalink of the page/event (required)
"comment": String,             // your message (either comment or rating is required)
"rating": 'up'|'down'|null,    // up- or downvote (either comment or rating is required)
"category": String|null,       // comment category ("Technisches Feedback" or null; any other string is treated like null)
````
##  Page
Feedback about a single page
### REQUEST
```http
POST /{site}/{language}/wp-json/extensions/v3/feedback/page HTTP/1.1
Host: web.integreat-app.de
Content-Type: multipart/form-data or application/x-www-form-urlencoded
````
````javascript
"slug": String|null,           // slug of the page (required)
"comment": String,             // your message (either comment or rating is required)
"rating": 'up'|'down'|null,    // up- or downvote (either comment or rating is required)
"category": String|null,       // comment category ("Technisches Feedback" or null; any other string is treated like null)
````
##  Event
Feedback about an event
### REQUEST
```http
POST /{site}/{language}/wp-json/extensions/v3/feedback/event HTTP/1.1
Host: web.integreat-app.de
Content-Type: multipart/form-data or application/x-www-form-urlencoded
````
````javascript
"slug": String|null,           // slug of the event (required)
"comment": String,             // your message (either comment or rating is required)
"rating": 'up'|'down'|null,    // up- or downvote (either comment or rating is required)
"category": String|null,       // comment category ("Technisches Feedback" or null; any other string is treated like null)
````
##  Imprint Page
Feedback about an imprint page
### REQUEST
```http
POST /{site}/{language}/wp-json/extensions/v3/feedback HTTP/1.1
Host: web.integreat-app.de
Content-Type: multipart/form-data or application/x-www-form-urlencoded
````
````javascript
"comment": String,             // your message (either comment or rating is required)
"rating": 'up'|'down'|null,    // up- or downvote (either comment or rating is required)
"category": String|null,       // comment category ("Technisches Feedback" or null; any other string is treated like null)
````
##  Extra
Feedback to a specific extra (also called "offer")
### REQUEST
```http
POST /{site}/{language}/wp-json/extensions/v3/feedback/{extra,offer} HTTP/1.1
Host: web.integreat-app.de
Content-Type: multipart/form-data or application/x-www-form-urlencoded
````
````javascript
"alias": String,               // alias/slug of the extra you want to comment on (required)
"comment": String,             // your message (either comment or rating is required)
"rating": 'up'|'down'|null,    // up- or downvote (either comment or rating is required)
"category": String|null,       // comment category ("Technisches Feedback" or null; any other string is treated like null)
````
##  Search
Feedback about a search result
### REQUEST
```http
POST /{site}/{language}/wp-json/extensions/v3/feedback/search HTTP/1.1
Host: web.integreat-app.de
Content-Type: multipart/form-data or application/x-www-form-urlencoded
````
````javascript
"query": String,               // query string of the search you want to comment on (required)
"comment": String,             // your message (either comment or rating is required)
"rating": 'up'|'down'|null,    // up- or downvote (either comment or rating is required)
"category": String|null,       // comment category ("Technisches Feedback" or null; any other string is treated like null)
````
##  Cities
Feedback to all available cities/ about the city-list (also called "regions", "region list")
### REQUEST
```http
POST /wp-json/extensions/v3/feedback/cities HTTP/1.1
Host: web.integreat-app.de
Content-Type: multipart/form-data or application/x-www-form-urlencoded
````
````javascript
"comment": String,             // your message (either comment or rating is required)
"rating": 'up'|'down'|null,    // up- or downvote (either comment or rating is required)
"category": String|null,       // comment category ("Technisches Feedback" or null; any other string is treated like null)
````
##  Categories
Feedback to the main categories of a city (also called "region"), e.g. which category is missing
### REQUEST
```http
POST /{site}/{language}/wp-json/extensions/v3/feedback/categories HTTP/1.1
Host: web.integreat-app.de
Content-Type: multipart/form-data or application/x-www-form-urlencoded
````
````javascript
"comment": String,             // your message (either comment or rating is required)
"rating": 'up'|'down'|null,    // up- or downvote (either comment or rating is required)
"category": String|null,       // comment category ("Technisches Feedback" or null; any other string is treated like null)
````
##  Extras
Feedback to all available extras (also called "offers"), e.g. which extra is missing
### REQUEST
```http
POST /{site}/{language}/wp-json/extensions/v3/feedback/{extras,offers} HTTP/1.1
Host: web.integreat-app.de
Content-Type: multipart/form-data or application/x-www-form-urlencoded
````
````javascript
"comment": String,             // your message (either comment or rating is required)
"rating": 'up'|'down'|null,    // up- or downvote (either comment or rating is required)
"category": String|null,       // comment category ("Technisches Feedback" or null; any other string is treated like null)
````
##  Events
Feedback to all available events, e.g. which type of events are missing
### REQUEST
```http
POST /{site}/{language}/wp-json/extensions/v3/feedback/events HTTP/1.1
Host: web.integreat-app.de
Content-Type: multipart/form-data or application/x-www-form-urlencoded
````
````javascript
"comment": String,             // your message (either comment or rating is required)
"rating": 'up'|'down'|null,    // up- or downvote (either comment or rating is required)
"category": String|null,       // comment category ("Technisches Feedback" or null; any other string is treated like null)
````
#  Firebase Messages
Retrieve messages that were sent with Google Firebase Cloud Messaging.

The topic for FCM messages is in the format ```/topics/{blog-id}-{language-code}-{channel}```

## Get messages (for channel)
Without the channel variable, messages for all channels will be included. Filtering with HTTP GET variables by filter and single message id is supported.
```http
GET /{site}/{language}/wp-json/extensions/v3/fcm?channel={channel}&id={id} HTTP/1.1
Host: web.integreat-app.de
Content-Type: application/json
````
````javascript
[
  {
    "id": Integer,       // message ID
    "title": String,     // message title
    "message": String,   // message body
    "timestamp": String, // YYYY-MM-DD HH:MM:SS
    "channel": String    // channel name
  },
  ...
]
````
#  Push content
Push content into the Integreat CMS

## Page
### Request
```http
POST /{site}/{language}/wp-json/extensions/v3/pushpage HTTP/1.1
Host: web.integreat-app.de
Content-Type: application/json
````
````javascript
{
  "page_id": Integer, // The ID of the page that should be updated, optional
  "content": String,  // The content for the page, can be HTML
  "token": String     // The token can be obtained from the push content box in the page editing GUI
}
````
### Response
````
{
  "status": String //"success", "error", "denied"
}
````
# Test API with WebApp
To to the JS Console of your browser developers tools, then use the following JavaScript console command:
```
window.localStorage.setItem('api-url', 'your test api url')
```
for example:
```
window.localStorage.setItem('api-url', 'https://cms-test.integreat-app.de');
window.localStorage.setItem('api-url', 'https://cms-dev.integreat-app.de');
```