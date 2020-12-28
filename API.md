
# **Currently not working as intended**

Changes to the database structure has created problems for the API lambda's. This just need a fix, but currently the need for an API is not prioritized.

# API Calls

## Authentication
All API calls are locked behind an API key. Contact a team member to be granted one.

The API key must be added to the header as (case sensitive) "X-Api-Key": "mykey"

## Create Form
Defines all questions and the categories they belong to. 

### Path
Any calls must be done to `https://i1c8a92yl3.execute-api.eu-central-1.amazonaws.com/_stage_/createform`

`_stage_` must be `master` or `development` and creates the Form in their respective environment.

### Body
The body must consist exclusively of a JSON object on the following format:

```
[
  {
    "topic": "My Topic",
    "category": "My Category",
    "text": "This text describes the topic, so that the user knows what they are answering"
    "qid": "unique_id" (optional)
  }
]
```

`qid` is a value that will be returned from any call retrieving data from the application. It is optional, but necessary to compare results from different Forms, if topic is not consistent.

### Returns
On success, returns a string telling how many environments it was successfully created in. (For now only possible to create one)

## Get Last Data
Returns the last image, aka. the last answers for each user with for the current form.

### Path
Any calls must be done as a GET call to `https://i1c8a92yl3.execute-api.eu-central-1.amazonaws.com/_stage_/getlastdata`

`_stage_` must be `master` or `development` and retrieves the last image for their respective environments.

### Body
No body is needed.

### Returns
On success, returns the last image as a JSON object on the following format:

```
[
  {
    "example.name@knowit.no": [
      {
        "category": "My Category",
        "topic": "My Topic",
        "qid": "unique_id",
        "knowledge": 2.5,
        "motivation": 3
      {
    [
  {
]
```
`knowledge` is the answered knowledge of the user.
`motivation` is the answered motivation of the user.