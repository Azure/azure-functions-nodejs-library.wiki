Follow these instructions to unofficially try out http stream support. We anticipate an official preview announcement in Spring of 2024.

## Prerequisites

- Version 4 of the Node.js programming model. Learn more about the differences between v3 and v4 in the [migration guide](https://learn.microsoft.com/azure/azure-functions/functions-node-upgrade-v4).
- If running in Azure, version 4.28 of the [Azure Functions runtime](https://learn.microsoft.com/azure/azure-functions/functions-versions) which finished rolling out in January 2024.
- If running locally, version 4.0.5530 of Azure Functions Core Tools, which was released in February 2024.

## Steps

1. Install the latest insiders build of the `@azure/functions` package using [these instructions](https://github.com/Azure/azure-functions-nodejs-library/wiki/Install-Insiders-Build). NOTE: Once we have the official preview announcement, this will no longer be required.
2. If you plan to stream large amounts of data, adjust the [app setting](https://learn.microsoft.com/azure/azure-functions/functions-app-settings#functions_request_body_size_limit) `FUNCTIONS_REQUEST_BODY_SIZE_LIMIT` in Azure or in your `local.settings.json` file. The default value is `104857600`, aka limiting your request to 100mb maximum.
2. Add the following code to your app. Any file included by your [main field](https://learn.microsoft.com/azure/azure-functions/functions-reference-node?tabs=javascript%2Cwindows%2Cazure-cli&pivots=nodejs-model-v4#registering-a-function) would technically work.

    ### TypeScript
    ```typescript
    import { app } from '@azure/functions';
    
    app.setup({ enableHttpStream: true });
    ```
    
    ### JavaScript
    ```javascript
    const { app } = require('@azure/functions');
    
    app.setup({ enableHttpStream: true });
    ```

3. That's it! The existing `HttpRequest` and `HttpResponse` types in programming model v4 already support many ways of handling the body, including as a stream. Use `request.body` to truly benefit from streams, but rest assured you can continue to use methods like `request.text()` which will always return the body as a string.

## Example code

This example function receives an http stream request and logs the progress:

```typescript
import { app, HttpRequest, HttpResponseInit, InvocationContext } from '@azure/functions';

export async function httpStreamWithProgress(
    request: HttpRequest,
    context: InvocationContext
): Promise<HttpResponseInit> {
    let bytesReceived = 0;
    const logIntervalMs = 500;
    let nextLogTime = Date.now();
    for await (const chunk of request.body) {
        if (Date.now() > nextLogTime) {
            nextLogTime = Date.now() + logIntervalMs;
            context.log(`Progress: ${convertToMb(bytesReceived)}mb`);
        }

        bytesReceived += chunk.length;
    }

    return { body: `Received ${convertToMb(bytesReceived)}mb` };
}

app.http('httpStreamWithProgress', {
    methods: ['GET', 'POST'],
    authLevel: 'anonymous',
    handler: httpStreamWithProgress,
});

function convertToMb(bytes: number) {
    return Math.round(bytes / 1024 / 1024);
}
```


## Known issues

The `request.params` object will be an empty object. The suggested workaround is to use a package like [path-to-regexp](https://www.npmjs.com/package/path-to-regexp) to parse the `request.url` property. Keep in mind that Azure Functions only supports [ASP.NET Core route templates](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/routing#route-templates) (i.e. `user/{name}`) when registering your function, so you will likely need to use a different syntax (i.e. `/user/:name`) when parsing the url. Here is example code using the suggested workaround:

```typescript
import { app, HttpRequest, HttpResponseInit, InvocationContext } from '@azure/functions';
import { match } from 'path-to-regexp';

export async function httpTrigger1(request: HttpRequest, context: InvocationContext): Promise<HttpResponseInit> {
    const parseRoute = match('/api/user/:name');
    const route = parseRoute(new URL(request.url).pathname);
    const params = route ? (route.params as Record<string, string>) : {};

    const name = params.name || 'world';

    return { body: `Hello, ${name}!` };
}

app.http('httpTrigger1', {
    methods: ['GET', 'POST'],
    route: 'user/{name}',
    authLevel: 'anonymous',
    handler: httpTrigger1,
});
```