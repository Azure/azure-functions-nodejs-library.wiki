# Azure Functions Node.js Roadmap 2023-2024

Our roadmap is an open and honest plan for the next 6-12 months. We continuously tune the plan based on feedback and we will provide more detail in each of our monthly milestones. We do our best to estimate timelines, but in return we ask for patience and understanding as the timelines can often change during execution of a feature. We plan to cut a new roadmap roughly annually and archive the old roadmap for historical purposes. 

Legend of annotations:

| Mark          | Description      |
| ------------- | ---------------- |
| bullet        | work not started |
| check mark    | work completed   |
| :runner:      | on-going work    |
| :muscle:      | stretch goal     |

NOTE: Stretch goals are features unlikely to make the "public preview" phase within a larger theme and/or features unlikely to happen within 6-12 months.

## Themes for 2023-2024

- Node 20 [#654](https://github.com/Azure/azure-functions-nodejs-worker/issues/654)
- GA the [new programming model](https://aka.ms/azFuncNodeV4)
- Hook support [#7](https://github.com/Azure/azure-functions-nodejs-library/issues/7)
- Stream support

## Node 20

We're targeting GA for March 2024, which is admittedly later than we'd like. The primary delay is the rollout of performance optimizations that we consider required for a GA-quality experience.

- [x] Add support in the worker
- [x] Add support for Windows in Azure
- [x] Add support for Linux in Azure
- [x] Add Node 20 as an option in tooling (VS Code, portal, core tools, az cli)
- [x] [Announce public preview](https://twitter.com/AzureFunctions/status/1702404087889662097) 🎉
- [x] Roll out LTS version of Node.js
- [ ] :runner: Ensure existing performance optimizations also apply for Node 20 apps in Azure
- [ ] Announce GA

## New programming model

We announced GA! 🎉 Read more in our [blog post](https://techcommunity.microsoft.com/t5/apps-on-azure-blog/azure-functions-node-js-v4-programming-model-is-generally/ba-p/3929217).

## Hook support

- [x] Add hook support to programming model v4. Released in [v4.1.0](https://github.com/Azure/azure-functions-nodejs-library/releases/tag/v4.1.0)
- [x] Document hook support. See [here](https://learn.microsoft.com/azure/azure-functions/functions-reference-node?tabs=javascript%2Cwindows%2Cazure-cli&pivots=nodejs-model-v4#hooks)

## Stream support

We estimate public preview for HTTP streams in February or March of 2024.

- [ ] Stream support for non-HTTP triggers [#99](https://github.com/Azure/azure-functions-nodejs-library/issues/99)
    - Based on [.NET Isolated #1081](https://github.com/Azure/azure-functions-dotnet-worker/issues/1081)
- [ ] Stream support for HTTP triggers [#97](https://github.com/Azure/azure-functions-nodejs-library/issues/97)
    - Based on [.NET Isolated #1387](https://github.com/Azure/azure-functions-dotnet-worker/issues/1387)