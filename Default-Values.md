
Default values can be set from column settings 


### undefine

By default, the default value is set to undefine which is ignored by Firestore.

### null

the default value can be set as null to make it possible to query for the empty field on Firestore.

### static

a static Default value, allow the initialisation field with a specific field

### Dynamic

Dynamic value feature allows for use of javascript code to be evaluated to generate a field value.

the document ref can be used to set the dynamic value

```javascript
const parentDoc = await ref.parent.parent.get()
return parentDoc.get("email")
```

Row and db are accessible 

```javascript
const query = await db.collection("someCollection").where("aField","==",row.someKey).get()

return query.docs[0].get("keyName")
```

any npm can be used just by requiring it Eg:

```javascript
const { v4: uuidv4 } = require('uuid');
return uuidv4();
```


Note: ES imports are currently not supported
