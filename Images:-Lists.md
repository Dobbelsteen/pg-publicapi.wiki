## Add image to List
```
POST /publicapi/lists/{url}/images
```

#### URL parameters
- `url` The identifying url of a List

#### Arguments
- `image` (required)
  - **Valid values:** FILE with extension jpg, jpeg, png or gif

#### Response

**Note:** The returned `id`, is the identifier of the image.  
This identifier is used when you want to remove the image from this List

```
{
    "name": "MnKFKJ9hlbqIbR9PN0HH",
    "path": "MnKFKJ9hlbqIbR9PN0HH.png",
    "mime": "image/png",
    "id": 218
}
```

## Remove image from List
```
DELETE /publicapi/lists/{url}/images/{id}
```

#### URL parameters
- `url` The identifying url of a List
- `id` The id of the image you want to remove

#### Response

```
{
    "code": 200,
    "message": "Image successfully deleted"
}
```