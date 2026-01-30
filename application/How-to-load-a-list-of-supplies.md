You can create supplies in bulk by loading a CSV file with this format:

```
code,address,partitionCoefficient,personalId
```

You will need to add the previous list as a header and later add one line by user, for example:

```
code,address,partitionCoefficient,personalId
ES002100823465,123 Main St,0.078632,987654321S
ES004567891234,456 Elm St,0.049713,987654321S
ES007890123456,789 Oak St,0.104531,456123789D
```

In this example I am creating three new supplies that belong to two different users.

With this file, then you have to make a call to the endpoint `POST /api/v1/supplies/import` like in this example:

```
curl --location 'http://localhost:8443/api/v1/supplies/import' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer your-api-token' \
--form 'file=@"/path/to/supplies.csv"'
```

You can find an example of a mocked `supplies.csv` file in the path -> `src/test/resources/fixtures/supplies/supplies.csv`

Once you make the call providing the list of supplies, you will receive a response like this:

```
{
    "created": [
        "ES002100823465",
        "ES004567891234",
        "ES007890123456",
        "ES009876543210",
        "ES012345678901",
        "ES015678901234",
        "ES018901234567",
        "ES021234567890",
        "",
        "ES027890123456",
        "ES030123456789",
        "ES033456789012"
    ],
    "errors": [
        {
            "item": "ES036789012345",
            "errorMessage": "El usuario con identificador '963741852E' no ha sido encontrado. Revise que el identificador sea correcto."
        },
        {
            "item": "ES039012345678",
            "errorMessage": "El usuario con identificador '159487263B' no ha sido encontrado. Revise que el identificador sea correcto."
        }
    ]
}```

And later, you could make a call to the endpoint `GET /api/v1/supplies` to verify all created supplies are there.

```
curl --location 'http://localhost:8443/api/v1/supplies' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer your-api-token' \
--data ''
```