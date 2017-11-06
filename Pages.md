> **NOTE:** the following endpoints assume a **base url prefix** including the `route` plugin config variable, e.g. `https://your.grav.site/api/`. We do not specify the route as this is customisable per plugin install.

## Content

- [Get all pages](#get-all-pages)
- [Get a single page](#get-a-single-page)
- [Create new page](#create-new-page)
- [Update a page](#update-a-page)
- [Delete a page](#delete-a-page)

## Get all pages

You can retrieve information about all pages via:

**GET:** `/pages`

### Response

```json
{
    "items": [
        {
            "id": "{{PAGE_ID}}",
            "attributes": {}
        }
    ],
    "meta" : {
        "count": "{{INTEGER}}"
    }
}
```

## Get a single page

You can retrieve information about a single page via:

**GET:** `/pages/{PAGE_ID}`

where `PAGE_ID` is the `id` field returned by a `/pages` request, or quite simply, the `rawRoute` of a page. Therefore you can make a query such as: `/pages/blog/my-first-post`

### Response

If the query is successful, it will return a `PageResource` object, formatted as follows:

```json
{
    "type": "page",
    "id": "blog/my-first-post",
    "attributes": {
        "children": [],
        "childType": "",
        "content": "<p>This is my <em>first</em> post!</p>",
        "date": 1509140168,
        "eTag": false,
        "expires": 604800,
        "exists": true,
        "extension": ".md",
        "extra": {},
        "filePathClean": "user/pages/blog/my-first-post/post.md",
        "folder": "my-first-post",
        "frontmatter": "title: My first post",
        "header": {
            "title": "My first post"
        },
        "home": true,
        "id": "",
        "isDir": false,
        "isFirst": false,
        "isLast": false,
        "isPage": true,
        "language": null,
        "lastModified": false,
        "maxCount": 20,
        "media": [],
        "menu": "My first post",
        "metadata": {},
        "modified": 1509140168,
        "modularTwig": false,
        "modular": false,
        "name": "post.md",
        "order": "",
        "orderDir": "asc",
        "orderBy": "default",
        "orderManual": [],
        "parent": "/blog",
        "permalink": "https://your.grav.site/blog/my-first-post",
        "publishDate": null,
        "published": true,
        "raw": "---\ntitle: My first post\n---\n\nThis is my *first* post!",
        "rawMarkdown": "This is my *first* post!",
        "rawRoute": "/blog/my-first-post",
        "root": false,
        "routable": true,
        "route": "/blog/my-first-post",
        "routeCanonical": "/blog/my-first-post",
        "slug": "my-first-post",
        "summary": "",
        "taxonomy": [],
        "template": "post",
        "title": "My first post",
        "translatedLanguages": [],
        "unpublishDate": null,
        "untranslatedLanguages": [],
        "visible": true
    },
    "links" : {
        "self": "https://your.grav.site/blog/my-first-post"
    }
}
```

## Create new page

In order to create a new page, one must **not** already exist at the specified route.

**POST:** `/pages`

### Request Data

There are a minimum of two required fields you must provide for the POST request to be successful. These are: `route` and `header`. If neither of these are specified, then the page will not be created. Additionally, the `header` field must be **valid JSON**.

There are two further optional fields you may specify: `content` and `template`. If a `template` is not defined, it will fallback to `default`. 

> NOTE: You do not need to include an extension in the template value.

The `content` should be a plain string, formatted using markdown syntax. If no `content` is given, then the page will simply be empty.

```json
{
    "route": "/blog/new-post",
    "header": {
        "title": "A new post",
        "custom_field": "this is a custom header field"
    },
    "template": "post",
    "content" : "This is some **markdown** content!"
}
```

### Response

If the `POST` is successful, the response shall be a `PageResource` object of the page just created.

## Update a page

You can update an existing page with a `PATCH` request.

**PATCH:** `/pages/{PAGE_ID}`

where `PAGE_ID` is the `id` field returned by a `/pages` request, or quite simply, the `rawRoute` of a page.

### Request Data

Similarly to a `POST` request, you can the following fields: `header`, `content`, and `template`. 

Therefore you can make a `PATCH` query such as: `/pages/blog/my-first-post`, providing the data:

```json
{
    "route": "/blog/my-first-post",
    "header": {
        "title": "My first updated page",
        "custom_field": null
    },
    "template": "post",
    "content" : "This is some _updated_ **markdown** content!"
}
```
When passing new `content` via a PATCH request, the existing page content will be *entirely overridden*.

Existing `header` information will not changed, unless the corresponding key is explicitly set. In order to remove an existing field, you must set the field's value to `null`, such as "custom_field" in the example above.

Setting `template` to a new value will rename the file to the newly specified `template`. If undefined, the template will not be changed.

### Response

If the `PATCH` is successful, the response shall be a `PageResource` object of the page just updated.

## Delete a page

You can delete an existing page with a `DELETE` request.

**DELETE:** `/pages/{PAGE_ID}`

where `PAGE_ID` is the `id` field returned by a `/pages` request, or quite simply, the `rawRoute` of a page.

> **WARNING:** THIS WILL PERMANENTLY DELETE A PAGE. IT CANNOT BE UNDONE. It is recommended to instead `PATCH` a page and set `"published": false` in the page's `header` if you do not want the page active on your site.

### Response

If the deletion is successful, the API will respond with a `204` no-content status code.
