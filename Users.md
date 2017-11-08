> **NOTE:** the following endpoints assume a **base url prefix** including the `route` plugin config variable, e.g. `https://your.grav.site/api/`. We do not specify the route as this is customisable per plugin install.

## Content

- [Authentication](#authentication)
- [Get all users](#get-all-users)
- [Get a single user](#get-a-single-user)
- [Create new user](#create-new-user)
- [Update a user](#update-a-user)
- [Delete a user](#delete-a-user)

## Authentication

By default, the `/users` endpoint requires valid [authentication credentials](https://github.com/Regaez/grav-plugin-api/wiki/Authentication) in order to be used. You can also turn this off via your [API plugin settings](https://github.com/Regaez/grav-plugin-api/wiki/Plugin-Settings). 

> **NOTE:** As this endpoint exposes site user information, it is **not recommended** to disable authentication for this endpoint.

## Get all users

You can retrieve information about all users via:

**GET:** `/users`

### Response

```json
{
    "items": [
        {
            "id": "{{USERNAME}}",
            "attributes": {}
        }
    ],
    "meta" : {
        "count": "{{INTEGER}}"
    }
}
```

## Get a single user

You can retrieve information about a single user via:

**GET:** `/users/{USERNAME}`

where `USERNAME` is the `id` field returned by a `/users` request, or quite simply, the `username`. Therefore you can make a query such as: `/users/joe`

### Response

If the query is successful, it will return a `UserResource` object, formatted as follows:

```json
{
    "type": "user",
    "id": "joe",
    "attributes": {
        "username": "joe",
        "email": "joe.bloggs@example.com",
        "fullname": "Joe Bloggs",
        "title": "Administrator",
       	"access": {
       		"admin":{
       			"login": true,
       			"super": true
       		},
       		"site": {
       			"login": true
       		}
       	}
    },
    "links": {
    	"related": {
        	"self": "https://your.grav.site/api/users/joe"
    	}
    }
}
```

## Create new user

In order to create a new user, one must **not** already exist with the given `username`.

**POST:** `/users`

### Request Data

There are a minimum of three required fields you must provide for the POST request to be successful. These are: `username`, `password` and `email`. If any of these are not specified, then the user will not be created. They are all expected as plain strings. Additionally, the `email` field must be a **valid email format**.

There are further optional fields you may specify: `fullname`, `title`, `state`, and `access`.

The `fullname` should be a plain string. If no `fullname` is provided, then the user will simply be a fullname which is a [titleized](https://learn.getgrav.org/themes/twig-filters-functions#titleize) version of their username.

The `title` field should be a plain string. If no `title` is provided, then the user will simply be given the title: "User".

The `state` field should be a string, either `'enabled'` or `'disabled'`. If this field is not provided, then the user will be `enabled` by default.

The `access` field should be a JSON structure, matching a set of access roles on the site. If the `access` field is not provided, the default is simply: 

```json
"access": {
	"site": {
		"login": true
	}
}
```

Below is a valid POST request data object (with the bare minimum fields required):

```json
{
    "username": "bob",
    "password": "p4ssw0rd!",
    "email": "bob@example.com"
}
```

### Response

If the `POST` is successful, the response shall be a `UserResource` object of the user just created.

## Update a user

You can update an existing user with a `PATCH` request.

**PATCH:** `/users/{USERNAME}`

where `USERNAME` is the `id` field returned by a `/users` request, or quite simply, the `username`.

### Request Data

In order to change user information, you **must** provide a valid `password` for that user.

Similarly to a `POST` request, you can also submit the following fields: `email`, `title`, `fullname`, and `new_password`. 

Additionally, if you authenticate as an `admin`, you may also change the `access` rights for the user.

Therefore you can make a `PATCH` query such as: `/users/bob`, providing the data:

```json
{
    "password": "p4ssw0rd!",
    "fullname": "Bobby Bobkins",
    "email": "bobby@bobkins.me"
}
```
Existing `access` information will not changed, unless the corresponding key is explicitly set. In order to remove an existing role, you must set the field's value to `null`, such as "custom_field" in the example above.

### Response

If the `PATCH` is successful, the response shall be a `UserResource` object of the user just updated.

## Delete a user

You can delete an existing user with a `DELETE` request.

**DELETE:** `/users/{USERNAME}`

where `USERNAME` is the `id` field returned by a `/users` request, or quite simply, the `username`.

> **WARNING:** THIS WILL PERMANENTLY DELETE A USER. IT CANNOT BE UNDONE. It is recommended to instead `PATCH` a user and set `"state": "disabled"` for the user, if you do not want the user active any longer.

### Response

If the deletion is successful, the API will respond with a `204` no-content status code.
