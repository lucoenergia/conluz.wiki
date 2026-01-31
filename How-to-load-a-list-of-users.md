You can create user in bulk by loading a CSV file with this format:

```
number,fullName,personalId,address,email,phoneNumber,role,password
```

You will need to add the previous list as a header and later add one line by user, for example:

```
number,fullName,personalId,address,email,phoneNumber,role,password
1,John Doe,987654321S,123 Main St,john.doe@example.com,123-456-7890,admin,password1
2,Jane Smith,456123789D,456 Elm St,jane.smith@example.com,234-567-8901,partner,password2
```

In this example I am creating two users.

With this file, then you have to make a call to the endpoint `POST /api/v1/users/import` like in this example:

```
curl --location 'http://localhost:8443/api/v1/users/import' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer your-api-token' \
--form 'file=@"/path/to/users.csv"'
```

You can find an example of a mocked users.csv file in the path -> `src/test/resources/fixtures/users/users.csv`

Once you make the call providing the list of users, you will receive a response like this:

```
{
    "created": [
        "987654321S",
        "456123789D",
        "789123456F",
        "321654987G",
        "321654987V",
        "321654987D",
        "147258369G",
        "369258147E",
        "258369147E",
        "852963741D",
        "",
        "852963741"
    ],
    "errors": [
        {
            "personalId": "963741852E",
            "errorMessage": "No ha sido posible crear el usuario con los datos proporcionados."
        },
        {
            "personalId": "159487263B",
            "errorMessage": "No ha sido posible crear el usuario con los datos proporcionados."
        }
    ]
}
```

And later, you could make a call to the endpoint `GET /api/v1/users` to verify all created users are there.

```
curl --location 'http://localhost:8443/api/v1/users' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer your-api-token' \
--data ''
```