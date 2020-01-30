# More Get Methods
``Saratoga`` also have additional get methods for your convenience. Pretty much the method name explains what the method will return, but for a quick tip, methods that starts with `getAll` will return multiple entries, while methods that starts with `get` only will return a single entry.

## Ship Getters
> Ship getters are methods from `Saratoga#ships`
```js
const { Saratoga } = require('saratoga');

const client = new Saratoga();

client.ships.getAllByClass(shipClass);
client.ships.getAllByNationality(nationality);
client.ships.getAllByHullType(hullType);
client.ships.getAllByRarity(rarity);
client.ships.getById(id);
client.ships.getByEnglishName(name);
client.ships.getByChineseName(name);
client.ships.getByJapaneseName(name);
client.ships.getByKoreanName(name);
```

## Equipment Getters
> Equipment getters are methods from `Saratoga#equipments`
```js
const { Saratoga } = require('saratoga');

const client = new Saratoga();

client.equipments.getAllByCategory(category);
client.equipments.getAllByNationality(nationality);
client.equipments.getByEnglishName(name);
client.equipments.getByChineseName(name);
client.equipments.getByJapaneseName(name);
client.equipments.getByKoreanName(name);