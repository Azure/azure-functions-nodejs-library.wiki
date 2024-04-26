# Azure Functions Node.js Roadmap 2022-2023

Our roadmap is an open and honest plan for the next 6-12 months. We continuously tune the plan based on feedback and we will provide more detail in each of our monthly milestones. We do our best to estimate timelines, but in return we ask for patience and understanding as the timelines can often change during execution of a feature. This is our first roadmap in this format, but in the future we plan to cut a new roadmap roughly annually and archive the old roadmap for historical purposes. 

Legend of annotations:

| Mark          | Description      |
| ------------- | ---------------- |
| bullet        | work not started |
| check mark    | work completed   |
| :runner:      | on-going work    |
| :muscle:      | stretch goal     |

NOTE: Stretch goals are features unlikely to make the "public preview" phase within a larger theme and/or features unlikely to happen within 6-12 months.

## Themes for 2022

- Node 18 [#522](https://github.com/Azure/azure-functions-nodejs-worker/issues/522)
- New programming model [#480](https://github.com/Azure/azure-functions-nodejs-worker/issues/480)
- Distributed tracing
- Durable Functions

## Node 18

The following list is somewhat simplified as there are additional processes and requirements only tracked internally.

- [x] Add support in the worker
- [x] Add support for Windows in Azure
- [x] Add support for Linux in Azure
- [x] Add Node 18 as an option in tooling (VS Code, portal, core tools, az cli)
- [x] [Announce public preview](https://azure.microsoft.com/updates/public-preview-nodejs-18-in-azure-functions/) 🎉
- [x] Ensure existing performance optimizations also apply for Node 18 apps in Azure
- [x] Roll out LTS version of Node.js
- [x] [Announce GA](https://azure.microsoft.com/updates/generally-available-azure-functions-support-for-nodejs-18/) 🎉

## New programming model

We announced public preview! 🎉 Learn more here: https://aka.ms/AzFuncNodeV4

### Design & Engineering

- [x] Expose a core api from the worker so that apps and npm packages can contribute programming model features (e.g. registering hooks & functions) [#567](https://github.com/Azure/azure-functions-nodejs-worker/issues/567)
- [x] Establish a new pattern of shipping the programming model in an npm package instead of directly in Azure. We plan to ship both the old and new programming models in this manner. [#568](https://github.com/Azure/azure-functions-nodejs-worker/issues/568)
- [x] Prototype the main options for the new programming model
- [x] Narrow down the programming model options to just one prototype through feedback and user studies

### Implementation
- [x] Add entrypoint for app-level code [#537](https://github.com/Azure/azure-functions-nodejs-worker/issues/537)
- [x] Allow registering functions through code instead of "function.json" files [#569](https://github.com/Azure/azure-functions-nodejs-worker/issues/569)
- [x] Implement new programming model based on [prototype](https://github.com/ejizba/func-nodejs-prototype) mentioned above [#480](https://github.com/Azure/azure-functions-nodejs-worker/issues/480)
- [x] Support http, timer, and majority of azure resource triggers
- [x] Support durable triggers
- [x] Include long-standing breaking change feature requests from the backlog
    - [x] Simplify and remove duplication on the `context` object [#204](https://github.com/Azure/azure-functions-nodejs-worker/issues/204)
    - [x] Handle all falsy values appropriately [#388](https://github.com/Azure/azure-functions-nodejs-worker/issues/388)
    - [x] Consistently handle binary data [#294](https://github.com/Azure/azure-functions-nodejs-worker/issues/294)
    - [x] :muscle: Consistently case headers [#274](https://github.com/Azure/azure-functions-nodejs-worker/issues/274)
- [ ] :muscle: Design and document unit testing best practices [#120](https://github.com/Azure/azure-functions-nodejs-worker/issues/120)

### Tooling

These apply to core tools, VS Code, the Portal, and in rare cases the az cli.

- [x] Create new templates, aiming for parity with the old programming model
- [x] Support creating a new project
- [x] Add information messages to encourage users to try the new model
- [x] Support creating a new function

## Distributed Tracing

This theme is a collaboraton with the app insights team and is subject to their priorities and timelines. With that caveat in mind, we estimate this will work will wrap up in late 2022 or early 2023.

- [x] Expose invocation hooks [#522](https://github.com/Azure/azure-functions-nodejs-worker/issues/522)
- [x] Leverage invocation hooks in the appinsights package to reduce the amount of boilerplate code required in a user's app [v2.4.2](https://github.com/microsoft/ApplicationInsights-node.js/releases/tag/2.4.2)
- [ ] :muscle: Leverage the updated appinsights package/agent to allow users to benefit from app insights with _zero_ boilerplate code required [#523](https://github.com/Azure/azure-functions-nodejs-worker/issues/523)

## Durable Functions

- [x] Adopt a linear-time orchestrator replay algorithm for dramatic performance improvements [durable#305](https://github.com/Azure/azure-functions-durable-js/pull/305)
- [x] Allow orchestrators to have timers longer than 6 days [durable#325](https://github.com/Azure/azure-functions-durable-js/issues/325)
- [x] Support fire-and-forget `SignalEntity` API [durable#327](https://github.com/Azure/azure-functions-durable-js/issues/327)
- [ ] Support mutual exclusion for Entities [durable#326](https://github.com/Azure/azure-functions-durable-js/issues/326)
- [ ] Support starting new orchestrations within Entities [durable#330](https://github.com/Azure/azure-functions-durable-js/issues/330)
- [ ] Support starting a new orchestration from within orchestrators [durable#328](https://github.com/Azure/azure-functions-durable-js/issues/328)
- [ ] :muscle: Support having a `handle` field for the `RetryOptions` object [durable#329](https://github.com/Azure/azure-functions-durable-js/issues/329)
- [ ] :muscle: Implement class-based entities [durable#331](https://github.com/Azure/azure-functions-durable-js/issues/331)