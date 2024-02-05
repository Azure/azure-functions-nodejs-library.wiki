If you would like to install an insiders version of the `@azure/functions` npm package, follow these steps:

1. View the latest build in Azure Pipelines [here](https://azfunc.visualstudio.com/Azure%20Functions/_build/latest?definitionId=145&branchName=v4.x)
2. Select "1 published"

    <img width="1004" alt="1 published" src="https://github.com/Azure/azure-functions-nodejs-library/assets/11282622/3cc45380-2d21-4b65-8118-0bf32eac663d">

3. Select "Download artifacts". NOTE: The button with the three dots might not be displayed until you hover your mouse over it

    <img width="591" alt="download artifacts" src="https://github.com/Azure/azure-functions-nodejs-library/assets/11282622/05dd71df-8ffd-4b25-90ae-1279087797f0">

4. Unzip the downloaded file "drop.zip" and you should see a tgz file with a name like "azure-functions-4.2.0-alpha.20240131.1.tgz"
5. From the root folder of your project, run `npm install <path to tgz file>`