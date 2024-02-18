# HealJai API Documentation

## Get isPsychiatrist
Get a boolean value which determines whether the user is a psychiatrist or not.

### URL
`GET api/getIsPsychiatrist?userId=123456789`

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
