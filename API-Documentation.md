# HealJai API Documentation

## Get isPsychiatrist
Get a boolean value which determines whether the user is a psychiatrist or not.

### URL
`GET api/getIsPsychiatrist`

#### REQUEST PARAMS ####
| Parameter | Type | Description |
|----------|:-------------:|:------|
|userId|string|User ID

### Success
Response

| Parameter | Type | Description |
|----------|:-------------:|:------|
|isPsychiatrist|boolean|A boolean value which determines whether the user is a psychiatrist or not

Example
```json
{
    "isPsychiatrist": true
}
```

#### Fail
Response

###### Status Code
`500`  Failed to retrieve user data

## Create user chat message
Create a new user chat message.

### URL
`POST api/createUserChatMessage`

#### REQUEST BODY ####
| Parameter | Type | Description |
|----------|:-------------:|:------|
|userId|string|User ID
|text|string|Text

### Success
Response

###### Status Code
`200` Message sent successfully

#### Fail
Response

###### Status Code
`500` Failed to send message

## Create psychiatrist chat message
Create a new psychiatrist chat message.

### URL
`POST api/createPsychiatristChatMessage`

#### REQUEST BODY ####
| Parameter | Type | Description |
|----------|:-------------:|:------|
|senderId|string|Sender's User ID
|tagNumber|string|Receiver's Tag Number
|text|string|Text

### Success
Response

###### Status Code
`200` Message sent successfully

#### Fail
Response

###### Status Code
`500` Failed to send message