# PDF generation of pages
### REQUEST
Get all published pages of a locations
```http
GET /{location}/{language}/wp-json/ig-mpdf/v1/pdf HTTP/1.1
Host: web.integreat-app.de
```
### REQUEST
Get a published page and all of its children by id
```http
GET /{location}/{language}/wp-json/ig-mpdf/v1/pdf?id={id} HTTP/1.1
Host: web.integreat-app.de
```
### REQUEST
Get a published page and all of its children by permalink or slug
```http
GET /{location}/{language}/wp-json/ig-mpdf/v1/pdf?url={permalink or slug} HTTP/1.1
Host: web.integreat-app.de
```
