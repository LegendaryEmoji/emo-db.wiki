**Get Type Of A Property**

#### Parameters
Key - String

#### Response
Value - Type | "array"

#### JSDOC Comment
```js
/**
 * Get Type Of A Property
 * @param {string} Key
 * @returns {type} 
 */
```
#### Code
```js
if (!Key || typeof Key != "string") throw new Error("Missing Key Or Type Is Not String!");

const Data = await Read();

if (!Data[Key]) return undefined;

return (Array.isArray(Data[Key]) ? "array" : typeof Data[Key]);
```

#### Source
File - [emo-db.js](https://github.com/LegendaryEmoji/emo-db/blob/main/emo-db.js)  
Line - [#251](https://github.com/LegendaryEmoji/emo-db/blob/main/emo-db.js#L251)