## opir.org public API:

GET `api/Precincts` `?number={number}&page={page}&fields={fields}&id={id}&flat`
* number - OPTIONAL, number of returned precincts
* page - OPTIONAL, page from 1 (default) of returned results
* fields - OPTIONAL, may contain coma separated list of fields that is necessary to get; available fields are `id,number,address,lat,lng,district,violations`, default value is `id,number,lat,lng,violations`; NOTE: only `violations` field changes with time, all other fields are stable and may be cached for a long time
* id - OPTIONAL, contain coma separated list of precincts ids
* flat - OPTIONAL, changes structure from array of objects to object with arrays that giver significantly smaller resulting JSON size

NOTE: if `number == 0` then this is CEC
NOTE: if `number < 1000` then this is district precinct

No auth needed.

Response:
```json
[
  {
    "id": 1,
    "number": "011092",
    "lat": 44.9737,
    "lng": 34.0797,
    "violations": 0
  },
  {
    "id": 2,
    "number": "011093",
    "lat": 44.969,
    "lng": 34.0806,
    "violations": 0
  },
  {
    "id": 3,
    "number": "011094",
    "lat": 44.9667,
    "lng": 34.0802,
    "violations": 0
  },
  {
    "id": 4,
    "number": "011095",
    "lat": 44.9584,
    "lng": 34.0748,
    "violations": 0
  },
  {
    "id": 5,
    "number": "011096",
    "lat": 44.9568,
    "lng": 34.0825,
    "violations": 0
  }
]
```

Response (flat):
```json
{
  "id": [
    1,
    2,
    3,
    4,
    5,
    6,
    7,
    8,
    9,
    10
  ],
  "number": [
    "011092",
    "011093",
    "011094",
    "011095",
    "011096",
    "011097",
    "011098",
    "011099",
    "011100",
    "011101"
  ],
  "lat": [
    44.9737,
    44.969,
    44.9667,
    44.9584,
    44.9568,
    44.9574,
    44.9542,
    44.9471,
    44.9539,
    44.9407
  ],
  "lng": [
    34.0797,
    34.0806,
    34.0802,
    34.0748,
    34.0825,
    34.0841,
    34.0818,
    34.088,
    34.079,
    34.0638
  ],
  "violations": [
    0,
    0,
    0,
    0,
    0,
    0,
    0,
    0,
    0,
    0
  ]
}
```

* id - precinct id
* number - precinct number
* address - string precinct address
* lat - latitude
* lng - longitude
* district - precinct district
* violations - number of violations

---

GET `api/Precincts/{id}`

Where `{id}` is precinct id. No auth needed.

Response:

```json
{

    "id": "25",
    "number": "011116",
    "address": "пл.Аеропорта, 17, смт Аерофлотське, м.Сімферополь, Автономна Республіка Крим, 95491",
    "lat": "45.0203",
    "lng": "34.0014",
    "district": "1",
    "violations": "0"

}
```
* id - precinct id
* number - precinct number
* address - string precinct address
* lat - latitude
* lng - longitude
* district - precinct district
* violations - number of violations

---

GET `api/Precincts/{id}/streams`

Where `{id}` is precinct id. No auth needed.

Response:
```json
[
  {
    "id": "1",
    "precinct": "1",
    "user": "2",
    "added": "1400348220",
    "stream_url": "https://www.youtube.com/watch?v=BUeNFKQ350o",
    "status": "-1"
  },
  {
    "id": "2",
    "precinct": "1",
    "user": "2",
    "added": "1400348417",
    "stream_url": "https://www.youtube.com/watch?v=BUeNFKQ350o",
    "status": "-1"
  },
  {
    "id": "3",
    "precinct": "1",
    "user": "2",
    "added": "1400348567",
    "stream_url": "https://www.youtube.com/watch?v=BUeNFKQ350o",
    "status": "-1"
  },
  {
    "id": "4",
    "precinct": "1",
    "user": "64",
    "added": "1400354293",
    "stream_url": "https://www.youtube.com/watch?v=BUeNFKQ350o",
    "status": "-1"
  },
  {
    "id": "5",
    "precinct": "1",
    "user": "64",
    "added": "1400354506",
    "stream_url": "https://www.youtube.com/watch?v=BUeNFKQ350o",
    "status": "-1"
  },
  {
    "id": "6",
    "precinct": "1",
    "user": "64",
    "added": "1400355068",
    "stream_url": "https://www.youtube.com/watch?v=BUeNFKQ350o",
    "status": "-1"
  }
]
```

---

POST `api/Precincts/{id}/streams`
```json
{
    "stream_url" : "https://www.youtube.com/watch?v=BUeNFKQ350o"
}
```

Only youtube and ustream links are supported.

Where `{id}` is precinct id. Auth required.

Response:

```json
5
```

