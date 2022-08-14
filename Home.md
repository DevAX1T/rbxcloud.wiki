Welcome to the rbxcloud wiki! Services are intended to be as close to the native implementation as possible, but sometimes I must change a few things. Regardless, you can find many helpful topics here.

Some services, if a universe is involved, support `Service.RegisterUniverse()`, which will allow an operation to work for that universe.
Example:
```js
MessagingService.RegisterUniverse(123456789).PublishAsync('MyTopic', 'Hello World!');
```

## Helpful links
* [GitHub](https://github.com/DevAX1T/rbxcloud)
* [npm](https://npmjs.com/package/rbxcloud)