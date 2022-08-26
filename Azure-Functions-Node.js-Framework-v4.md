v4 of the Node.js Framework for Azure Functions is an exciting new release with many long-awaited features! 🎉🚀 It is currently in the "internal testing" phase, meaning we are getting feedback from our internal partners before doing an official "public preview". That being said, anyone (including non-internal folks) is welcome to try it out and give feedback, but expect some rough edges and breaking changes.

# Prerequisites

- Node.js v18+
- TypeScript v4+

# Setup

1. Clone this repository: https://github.com/ejizba/func-nodejs-prototype
1. Add a `local.settings.json` file with the following contents:

    ```json
    {
        "IsEncrypted": false,
        "Values": {
            "FUNCTIONS_WORKER_RUNTIME": "node",
            "AzureWebJobsFeatureFlags": "EnableWorkerIndexing",
            "AzureWebJobsStorage": "",
            "storage_APPSETTING": "",
            "cosmosDB_APPSETTING": "",
            "serviceBus_APPSETTING": "",
            "eventHub_APPSETTING": ""
        }
    }
    ```

1. Run `npm install`
1. Run `npm start`
1. Voila ✨ you have a running function app!

## A few notes about the sample repository:
1. It is referencing the following preview npm packages. If you want to create your own test app, make sure to reference these in your package.json:
    - `"@azure/functions": "4.0.0-alpha.1"`: The main npm package that supports the new framework
    - `"func-cli-nodejs-v4": "4.0.4764"`: A preview build of the func cli that contains support for the new framework on the worker/host side of things
1. By default, only a simple http and timer trigger are enabled. To enable many more functions, you can change the `main` field in "package.json" to `dist/src/functions/*.js`. You will have to add connection strings to appropriate azure resources as necessary in your `local.settings.json`
1. The following features are not yet supported:
    - Anything in Azure. This can only be run locally until v4.12.0 of the Azure Functions Host rolls out
    - Anything regarding creating from a template

# Changes from v3

## NPM package

For the first time, the ["@azure/functions" npm package](https://www.npmjs.com/package/@azure/functions) will contain the primary source code that backs the Node.js Framework for Azure Functions. Previously, that code shipped directly in Azure and the package only had the TypeScript types. Moving forward both JavaScript and TypeScript users will need to include this package in their app.

_**Action Item**_: Make sure the `@azure/functions` package is listed in the `dependencies` section (not `devDependencies`) of your `package.json` file.

## App entry point

The new framework lets you structure your code however you want. However, this means you need to define a primary entry point so that we know what file to use. You may also specify multiple entry points by using a glob pattern. Common entry points for TypeScript may be `dist/src/index.js` or `dist/src/functions/*.js` and for JavaScript may be `src/index.js` or `src/functions/*.js`.

_**Action Item**_: Make sure you have defined a `main` field in your `package.json` file

## Define function in code

Say goodbye 👋 to "function.json" files! All of the config that you were previously specifying in a "function.json" file will be defined directly in your TypeScript or JavaScript files. In addition, many properties no longer need to be explicitly specified.

<table>
<tr>
<th> Old </th>
<th> New </th>
</tr>
<tr/>
<tr>
<td>

```javascript
module.exports = async function (context, req) {
  context.log('HTTP function processed a request');

  const name = req.query.name
    || req.body
    || 'world';

  context.res = {
    body: `Hello, ${name}!`
  };
};
```

</td>
<td>

```javascript
const { app } = require("@azure/functions");

app.http('helloWorld1', {
  methods: ['GET', 'POST'],
  handler: async (context, request) => {
    context.log('Http function processed request');

    const name = request.query.get('name') 
      || await request.text() 
      || 'world';

    return { body: `Hello, ${name}!` };
  }
});
```

</td>
</td>
</tr>
<tr/>
<tr>
<td>

```json
{
  "bindings": [
    {
      "authLevel": "anonymous",
      "type": "httpTrigger",
      "direction": "in",
      "name": "req",
      "methods": [
        "get",
        "post"
      ]
    },
    {
      "type": "http",
      "direction": "out",
      "name": "res"
    }
  ]
}
```

</td>
<td>

✨ _Nothing_ ✨

</td>
</tr>
</table>

## Simplified context, inputs, and outputs

The context object has been simplified to reduce duplication and make it easier to write unit tests. We have also streamlined the primary input and output so that they will always be the argument and return value of your function. If you are interested in how to work with secondary inputs/outputs in the new programming model, see (_doc that still needs to be written_);

### Getting the primary input, aka trigger

<table>
<tr>
<th> Old </th>
<th> New </th>
</tr>
<tr/>
<tr>
<td>

```javascript
async function helloWorld1(context, request) {
  const option1 = request;
  const option2 = context.req;
  const option3 = context.bindings.req;
```

</td>
<td>

```javascript
async function helloWorld1(context, request) {
  const onlyOption = request;
```

</td>
</tr>
</table>

### Setting the primary output

<table>
<tr>
<th> Old </th>
<th> New </th>
</tr>
<tr/>
<tr>
<td>

```javascript
// Option 1
context.res = {
  body: `Hello, ${name}!`
};
// Option 2, but you can't use this with any async code
context.done(null, {
  body: `Hello, ${name}!`
});
// Option 3
context.res.send(`Hello, ${name}!`);
// Option 4, if "name" in "function.json" is "res"
context.bindings.res = {
  body: `Hello, ${name}!`
}
// Option 5, if "name" in "function.json" is "$return"
return {
  body: `Hello, ${name}!`
};
```

</td>
<td>

```javascript
// Only option
return { 
  body: `Hello, ${name}!` 
};
```

</td>
</tr>
</table>

### Create a test context

<table>
<tr>
<th> Old </th>
<th> New </th>
</tr>
<tr/>
<tr>
<td>

Not possible 😮

</td>
<td>

```javascript
const testInvocationContext = new InvocationContext({
  functionName: 'testFunctionName',
  invocationId: 'testInvocationId',
  logHandler: (_level, ...args) => console.log(...args)
});
```

</td>
</tr>
</table>

## New HTTP types

We have adjusted our http request and response types to be similar to the [fetch standard](https://fetch.spec.whatwg.org/) supported by most browser environments. We are currently leveraging the [undici npm package](https://www.npmjs.com/package/undici) for part of that support, which is the same package [currently being integrated](https://nodejs.org/blog/announcements/v18-release-announce/#fetch-experimental) into Node.js core for v18. Once support for the fetch api is marked stable in Node.js core, we will likely switch from the standalone `undici` package to core Node.js support with minimal changes necessary.

_Example docs coming soon..._
