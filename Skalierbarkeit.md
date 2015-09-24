Points to consider when scaling massively (where massively = hundreds of municipalities in a month)

## Data volume
**Challenge**: Big cities can have multiple megabytes of data, loading everything synchronously when selecting the city could take some time

** Solution**: Pagination

## Issue Tracking
**Challenge**: Multiple {cities, persons, languages, devices, app versions} - each combination can have different issues. We need to keep them organized