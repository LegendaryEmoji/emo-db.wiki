**fetch(Key): Fetch Data From Database.json File**

#### Parameters
Key - String

#### Response
Value - Any

#### JSDOC Comment
```js
/**
 * Fetch Data From Database.json File
 * @param {string} Key
 * @returns {string|object|array|boolean|any}
 */
```
#### Code
```js
if (!Key || typeof Key !== "string") throw new Error("Missing Key Or Type Is Not String");

const Data = await Read();

return Data[Key] || undefined;
```

#### Source
File - [emo-db.js](https://github.com/LegendaryEmoji/emo-db/blob/main/emo-db.js)  
Line - [#50](https://github.com/LegendaryEmoji/emo-db/blob/main/emo-db.js#L50)