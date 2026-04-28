# Node.js Functions Planning – 2026 of Year

Our roadmap is an open and plan for the next 6-12 months. We continuously tune the plan based on feedback and we will provide more detail in each of our monthly milestones. We do our best to estimate timelines, but in return we ask for patience and understanding as the timelines can often change during execution of a feature. We plan to cut a new roadmap roughly annually and archive the old roadmap for historical purposes.

This will help drive transparency and keep stakeholders informed of progress.  

Please share any feedback or let us know if any of the Node items need adjustment.

---

## 📌 Key Features & Deliverables

### P0 – High Priority

- [ ] **MCP Apps and MCP Resource Trigger**  
  - 📅 Target: Q1 2026 (March)  
    - [x] Announce public preview 🎉  https://github.com/Azure-Samples/remote-mcp-functions-typescript
    - [x] Announce GA  

- [ ] **Blob SDK Binding**  
  - 📅 Target: Q1 2026 (February)  
    - [x] Announce GA 🎉  https://github.com/Azure-Samples/azure-functions-blob-sdk-bindings-nodejs/

- [ ] **ServiceBus Binding with Partial Batch Failures**   - ServiceBusQueue Trigger 
  - 📅 Target: Q1 2026 (February)  
    - [x] Announce GA 🎉  https://github.com/Azure-Samples/azure-functions-servicebus-sdk-bindings-nodejs/
    - [Partial Failure Handling](https://techcommunity.microsoft.com/blog/appsonazureblog/take-control-of-every-message-partial-failure-handling-for-service-bus-triggers-/4504893)

- [ ] **ServiceBus Binding with Partial Batch Failures** - ServiceBusTopic Trigger 
  - 📅 Target: Q1 2026 (February)  
    - [] Announce GA 🎉  https://github.com/Azure-Samples/azure-functions-servicebus-sdk-bindings-nodejs/
    - Sample

- [ ] **Connectors Support for NodeJs**  Azure Functions Connectors let customers react to events from Microsoft 365/SaaS apps with secure, managed OAuth typed triggers/actions while keeping true serverless scale-to-zero.  
  - 📅 Preview Target: Q2 2026 (June)  
    - [ ] Preview Annoucement and Samples
  - 📅 GA Target: Q2 2026 (August)  
     - [ ] GA 

- [ ] **Node 24 GA Language Support – Linux**     [**DELAYED**]
  - 📅 Target: ~~Q1 2026 (January)~~ Q2 2026 (May) **DELAYED**
  - Subtasks:  
    - [x] Add support in the worker  
    - [x] Add support for Linux in Azure  
    - [x] Add Node 24 as an option in tooling (VS Code, portal, core tools, az cli)  
    - [x] Announce public preview 🎉  
    - [x] Roll out LTS version of Node.js  
    - [x] Ensure existing performance optimizations and platform image caching available in all regions.  
    - [ ] Remote Build with Node Functions Apps - Oryx
    - [ ] Announce GA  

- [ ] **Node 24 Language Support – Windows**   [**DELAYED**]
  - 📅 Target: ~~Q1 2026 (January)~~ Q2 2026 (May)
  - Notes: Dependency on Infra which is slower with deployment than linux
  - Subtasks:  
    - [x] Add support in the worker  
    - [x] Add support for Windows in Azure  
    - [x] Add Node 24 as an option in tooling (VS Code, portal, core tools, az cli)  
    - [x] Announce public preview 🎉  
    - [x] Roll out LTS version of Node.js  
    - [x] Ensure existing performance optimizations and platform image caching available in all regions.  
    - [ ] Remote Build with Node Functions Apps - Oryx
    - [ ] Announce GA  

- [ ] **Node 26 Preview Language Support – Linux**  
  - 📅 Target: Q4 2026 (October)  
  - Subtasks:  
    - [ ] Add support in the worker  
    - [ ] Add support for Linux in Azure  
    - [ ] Add Node 24 as an option in tooling (VS Code, portal, core tools, az cli)  
    - [ ] Announce public preview 🎉  
    - [ ] Roll out LTS version of Node.js  
    - [ ] Ensure existing performance optimizations and platform image caching available in all regions.  
    - [ ] Remote Build with Node Functions Apps - Oryx
    - [ ] Announce GA  

- [ ] **Node 26 Preview Language Support – Windows**  
  - 📅 Target: Q4 2026 (October)  
  - Notes: Dependency on Infra which is slower with deployment than linux
  - Subtasks:  
    - [ ] Add support in the worker  
    - [ ] Add support for Windows in Azure  
    - [ ] Add Node 24 as an option in tooling (VS Code, portal, core tools, az cli)  
    - [ ] Announce public preview 🎉  
    - [ ] Roll out LTS version of Node.js  
    - [ ] Ensure existing performance optimizations and platform image caching available in all regions.  
    - [ ] Remote Build with Node Functions Apps - Oryx
    - [ ] Announce GA  


---

### P1 – Medium / Lower Priority

- [ ] **EventHub SDK Binding**  
  - 📅 Target: Q4 2026 (December)  

- [ ] **CosmosDB SDK Binding**  
  - 📅 Target: Q4 2026 (December)  

- [ ] **ExpressJS Support**  
  - 📅 Target: Q4 2026 (December)  
