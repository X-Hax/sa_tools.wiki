If you're interesting in modifying or upgrading SA Tools from source code, this is the page for you.

## Cloning SA Tools
- First, you'll need [Visual Studio 2017](https://visualstudio.microsoft.com/vs/). Earlier versions won't work, since the codebase takes advantage of newer C# features.

- After Visual Studio is installed, clone the repository by using the "Clone or download" button on the repo home page.

- When the clone is complete, open Visual Studio. In the menu toolbar, use "File->Project/Solution". In the dialog box that opens, navigate to the folder containing the repository, and select the "SA Tools.sln" file to open the solution.

- You'll need to disable Load Lock exception handling, otherwise you won't be able to run the codebase from the IDE. In the menu toolbar, select "Debug->Windows->Exception Settings". A docked window at the bottom of the screen should appear. Expand the "Managed Debugging Assistants" entry, then scroll down until you see "Loader Lock". Ensure that "Loader Lock" is unchecked. NOTE: Sometimes Visual Studio will un-do this on you. If you get a loader lock exception when trying to debug in the editor, you'll need to repeat this step.

## Building SA Tools
- To build, go to the menu-toolbar and select "Build->Build Solution". Wait a moment, then check the Output window to see if the build has succeeded or not. If it has, you're ready to go.