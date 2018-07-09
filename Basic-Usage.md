**Request - Response**
```js
const client = new GRPCClient(PROTO_FILE_PATH, {
    maxConnections : 5,
    packageName    : 'Hello',
    serviceName    : 'Greeting',
    url            : 'localhost:50001',
    prefix         : 'RPC'
});

const { RPC_Hi, RPC_ReadStream, RPC_WriteStream, RPC_BothStream } = client;

const response = await RPC_Hi({msg: 'Hey Bot!'})
```

**Request - Response(stream)**
```js
const response = await RPC_ReadStream({msg: 'Hey Bot!'})
response.on('data', data => {
    console.log('msg from server:', data)
})
response.on('end', () => {
    console.log('Response stream ends')
})
```

**Request(stream) - Response**
```js
const writer = await RPC_WriteStream({msg: 'Hey Bot!'}, (err, result) => {
    console.log('Response from server:', result);
});

writer.write({msg});
writer.end();
```

**Request(stream) - Response(stream)**
```js
const stream = await RPC_BothStream({msg: 'Hey Bot!'});

stream.on('data', data => {
    console.log('msg from server:', data)
})
stream.on('end', () => {
    console.log('Response stream ends')
})

stream.write({msg});
stream.end();
```