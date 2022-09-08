In [v4 of the Azure Functions Node.js Framework](https://github.com/Azure/azure-functions-nodejs-library/wiki/Azure-Functions-Node.js-Framework-v4), a function handler has one required trigger input and one optional return output. However, you can define multiple secondary inputs and outputs, as described here.

# Secondary output binding

Secondary output bindings are somewhat common and almost every binding type is supported. Follow these steps:

First, you must configure the output:
```typescript
const queueOutput = output.storageQueue({
    queueName: 'helloworldqueue',
    connection: 'storage_APPSETTING'
});
```

Second, when registering the function, you must pass the output config to the function options:
```typescript
app.http('helloWorldWithExtraOutput', {
    ...
    extraOutputs: [queueOutput],
    ...
});
```

Lastly, inside the function handler, you can set the value of the output on the `context.extraOutputs` object:
```typescript
context.extraOutputs.set(queueOutput, <output value>);
```

## Full output example

Here is a full example that is triggered by an http request and sends the name to a secondary queue output.

```typescript
import { app, HttpRequest, HttpResponse, InvocationContext, output } from "@azure/functions";

const queueOutput = output.storageQueue({
    queueName: 'helloworldqueue',
    connection: 'storage_APPSETTING'
});

async function helloWorldWithExtraOutput(context: InvocationContext, request: HttpRequest): Promise<HttpResponse> {
    context.log(`Http function processed request for url "${request.url}"`);

    const name = request.query.get('name') || await request.text() || 'world';

    context.extraOutputs.set(queueOutput, { name });

    return { body: `Hello, ${name}!` };
}

app.http('helloWorldWithExtraOutput', {
    authLevel: "anonymous",
    methods: ['GET', 'POST'],
    extraOutputs: [queueOutput],
    handler: helloWorldWithExtraOutput
});

```

# Secondary input binding

Secondary input bindings are not very common and only a limited set of binding types are supported. Usually the trigger is the only input to a function. If a secondary input _is_ specified, it is likely you will want to leverage a [binding expression](https://docs.microsoft.com/azure/azure-functions/functions-bindings-expressions-patterns) to dynamically choose some part of the binding config (like the blob path). Here is a full example that copies a secondary blob input to a secondary blob output, triggered by a queue message that contains the name of the blob to copy.

```typescript
const blobInput = input.storageBlob({
    connection: 'storage_APPSETTING',
    path: 'helloworld/{queueTrigger}'
});

const blobOutput = output.storageBlob({
    connection: 'storage_APPSETTING',
    path: 'helloworld/{queueTrigger}-copy'
});

export async function copyBlob1(context: InvocationContext, queueItem: unknown): Promise<void> {
    context.log('Storage queue function processed work item:', queueItem);

    const blobInputValue = context.extraInputs.get(blobInput);
    context.extraOutputs.set(blobOutput, blobInputValue);
}

app.storageQueue('copyBlob1', {
    queueName: 'copyblobqueue',
    connection: 'storage_APPSETTING',
    extraInputs: [blobInput],
    extraOutputs: [blobOutput],
    handler: copyBlob1
});
```
