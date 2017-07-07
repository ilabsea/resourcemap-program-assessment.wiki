# Resource map API #

[TOC]
- - -
## Sign up ##

`HTTP POST /api/users`

#### Required parameters: ####
`user`:

* `email`: login by email address
* `password`: password
* `password_confirmation`: password confirmation

#### Example: ####

`POST http://resourcemap-sea.instedd.org/api/users`

```
#!json

{
  "user": {
    "email": "john@gmail.com",
    "password": "secret",
    "password_confirmation": "secret"
  }
}
```

Response:

```
#!json

{
  "success": true,
  "email": "john@gmail.com",
  "messages": []
}
```

## Sign in ##

`HTTP POST /api/users/sign_in`

#### Required parameters: ####
`user`:

* `email`: login by email address
* `password`: password

#### Example: ####

`POST http://resourcemap-sea.instedd.org/api/users/sign_in`

```
#!json

{
  "user": {
    "email": "john@gmail.com",
    "password": "secret"
  }
}
```

Response:

```
#!json

{
  "success": true,
  "auth_token": "QswTqzRAXbudR9szoZ5K"
}
```

## Sign out ##

`HTTP DELETE /api/users/sign_out`

#### Required parameters: ####
* `auth_token`: authentication token

#### Example: ####

`POST http://resourcemap-sea.instedd.org/api/users/sign_out?auth_token=QswTqzRAXbudR9szoZ5K`

## Collections list ##

`HTTP GET /api/collections`

#### Required parameters: ####
* `auth_token`: authentication token

#### Example: ####

`POST http://resourcemap-sea.instedd.org/api/collections?auth_token=QswTqzRAXbudR9szoZ5K`

Response:

```
#!json

[
  {
    "created_at":"2014-02-25T07:47:41Z",
   "description":"",
    "icon":"default",
    "id":2,
    "lat":"12.433249",
    "lng":"104.408339",
    "max_lat":"13.335673",
    "max_lng":"104.930039",
    "min_lat":"11.530824",
    "min_lng":"103.886638",
    "name":"Clinic",
    "public":true,
    "quota":0,
    "updated_at":"2014-02-25T10:05:26Z"
  }
]
```

## Get fields from collection ##

`HTTP GET /api/collections/<collection_id>/fields`

#### Required parameters: ####
* `collection_id`: collection id
* `auth_token`: authentication token

#### Example: ####

`GET http://resourcemap-sea.instedd.org/api/collections/2/fields?auth_token=QswTqzRAXbudR9szoZ5K`

Response:

```
#!json

[
  {
    "kind":"numeric",
    "code":"beds",
    "id":3,
    "name":"Beds",
    "collection_id": 2,
    "layer_id": 7,
    "ord": 1,
    "config": {
      "allows_decimals": false
    }
  },
  {
    "kind":"numeric",
    "code":"doctors",
    "id":4,
    "name":"Doctors",
    "collection_id": 2,
    "layer_id": 7,
    "ord": 2,
    "config": {
      "allows_decimals": false
    }
  }
]
```

## Query sites in collection ##

`HTTP POST /api/v1/collections/<collection_id>/sites.format`

#### Required parameters: ####
* `collection_id`: collection id
* `limit`: limit
* `offset`: offset
* `auth_token`: authentication token

#### Example: ####

`GET http://resourcemap-sea.instedd.org/api/collections/2/sites.json?auth_token=QswTqzRAXbudR9szoZ5K`

```
#!json

{
  "collection_id":2,
  "limit":2,
  "offset":0
}
```

Response:

```
#!json

[
{
  "id": 55,
  "collection_id": 2,
  "id_with_prefix": "AC14",
  "name":"Bayon Clinic",
  "lat": "11.530756",
  "lng": "104.93042",
  "properties": {
    "3": 5,
    "4": 2
  },
  "created_at": "2014-03-18T16:08:37Z",
  "updated_at": "2014-03-18T16:08:37Z",
  "uuid": "18054239-a183-4962-ab85-640b1786f21a"
},
{
  "id": 56,
  "collection_id": 2,
  "id_with_prefix": "AC14",
  "name":"Calmet Clinic",
  "lat": "11.530756",
  "lng": "104.93042",
  "properties": {
    "3": 5,
    "4": 2
  },
  "created_at": "2014-03-18T16:08:37Z",
  "updated_at": "2014-03-18T16:08:37Z",
  "uuid": "18054239-a183-4962-ab85-640b1786f21a"
}
]
```

## Create new site in collection ##

`HTTP POST /api/v1/collections/<collection_id>/sites`

#### Required parameters: ####
* `collection_id`: collection id
* `auth_token`: authentication token

#### Example: ####

`POST http://resourcemap-sea.instedd.org/api/v1/collections/2/sites?auth_token=QswTqzRAXbudR9szoZ5K`

```
#!json

{
  "site": {
    "name": "Bayon Clinic",
    "lat": 11.530756,
    "lng": 104.93042,
    "properties": {
      "3": 5,
      "4": 2
    }
  }
}
```

Response:

```
#!json

{
  "id": 55,
  "collection_id": 7,
  "id_with_prefix": "AC14",
  "name":"Bayon Clinic",
  "lat": "11.530756",
  "lng": "104.93042",
  "properties": {
    "3": 5,
    "4": 2
  },
  "created_at": "2014-03-18T16:08:37Z",
  "updated_at": "2014-03-18T16:08:37Z",
  "uuid": "18054239-a183-4962-ab85-640b1786f21a"
}
```
## Edit site in collection ##

`HTTP GET /api/v1/collections/<collection_id>/sites/<site_id>.json`

#### Required parameters: ####
* `collection_id`: collection id
* `site_id`: site id
* `auth_token`: authentication token

#### Example: ####

`GET http://resourcemap-sea.instedd.org/api/v1/collections/2/sites/1.json?auth_token=QswTqzRAXbudR9szoZ5K`


Response:

```
#!json
{
  "id": 1,
  "collection_id": 2,
  "id_with_prefix": "AC14",
  "name":"Bayon Clinic",
  "lat": "11.530756",
  "lng": "104.93042",
  "properties": {
    "3": 5,
    "4": 2
  },
  "created_at": "2014-03-18T16:08:37Z",
  "updated_at": "2014-03-18T16:08:37Z",
  "uuid": "18054239-a183-4962-ab85-640b1786f21a"
}
```

## Update site in collection ##

`HTTP PUT /api/v1/collections/<collection_id>/sites/<site_id>.json`

#### Required parameters: ####
* `collection_id`: collection id
* `site_id`: site id
* `auth_token`: authentication token

#### Example: ####

`PUT http://resourcemap-sea.instedd.org/api/v1/collections/2/sites/1.json?auth_token=QswTqzRAXbudR9szoZ5K`

```
#!json

{
  "site": {
    "id": 1,
    "collection_id": 2,
    "name": "Bayon Clinic",
    "lat": 11.530756,
    "lng": 104.93042,
    "properties": {
      "3": 5,
      "4": 2
    }
  }
}
```

Response:

```
#!json

{
  "id": 1,
  "collection_id": 2,
  "id_with_prefix": "AC14",
  "name":"Bayon Clinic",
  "lat": "11.530756",
  "lng": "104.93042",
  "properties": {
    "3": 5,
    "4": 2
  },
  "created_at": "2014-03-18T16:08:37Z",
  "updated_at": "2014-03-18T16:08:37Z",
  "uuid": "18054239-a183-4962-ab85-640b1786f21a"
}
```