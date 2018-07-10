# Endpoints
* [Directory, Identity](#directoryidentity) (GET)
* [Directory, Credential](#directorycredential) (GET)

* [Session](#session) (GET, PUT, PATCH)
* [Session Principal](#sessionprincipal) (GET, POST, PATCH)
* [Session Identity Basic](#sessionidentitybasic) (POST)
* [Session Credential Basic](#sessioncredentialbasic) (POST)
* [Session Credential OTP](#sessioncredentialotp) (POST)
* [Session Credential OTP Message](#sessioncredentialotpmessage) (POST)

* [Principal](#principal) (GET, POST, PATCH)

* [Identity Basic](#identitybasic) (POST)
* [Credential Basic](#credentialbasic) (GET, POST, PATCH)
* [Credential OTP](#credentialotp) (GET, POST, PATCH)
* [Credential OTP Message](#credentialotpmessage) (POST)
***
## /directory/identity/
### GET
#### Request
    GET /directory/identity/
#### Response
    200 OK

    {
        "status": 200,
        "result": {
            "basic": {
                "basic_internal": "<UUID>",
                "ldap": "<UUID>"
            }
        }
    }
***
## /directory/credential/
### GET
#### Request
    GET /directory/credential/
#### Response
    200 OK

    {
        "status": 200,
        "result": {
            "basic": {
                "basic_internal": "<UUID>"
            },
            "subnet": {
                "subnet_internal": "<UUID>"
            },
            "otp": {
                "onetimepassword_internal_phone_sms": "<UUID>",
                "onetimepassword_internal_google_authenticator": "<UUID>"
            },
            "token": {
                "token_internal_access_token": "<UUID>",
                "token_internal_ssl_certificate": "<UUID>"
            }
        }
    }
***
## /session/
### GET
#### Request
    GET /session
#### Response
    200 OK

    {
        "status": 200,
        "result": {
            "id": <UUID>,
            "principal_id": <UUID>,
            "evidences": [
                "authenticated",
                "knowledge_factor",
                "knowledge_factor_password"
            ]
        }
    }
### PUT
#### Request
    PUT /session

    {
        "identities": {
            "basic_internal": { "username": "customer" }
        },
        "credentials": {
            "basic_internal": { "password": "p@$$w0rd" }
        }
    }
#### Response
    200 OK
    Location: /session

    {
        "status": 200,
        "result": {
            "id": <UUID>,
            "evidences": [
                "authenticated",
                "knowledge_factor",
                "knowledge_factor_password"
            ]
        }
    }
### PATCH
#### Request
    PATCH /session
    X-OTP-Message: <UUID> Text

    {
        "credentials": {
            "onetimepassword_internal_phone_sms": {}
        }
    }
#### Response
    200 OK
    Location: /session

    {
        "status": 200,
        "result": {
            "id": <UUID>,
            "evidences": [
                "authenticated",
                "knowledge_factor",
                "knowledge_factor_password",
                "ownership_factor",
                "ownership_factor_otp_token",
                "ownership_factor_google_authenticator"
            ]
        }
    }
***
## /session/principal/
### GET
#### Request
    GET /session/principal/<UUID>
#### Response
    {
        "email": "???",
        "phone": "???",
        "brief_name": "???",
        "full_name": "???",
    }
### POST
#### Request
    POST /session/principal/

    {
        "email": "???",
        "phone": "???",
        "brief_name": "???",
        "full_name": "???",
    }
#### Response
    201 Created
    Location: /session/principal/<UUID>

    {
        "status": 201,
        "result": {
            "id": "<UUID>"
        }
    }
### PATCH
#### Request
    PATCH /session/principal/<UUID>

    {
        "email": "???",
        "phone": "???",
        "brief_name": "???",
        "full_name": "???",
    }
#### Response
    200 OK

    {
        "status": 200,
        "result": {
            "id": "<UUID>"
        }
    }
***
## /session/identity/basic/
### POST
#### Request
    POST /session/identity/basic/

    {
        "principal_id": "!!!",
        "directory_id": "!!!",
        "username": "!!!"
    }
#### Response
    201 Created
    Location: /session/identity/basic/<UUID>

    {
        "status": 201,
        "result": {
            "id": <UUID>
        }
    }
***
## /session/credential/basic/
### POST
#### Request
    POST /session/credential/basic/

    {
        "principal_id": "!!!",
        "directory_id": "!!!",
        "password": "!!!"
    }
#### Response
    201 Created
    Location: /session/credential/basic/<UUID>

    {
        "status": 201,
        "result": {
            "id": <UUID>
        }
    }
***
## /session/credential/otp/
### POST
#### Request
    POST /session/credential/otp/

    {
        "principal_id": "!!!",
        "directory_id": "!!!"
    }
#### Response
    201 Created
    Location: /session/credential/otp/<UUID>

    {
        "status": 201,
        "result": {
            "id": "<UUID>",
            "type": "online-qr|offline-none",
            "binding-data": "<QR code>"
        }
    }
***
## /session/credential/otp/message
### POST
#### Request
    POST /session/credential/otp/<UUID>/message

    {
        "action": "!!!
            email_validate|
            email_change|
            email_reset|
            phone_validate|
            phone_change|
            phone_reset|
            basic_credential_validate|
            basic_credential_change|
            basic_credential_reset|
            otp_credential_validate|
            otp_credential_change|
            otp_credential_reset",
    }
#### Response
    201 Created
    Location: /session/credential/otp/<UUID>/message/<UUID>

    {
        "status": 201,
        "result": {
            "id": "<UUID>"
        }
    }
***
## /principal/
### GET
#### Request
    GET /principal/<UUID or me>
#### Response
    {
        "email": "???",
        "phone": "???",
        "brief_name": "???",
        "full_name": "???",

        "identities": {
            "basic_internal": [
                { "id": "<UUID>", username": "test@example.com" }
            ]
        },
        "credentials": [
            "basic_internal": [
                { "id": "<UUID>" }
            ],
            "onetimepassword_internal_phone_sms": [
                { "id": "<UUID>" }
            ]
        ]
    }
### POST
#### Request
    POST /principal/
    Content-Location: /session/principal/<UUID>
    X-OTP-Message: <UUID> Text
    X-OTP-Message: <UUID> Text

    {
        "email": "???",
        "phone": "???",
        "brief_name": "???",
        "full_name": "???",

        "identities": {
            "basic_internal": [
                { "id": "<UUID>" }
            ]
        },
        "credentials": [
            "basic_internal": [
                { "id": "<UUID>" }
            ],
            "onetimepassword_internal_phone_sms": [
                { "id": "<UUID>" }
            ]
        ]
    }
#### Response
    201 Created
    Location: /principal/<UUID>

    {
        "status": 201,
        "result": {
            "id": <UUID>
        }
    }
### PATCH
#### Request
    PATCH /principal/<UUID or me>
    X-OTP-Message: <UUID> Text

    {
        "email": "???",
        "phone": "???",
        "brief_name": "???",
        "full_name": "???"
    }
#### Response
    200 OK
    Location: /principal/<UUID>

    {
        "status": 201,
        "result": {
            "id": <UUID>
        }
    }
***
## /identity/basic/
### POST
#### Request
    POST /identity/basic/

    {
        "principal_id": "!!!",
        "directory_id": "!!!",
        "username": "!!!"
    }
#### Response
    201 Created
    Location: /identity/basic/<UUID>

    {
        "status": 201,
        "result": {
            "id": <UUID>
        }
    }
### PATCH
#### Request
    PATCH /identity/basic/<UUID>
    X-OTP-Message: <UUID> Text

    {
        "principal_id": "!!!",
        "directory_id": "!!!",
        "username": "!!!"
    }
#### Response
    200 OK

    {
        "status": 200,
        "result": {
            "id": <UUID>
        }
    }
***
## /credential/basic/
### POST
#### Request
    POST /credential/basic/

    {
        "principal_id": "!!!",
        "directory_id": "!!!",
        "password": "!!!"
    }
#### Response
    201 Created
    Location: /credential/basic/<UUID>

    {
        "status": 201,
        "result": {
            "id": <UUID>
        }
    }
### PATCH
#### Request
    PATCH /credential/basic/<UUID>
    X-OTP-Message: <UUID> Text

    {
        "principal_id": "!!!",
        "directory_id": "!!!",
        "old_password": "???",
        "password": "!!!"
    }
#### Response
    200 OK

    {
        "status": 200,
        "result": {
            "id": <UUID>
        }
    }
***
## /credential/otp/
### GET
#### Request
#### Response
### POST
#### Request
    POST /credential/otp/
    Content-Location: /session/credential/otp/<UUID>
    X-OTP-Message: <UUID> Text

    {
        "principal_id": "!!!",
        "directory_id": "!!!"
    }
#### Response
    201 Created
    Location: /credential/otp/<UUID>

    {
        "status": 201,
        "result": {
            "id": <UUID>,
            "type": online-qr|offline-none,
            "binding-data": "<QR code>"
        }
    }
***
## /credential/otp/message
### POST
#### Request
    POST /credential/otp/<UUID>/message

    {
        "action": "!!!
            email_validate|
            email_change|
            email_reset|
            phone_validate|
            phone_change|
            phone_reset|
            basic_credential_validate|
            basic_credential_change|
            basic_credential_reset|
            otp_credential_validate|
            otp_credential_change|
            otp_credential_reset",
    }
#### Response
    201 Created
    Location: /credential/otp/<UUID>/message/<UUID>

    {
        "status": 201,
        "result": {
            "id": "<UUID>"
        }
    }
***