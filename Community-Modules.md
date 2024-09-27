Community Modules in vscode can be enabled with the following steps:

1. Download the CommunityModules.jar and CommunityModules-deps.jar from the [CommunityModules release page](https://github.com/tlaplus/CommunityModules/releases).  Be sure to save these jars to a path that vscode has access to (otherwise it fails silently).
2. Download the [prerelease version](https://github.com/tlaplus/tlaplus/releases/download/v1.8.0/tla2tools.jar) of tla2tools.jar from [the release page](https://github.com/tlaplus/tlaplus/releases).  Other releases have some issues similar to whats described [here](https://groups.google.com/g/tlaplus/c/_GFxSldUWr8?pli=1).
3. In vscode, go to the [settings editor](https://code.visualstudio.com/docs/getstarted/settings) and from there go to Extensions->TLA+. In the **Tlaplus › Java: Options** field, add: -cp /path/to/jars/CommunityModules.jar:/path/to/jars/CommunityModules-deps.jar:/path/to/jars/tla2tools.jar
<img width="730" alt="Screen Shot 2022-05-05 at 1 22 47 PM" src="https://user-images.githubusercontent.com/639889/167019651-8a05b379-eef5-46bc-ac78-a2807a6873e1.png">

4. You can additionally specify your java path here if you have multiple versions of java installed.  **You must have a java version greater then 9 otherwise you will get other errors**.
5.  Run check model to verify that everything loads properly.  You should be now able to use CommunityModules in your spec!

Source: https://github.com/tlaplus/vscode-tlaplus/issues/249
