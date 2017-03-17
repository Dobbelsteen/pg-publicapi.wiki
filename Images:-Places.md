## Add image to Place
```
POST /publicapi/places/{url}/images
```

#### URL parameters
- `url` The identifying url of a Place

#### Arguments
- `image` (required)
  - **Valid values:** FILE with extension jpg, jpeg, png or gif

#### JSON Response

**Note:** The returned `id`, is the identifier of the image.  
This identifier is used when you want to remove the image from this Place

```
{
    "name": "MnKFKJ9hlbqIbR9PN0HH",
    "path": "MnKFKJ9hlbqIbR9PN0HH.png",
    "mime": "image/png",
    "id": 218
}
```

## Remove image from Place
```
DELETE /publicapi/places/{url}/images/{id}
```

#### URL parameters
- `url` The identifying url of a place
- `id` The id of the image you want to remove

#### JSON Response

```
{
    "code": 200,
    "message": "Image successfully deleted"
}
```