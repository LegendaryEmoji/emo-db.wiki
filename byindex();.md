**Get Property From Index**

#### Parameters
Index - Number

#### Response
Value - Array | Undefined

#### JSDOC Comment
```js
/**
 * Get Property From Index
 * @param {number} Index 
 * @returns {array|undefined}
 */
```
#### Code
```js
if (!Index || typeof Index != "number") throw new Error("Missing Index Or Index Type Is Not Number!");

const Data = (await Object.entries(await Read()))[Index];

return Data || undefined;
```

#### Source
File - [emo-db.js](https://github.com/LegendaryEmoji/emo-db/blob/main/emo-db.js)  
Line - [#93](https://github.com/LegendaryEmoji/emo-db/blob/main/emo-db.js#L93)