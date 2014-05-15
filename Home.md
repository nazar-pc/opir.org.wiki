## opir.org public API:

GET `api/Precincts` `?number={number}&page={page}`
* number - OPTIONAL, number of returned precincts
* page - OPTIONAL, page from 1 (default) of returned results
No auth needed.

Response:
```json
[

    {
        "id": "1",
        "number": "011092",
        "lat": "44.9737",
        "lng": "34.0797",
        "violations": "0"
    },
    {
        "id": "2",
        "number": "011093",
        "lat": "44.969",
        "lng": "34.0806",
        "violations": "0"
    },
    {
        "id": "3",
        "number": "011094",
        "lat": "44.9667",
        "lng": "34.0802",
        "violations": "0"
    },
    {
        "id": "4",
        "number": "011095",
        "lat": "44.9584",
        "lng": "34.0748",
        "violations": "0"
    },
    {
        "id": "5",
        "number": "011096",
        "lat": "44.9568",
        "lng": "34.0825",
        "violations": "0"
    }
]
```

* id - precinct id
* number - precinct number
* lat - latitude
* lng - longitude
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

---

POST `api/Precincts/{id}/streams`
```json
{
    "stream_url" : "bla bla bla"
}
```

Where `{id}` is precinct id. Auth required.

Response:

```json
5
```

`200 OK` and id of created stream or standard error.

---

GET `api/Precincts/{id}/violations`

Where `{id}` is precinct id. No auth needed.

---

POST `api/Precincts/{id}/violations`
```json
{
    "text" : "bla bla bla",
    "images" : [
        "some url",
        "another url, as much as needed"
    ],
    "video" : "https://www.youtube.com/watch?v=txBfhpm1jI0"
}
```

Where `{id}` is precinct id. Auth required.

At least one of `text`, `images`, `video` should be non-empty.

Response:

```json
5
```

`200 OK` and id of created violation or standard error.

---

GET `api/Districts`

No auth needed.

Response:
```json
[

    {
        "district": "1",
        "count": "83",
        "lat": "44.943931579589844",
        "lng": "34.08034570533109",
        "violations": "0"
    },
    {
        "district": "2",
        "count": "88",
        "lat": "44.956511367451064",
        "lng": "34.149921590631656",
        "violations": "0"
    },
    {
        "district": "3",
        "count": "163",
        "lat": "45.60496930549481",
        "lng": "34.34698462925074",
        "violations": "0"
    },
    {
        "district": "4",
        "count": "133",
        "lat": "45.21994666766403",
        "lng": "33.468302303687075",
        "violations": "0"
    }
]
```
* district - district id
* count - number of precincts
* lat - approximate latitude
* lng - approximate longitude

---

GET `api/Violations` `?number={number}&last_id={last_id}`
* number - OPTIONAL, number of returned precincts
* last_id - OPTIONAL, id of last received violation is used to return previous violations without repeating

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