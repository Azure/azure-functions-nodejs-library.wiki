# Azure Functions Node.js Roadmap 2024-2025

Our roadmap is an open and honest plan for the next 6-12 months. We continuously tune the plan based on feedback and we will provide more detail in each of our monthly milestones. We do our best to estimate timelines, but in return we ask for patience and understanding as the timelines can often change during execution of a feature. We plan to cut a new roadmap roughly annually and archive the old roadmap for historical purposes. 

Legend of annotations:

| Mark          | Description      |
| ------------- | ---------------- |
| bullet        | work not started |
| check mark    | work completed   |
| :runner:      | on-going work    |
| :muscle:      | stretch goal     |

NOTE: Stretch goals are features unlikely to make the "public preview" phase within a larger theme and/or features unlikely to happen within 6-12 months.

## Themes for 2024-2025

- Node 22 [#252](https://github.com/Azure/azure-functions-nodejs-library/issues/252)
- Streams
- Logging
- SDK types

## Node 22

We're targeting preview between August and September of 2024. We're targeting GA between November 2024 and February 2025. We'll narrow these dates down as we get closer.

- [x] Add support in the worker
- [ ] Add support for Windows in Azure
- [ ] Add support for Linux in Azure
- [ ] Add Node 22 as an option in tooling (VS Code, portal, core tools, az cli)
- [ ] Announce public preview
- [ ] Roll out LTS version of Node.js
- [ ] Ensure existing performance optimizations also apply for Node 22 apps in Azure
- [ ] Announce GA

## Streams

We estimate GA for HTTP streams in May of 2024.

- [ ] :runner: HTTP streams [#97](https://github.com/Azure/azure-functions-nodejs-library/issues/97).
  - [x] We announced preview! 🎉 Learn more in our [blog post](https://aka.ms/AzFuncNodeHttpStreams)
  - [ ] :runner: GA support
- [ ] :runner: Blob streams [#99](https://github.com/Azure/azure-functions-nodejs-library/issues/99)

## Logging

- [ ] :runner: Open Telemetry [#245](https://github.com/Azure/azure-functions-nodejs-library/issues/245)
- [ ] Agent-based monitoring for App Insights [worker#523](https://github.com/Azure/azure-functions-nodejs-worker/issues/523)
- [ ] Show worker logs in App Insights [host#9360](https://github.com/Azure/azure-functions-host/issues/9360)

## SDK Types

We'll add more details about this soon