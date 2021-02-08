**Subtract Amount From Data  
IMPORTANT: IT WILL SET DATA VALUE TO AMOUNT IF UNABLE TO FIND DATA IN DATABASE**

#### Parameters
Key - String  
Amount - Number

#### Response
Value - Boolean

#### JSDOC Comment
```js
/**
 * Subtract Amount From Data  
 * IMPORTANT: IT WILL SET DATA VALUE TO AMOUNT IF UNABLE TO FIND DATA IN DATABASE
 * @param {string} Key 
 * @param {number} Amount
 * @returns {boolean} 
 */
```
#### Code
```js
return subtract(Key, Amount);
```

#### Source
File - [emo-db.js](https://github.com/LegendaryEmoji/emo-db/blob/main/emo-db.js)  
Line - [#191](https://github.com/LegendaryEmoji/emo-db/blob/main/emo-db.js#L191)