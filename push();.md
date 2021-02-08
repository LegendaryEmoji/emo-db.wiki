**Push Element(s) To An Property (Array)**

#### Parameters
Key - String  
Element - Any  
PushElementsFromArray - Boolean (Default: true)

#### Response
Value - Boolean

#### JSDOC Comment
```js
/**
 * Push Element(s) To An Property (Array)
 * @param {string} Key 
 * @param {string|object|array|boolean|any} Element 
 * @param {boolean} PushElementsFromArray
 * @returns {boolean}
 */
```
#### Code
```js
if (!Key || typeof Key != "string") throw new Error("Missing Key Or Type Is Not String!");
if (!Element) throw new Error("Missing Data To Push!");

const Data = await Read();

if (!Data[Key]) throw new Error(`No Property With ${Key} Key Found In Database!`);
if (!Array.isArray(Data[Key])) throw new Error("Property Is Not An Array!");

Array.isArray(Element) && PushElementsFromArray == true ? (Data[Key]).push(...Element) : (Data[Key]).push(Element);

await Write(Data);

return true;
```

#### Source
File - [emo-db.js](https://github.com/LegendaryEmoji/emo-db/blob/main/emo-db.js)  
Line - [#203](https://github.com/LegendaryEmoji/emo-db/blob/main/emo-db.js#L203)