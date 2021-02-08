**Get Properties That Key Starts With Search String**

#### Parameters
Search - String

#### Response
Value - Object

#### JSDOC Comment
```js
/**
 * Get Properties That Key Starts With Search String
 * @param {string} Search
 * @returns {object} 
 */
```
#### Code
```js
if (!Search || typeof Search != "string") throw new Error("Missing Search Or Type Is Not String!");

const Data = await filter((Content) => Content.Key.startsWith(Search));

if (!Data) return {};

return Data;
```

#### Source
File - [emo-db.js](https://github.com/LegendaryEmoji/emo-db/blob/main/emo-db.js)  
Line - [#267](https://github.com/LegendaryEmoji/emo-db/blob/main/emo-db.js#L267)