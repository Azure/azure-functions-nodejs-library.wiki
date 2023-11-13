1. Verify the [end-to-end tests](https://azfunc.visualstudio.com/Azure%20Functions/_build?definitionId=247) have passed after all changes have been merged. These are run nightly, so manually queue a test run if you merged a change the same day you plan to release.
2. Update the package version if necessary, based on [semver rules](https://semver.org/). Run the following command: `npm run updateVersion -- --version <insert version>`
3. Run the [build pipeline](https://azfunc.visualstudio.com/Azure%20Functions/_build?definitionId=145) with "IsPrerelease" unchecked. Wait for the build to finish before moving to the next step.
4. Run the [release pipeline](https://azfunc.visualstudio.com/Azure%20Functions/_build?definitionId=147). The only thing you should have to change is to uncheck "Dry Run", but verify the tag is correct and open the "Resources" section to make sure it's using the build you just ran.
5. Install the package you just released and sanity test that it worked.
6. Publish a [GitHub release](https://github.com/Azure/azure-functions-nodejs-library/releases)
