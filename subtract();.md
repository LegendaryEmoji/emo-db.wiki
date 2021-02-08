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
if (!Key || typeof Key != "string") throw new Error("Missing Key Or Type Is Not String!");
if (!Amount || isNaN(Amount)) throw new Error("Missing Amount Or Invalid Amount!");

Amount = parseInt(Amount);

const Data = await Read();

if (Data[Key] && parseInt(Data[Key]) == "NaN") throw new Error("Unable To Subtract From Property!");

if (Data[Key]) {
    Data[Key] = parseInt(Data[Key]) - Amount;
} else {
    Data[Key] = -Amount;
};

await Write(Data);

return true;
```

#### Source
File - [emo-db.js](https://github.com/LegendaryEmoji/emo-db/blob/main/emo-db.js)  
Line - [#162](https://github.com/LegendaryEmoji/emo-db/blob/main/emo-db.js#L162)