## Introduction
DataStore handling is very simple; I made it as close to the native implementation as possible.

**RbxCloud will have issues reading data that stores any `Infinity` value (also known as `math.huge` in Luau).**

## DataStoreService
First, begin by configuring OpenCloud
```js
require('dotenv').config();
const { DataStoreService, OpenCloud } = require('rbxcloud');

// Additionally, you can get some objects from DataStoreService:
const { DataStoreSetOptions, DataStoreIncrementOptions } = DataStoreService
OpenCloud.Configure({
    DataStoreService: process.env.Cloud_DataStoreService, // Unless set DataStoreService.RegisterAPIKey('API-KEY'), all DataStoreService calls will use this key by default
    UniverseID: 3264572693 //UniverseId
});

// Currently, the only thing DataStoreService has is `GetDataStore` and `Objects`. Objects should be returned by your intellisense.

const CoinsStore = DataStoreService.GetDataStore('coins');

// Return the amount of coins that DevAX1T has
CoinsStore.GetAsync(125196014).then(([coins, keyInfo]) => {
   console.log(`DevAX1T has ${coins} coins!`);
}).catch((err) => {
   console.log(err);
});

// Give DevAX1T 10 more coins
CoinsStore.IncrementAsync(125196014, 10).then(([newAmount, keyInfo]) => {
   console.log(`DevAX1T now has ${coins} coins!`);
});

// Set DevAX1T's coins to 500
CoinsStore.SetAsync(125196014, 500).then((entryVersion) => {
   console.log(entryVersion);
   console.log('DevAX1T now has 500 coins!');
});

// If DevAX1T's coins are below 10,000, give him 500 more!
CoinsStore.UpdateAsync(125196014, function(data, keyInfo) {
   if (data < 10000) {
      data += 500;
   }
   return data;
});

// Now remove DevAX1T's coins!
CoinsStore.RemoveAsync(125196014).then((oldData) => {
   console.log(`DevAX1T's coins were removed! Previously, he had ${oldData} coins!`);
});

// Since RemoveAsync also calls GetAsync, we can use RemoveAsync without returning a value:
CoinsStore.RemoveAsync(125196014, true).then(() => {
   console.log('DevAX1T has no more coins!!!');
});
```
As of `1.1.0`, ways to list DataStores for an experience and entries within a DataStore is not yet added.