`200 OK` and id of created stream or standard error.

---

GET `api/Precincts/{id}/violations`

Where `{id}` is precinct id. No auth needed.

Response:
```json
[
  {
    "id": "1",
    "precinct": "1",
    "user": "64",
    "date": "1400356060",
    "text": "Some violation",
    "images": [],
    "video": "",
    "status": "-1",
    "location": [],
    "device_model": ""
  },
  {
    "id": "2",
    "precinct": "1",
    "user": "64",
    "date": "1400356333",
    "text": "Some violation",
    "images": [],
    "video": "https://videorl",
    "status": "-1",
    "location": [44.9407, 34.0638],
    "device_model": "LG Optimus G e970"
  },
  {
    "id": "3",
    "precinct": "1",
    "user": "64",
    "date": "1400356497",
    "text": "Some violation",
    "images": [],
    "video": "https://videorl",
    "status": "-1",
    "location": [],
    "device_model": ""
  }
]
```

---

POST `api/Precincts/{id}/violations`
```json
{
    "text"         : "bla bla bla",
    "images"       : [
        "some url",
        "another url, as much as needed"
    ],
    "video"        : "https://www.youtube.com/watch?v=txBfhpm1jI0",
    "location"     : [44.9407, 34.0638],
    "device_model" : "LG Optimus G e970"
}
```

Where `{id}` is precinct id. Auth required.

At least one of `text`, `images`, `video` should be non-empty.

Only youtube and ustream video links are supported.

* location - OPTIONAL, array in form [latitude, longitude], 
* device_model - OPTIONAL, model of device when sending message, usually brand and model of phone or tablet

Response:

```json
5
```

`200 OK` and id of created violation or standard error.

---

GET `api/Precincts/search` `?text={text}&coordinates[]={lat}&coordinates[]={lng}`
* text - text string with precinct number, district number or part of address
* coordinates - OPTIONAL, array of coordinates `[lat, lng]`, is used for precincts ordering, closer precincts on the beginning of list

No auth needed.

Output limited to 20 items, if there are more items - they will be truncated.

Response:
```json
[
  {
    "id": 13523,
    "number": "350867",
    "address": "вул.Маршала Конєва, 6/5, м.Кіровоград, 25031",
    "lat": 48.5005,
    "lng": 32.2061,
    "district": 99,
    "violations": 0
  }
]
```

---

GET `api/Districts` `?fields={fields}`

* fields - OPTIONAL, may contain coma separated list of fields that is necessary to get; available fields are `district,count,lat,lng,violations`, default value is `district,count,lat,lng,violations`; NOTE: only `violations` field changes with time, all other fields are stable and may be cached for a long time

No auth needed.

Response:
```json
[

    {
        "district": 1,
        "count": 83,
        "lat": 44.943931579589844,
        "lng": 34.08034570533109,
        "violations": 0
    },
    {
        "district": 2,
        "count": 88,
        "lat": 44.956511367451064,
        "lng": 34.149921590631656,
        "violations": 0
    },
    {
        "district": 3,
        "count": 163,
        "lat": 45.60496930549481,
        "lng": 34.34698462925074,
        "violations": 0
    },
    {
        "district": 4,
        "count": 133,
        "lat": 45.21994666766403,
        "lng": 33.468302303687075,
        "violations": 0
    }
]
```
* district - district id
* count - number of precincts
* lat - approximate latitude
* lng - approximate longitude
* violations - number of violations on all precincts in district

---

GET `api/Violations` `?number={number}&last_id={last_id}`
* number - OPTIONAL, number of returned precincts
* last_id - OPTIONAL, id of last received violation is used to return previous violations without repeating
* search - OPTIONAL, like `text` parameter in `api/Precincts/search`

---

GET `api/Info`

No auth needed.

Response: JSON with HTML string that contains info about project.

---

GET `api/Help`

No auth needed.

Response: JSON with HTML string that contains information about how to help project.

---

Images uploading:

POST `Plupload`

File should have name `file`, one file per request. Auth required.

Successful response:
```json
{
    "jsonrpc" : "2.0",
    "result"  : "file url will be here",
    "id"      : "id"
}
```

Error response:
```json
{
    "jsonrpc" : "2.0",
    "error"   : {
        "code"    : "400",
        "message" : "400 File too large"
    },
    "id"      : "id"
}
```

---

POST `api/Precincts/violations/{id}/feedback`
```json
{
    "value" : "value"
}
```

Where `{id}` is violation id and `value` is `1` or `-1` if violation took place or not. Auth required.

Response:

```json
"ok"
```

---

GET `api/Versions/districts`
```json
1
```
Districts version of DB. when version changes list of districts should be reloaded.

---

GET `api/Versions/precincts`
```json
2
```
Precicnts version of DB. when version changes list of precicnts should be reloaded.