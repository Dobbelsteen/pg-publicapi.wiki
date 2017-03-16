```
PUT /publicapi/places/{url}
```

Updating a place uses the same template as the one used for creating a place.  
If you want to empty a field, just add the key of the field, and an empty string/array after.

Regarding arrays, such as `personas`, `tags`, `videos`, `links`, `opening_hours` and `availability`:  
If you add them to your request, the whole previous array will be overwritten.  
So, if you already had 1 persona for example, if you want to add a 2nd, you have to send both personas in the request.

**TODO:** Example

#### URL parameters
- `url` The identifying url of a place

#### Arguments
```
...
```