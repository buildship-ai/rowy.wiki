# Intro

Derivatives are functional columns that are evaluated when other specified columns on the table are set or updated.

Derivative scripts have access to the following variables
```javascript
ref:FirebaseFirestore.DocumentReference // reference of the row that is being evaluated 
storage:firebasestorage.Storage // access to firebase storage/cloud storage of the gcp project
db:FirebaseFirestore.Firestore // access to the firestore instance allowing to access any collection/doc 
auth:adminauth.BaseAuth // access to firebase auth
row // equivalent of doc.data() with types defined be the table structure
```


## Basic use case
Add an additional field to simplify client-side queries

Example: Generate boolean value to use in filtering requests based on the condition of multiple field values, without the need for creating a composite index.

```javascript
// mark document as ready for approval
if(row.amount && row.claim)return true;
else return false
```


## Intermediate use case
Use db to enrich document

Example: Add sensitive data to document in a secure backend environment rather than allowing client side to set it, Or to simplify the client app logic, you can use derivative to enrich document with data from other documents in the database

```javascript
// get user doc
const userDoc = db.collection('users').doc(row.uid)
return userDoc.get('email')
```

## Advanced use case
Use npm packages for external functionality.
### REST API Request 

To connect with any REST API you can install [got](https://www.npmjs.com/package/got) or other rest api libraries

Example: using GPT3 API to extract airport codes from a text then returning it as an array

```javascript
const got = require('got');
const prompt = `Airport code extractor:\n\nText: \"I want to fly form Los Angeles to Miami.\"\nAirport codes: LAX, MIA\n\nText: \"${row.text}\"\nAirport codes:`;

const url = 'https://api.openai.com/v1/engines/davinci/completions';
const params = {
    "prompt": prompt,
    "max_tokens": 60,
    "temperature": 0.3,
    "frequency_penalty": 0,
    "top_p":1,
    "stop":["\n"]
};
const headers = {
    'Authorization': `Bearer ${'secret-key'}`,
};
const response = await got.post(url, { json: params, headers: headers }).json();
return response.choices[0].text.split(',').map(x=>x.trim())
```

### Google cloud API

Example: Translating a text into another language

After [enabling the Translation api](https://console.cloud.google.com/flows/enableapi?apiid=translate.googleapis.com) you can translate any text with just few lines of code, with the api credentials automatically set by the cloud function as the [default service account](https://cloud.google.com/iam/docs/service-accounts#default)


```javascript
const {Translate} = require('@google-cloud/translate').v2;

// Instantiates a client 
const translate = new Translate();
// Translates text column into Spanish
const [translation] = await translate.translate(row.text, 'es');
return translation
```
