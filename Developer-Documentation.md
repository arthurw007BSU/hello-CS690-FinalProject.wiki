How to replicate the developement environment for this project.

### SDKs and Tools
* Install .NET SDK version 8 for your OS environment from here:  [DotNet SDK Download Page](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)
* Install Git from the official GIT [GIT Resource page](https://git-scm.com/downloads)

### Clone the repository in your local
* Run the following command to clone it in your local
   * `git clone https://github.com/arthurw007BSU/hello-CS690-FinalProject.git`

### Testing
* Change Directory into the solutions folder.
   * `cd MaintenanceTracker`
* Run the test command
   * `dotnet test` If tests PASS, you have successfully installed the environment.

### Running
* From the project directory
   * `cd hello-CS690-FinalProject`
   * `cd MaintenanceTracker`
   * `dotnet run`

### Development
This is a protected repo so you will not be able to directly commit to the main branch.  
Follow these steps to add to this project.
1. Create a Branch
2. Create some code that makes this code better
3. Test your code locally and make sure the tests pass
4. Commit/push your branch
5. Create a pull request

### Making a Release
* From the solution directory:
   * `dotnet publish`
   * rm `tasks.json` and `expenses.json` files
   * `zip -r MaintenanceTracker.zip *` to create the zip file of the executables
* Create the new release in GitHub with an approprate version number and your notes