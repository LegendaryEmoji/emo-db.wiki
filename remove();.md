**Remove Element From An Property (Array)**

#### Parameters
Key - String  
Element - String

#### Response
Value - Boolean

#### JSDOC Comment
```js
/**
 * Remove Element From An Property (Array)
 * @param {string} Key 
 * @param {string} Element 
 * @returns {boolean}
 */
```
#### Code
```js
if (!Key || typeof Key != "string") throw new Error("Missing Key Or Type Is Not String!");
if (!Element) throw new Error("Missing Data To Remove!");

const Data = await Read();

if (!Data[Key]) throw new Error(`No Property With ${Key} Key Found In Database!`);
if (!Array.isArray(Data[Key])) throw new Error("Property Is Not An Array!");
if ((Data[Key]).indexOf(Element) == -1) throw new Error(`No Element Found In Array!`);

const Index = await (Data[Key]).indexOf(Element);

(Data[Key]).splice(Index, 1);

await Write(Data);

return true;
```

#### Source
File - [emo-db.js](https://github.com/LegendaryEmoji/emo-db/blob/main/emo-db.js)  
Line - [#226](https://github.com/LegendaryEmoji/emo-db/blob/main/emo-db.js#L226)