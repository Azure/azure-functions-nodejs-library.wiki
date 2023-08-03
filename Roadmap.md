# Azure Functions Node.js Roadmap 2023

Our roadmap is an open and honest plan for the next 6-12 months. We continuously tune the plan based on feedback and we will provide more detail in each of our monthly milestones. We do our best to estimate timelines, but in return we ask for patience and understanding as the timelines can often change during execution of a feature. We plan to cut a new roadmap roughly annually and archive the old roadmap for historical purposes. 

Legend of annotations:

| Mark          | Description      |
| ------------- | ---------------- |
| bullet        | work not started |
| check mark    | work completed   |
| :runner:      | on-going work    |
| :muscle:      | stretch goal     |

NOTE: Stretch goals are features unlikely to make the "public preview" phase within a larger theme and/or features unlikely to happen within 6-12 months.

## Themes for 2023

- Node 20 [#654](https://github.com/Azure/azure-functions-nodejs-worker/issues/654)
- GA the [new programming model](https://aka.ms/azFuncNodeV4)
- Hook support [#7](https://github.com/Azure/azure-functions-nodejs-library/issues/7)
- Stream support
- Durable Functions

## Node 20

We are roughly targeting preview for August 2023 and GA for November 2023.

- [x] Add support in the worker
- [ ] :runner: Add support for Windows in Azure
- [ ] :runner: Add support for Linux in Azure
- [ ] Add Node 20 as an option in tooling (VS Code, portal, core tools, az cli)
- [ ] Announce public preview
- [ ] Ensure existing performance optimizations also apply for Node 18 apps in Azure
- [ ] Roll out LTS version of Node.js
- [ ] Announce GA

## New programming model

We plan to announce GA in August at the very earliest, but could easily be September or October.

See [this query](https://github.com/Azure/azure-functions-nodejs-library/issues?q=is%3Aissue+is%3Aopen+label%3A%22GA+blocker%22) to track GA work items.

## Hook support

See [this query](https://github.com/Azure/azure-functions-nodejs-library/issues?q=is%3Aopen+is%3Aissue+label%3Ahooks).

## Stream support

We've heard the feedback and we know this is a high priority, but at the same time this is a big item and we realistically don't think we'll be able to release anything within the timeline of this roadmap. For now, we plan to get the ball rolling and work on some prototypes.

- [ ] Prototype stream support for non-HTTP triggers [#99](https://github.com/Azure/azure-functions-nodejs-library/issues/99)
    - Based on [.NET Isolated #1081](https://github.com/Azure/azure-functions-dotnet-worker/issues/1081)
- [ ] Prototype stream support for HTTP triggers [#97](https://github.com/Azure/azure-functions-nodejs-library/issues/97)
    - Based on [.NET Isolated #1387](https://github.com/Azure/azure-functions-dotnet-worker/issues/1387)

## Durable Functions

This section is a work in progress