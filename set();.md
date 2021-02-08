**Set Data In Database.json File**

#### Parameters
Key - String  
Value - Any

#### Response
true - Boolean

#### JSDOC Comment
```js
/**
 * Set Data In Database.json File
 * @param {string} Key 
 * @param {string|object|array|boolean|any} Value
 * @returns {boolean}
 */
```
#### Code
```js
if (!Key || typeof Key != "string") throw new Error("Missing Key Or Type Is Not String");
if (!Value) throw new Error("Missing Value/Content");

const Data = await Read();

Data[Key] = Value;
await Write(Data);

return true;
```

#### Source
File - [emo-db.js](https://github.com/LegendaryEmoji/emo-db/blob/main/emo-db.js)  
Line - [#75](https://github.com/LegendaryEmoji/emo-db/blob/main/emo-db.js#L75)