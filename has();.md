**Check If A Property Exists In Database.json File Or Not**

#### Parameters
Key - String

#### Response
Value - Boolean

#### JSDOC Comment
```js
/**
 * Check If A Property Exists In Database.json File Or Not
 * @param {string} Key
 * @returns {boolean} 
 */
```
#### Code
```js
if (!Key || typeof Key != "string") throw new Error("Missing Key Or Type Is Not String");

const Data = await Read();

return Data[Key] ? true : false;
```

#### Source
File - [emo-db.js](https://github.com/LegendaryEmoji/emo-db/blob/main/emo-db.js)  
Line - [#107](https://github.com/LegendaryEmoji/emo-db/blob/main/emo-db.js#L107)