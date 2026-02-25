# Task Manager: Development Documentation

This document is about how to replicate the development environment for this project.

# Setup

## SDKs & Tools

* Install .NET SDK Version 9 from [Microsoft's official page](https://dotnet.microsoft.com/en-us/download/dotnet/9.0)
* Install Git from the official [Git Page](https://git-scm.com/install/) or through packages in your Linux distribution

## Clone the repository in your local

Run the following command to clone it in your local:

```bash
git clone git@github.com:coldicefisher/CS690-FinalProject2.git
```

OR via https:

```bash
git clone https://github.com/coldicefisher/CS690-FinalProject2.git
```

## Running

Go inside the cloned root directory:

```bash
# Change into the project directory 
cd TaskManager

dotnet run
```

# Development

## Contributing

The repository is protected so you cannot directly commit to the main branch. Please follow the steps to contribute to the project:

* Create a branch
* Do your changes
* Test locally and make sure they pass
* Commit/push your branch
* Create a pull request

## Testing

Navigate to the solution directory. 

Use the following command to run tests:

```bash
dotnet test
```

You may also run tests in the *TaskManager.Tests* directory.

Use the following command to run tests with test coverage information:

```bash
cd TaskManager.Tests
dotnet test /p:CollectCoverage=true /p:CoverletOutputFormat=cobertura
```

You should see an output similar to:

```bash
Restore complete (0.4s)
  TaskManager succeeded (0.1s) → /home/******/Documents/Ball State/Software Engineering/final_project/project3/CS690-FinalProject3/TaskManager/bin/Debug/net9.0/TaskManager.dll
  TaskManager.Tests succeeded (0.1s) → bin/Debug/net9.0/TaskManager.Tests.dll
[xUnit.net 00:00:00.00] xUnit.net VSTest Adapter v2.8.2+699d445a1a (64-bit .NET 9.0.4)
[xUnit.net 00:00:00.04]   Discovering: TaskManager.Tests
[xUnit.net 00:00:00.06]   Discovered:  TaskManager.Tests
[xUnit.net 00:00:00.06]   Starting:    TaskManager.Tests
[xUnit.net 00:00:00.15]   Finished:    TaskManager.Tests
  TaskManager.Tests                                                                       GenerateCoverageResult (0.8s)

+-------------+--------+--------+--------+
| Module      | Line   | Branch | Method |
+-------------+--------+--------+--------+
| TaskManager | 37.19% | 30.18% | 70%    |
+-------------+--------+--------+--------+

+---------+--------+--------+--------+
|         | Line   | Branch | Method |
+---------+--------+--------+--------+
| Total   | 37.19% | 30.18% | 70%    |
+---------+--------+--------+--------+
| Average | 37.19% | 30.18% | 70%    |
+---------+--------+--------+--------+
  TaskManager.Tests test succeeded (0.8s)

Test summary: total: 25, failed: 0, succeeded: 25, skipped: 0, duration: 0.6s
Build succeeded in 1.9s
```

## Making a release

Inside the solution (cloned root) directory:

```bash
dotnet publish
```
Change into the release directory:

```bash
# IF you are in the TaskManager directory
cd bin/Release/net9.0

# IF you are not. cd into the cloned root directory and...
cd TaskManager/bin/Release/net9.0
```

Zip the files using:

```bash
zip -r TaskManager.zip * 
```

This will create the zip file of the executables.

Finally, create a new release in GitHub with the appropriate version number and notes.

# Release

Version: 1.0.0
Author: Jamey Harris
Framework: .NET 9
Libraries:

* Spectre.Console


# Technology Stack

Runtime: .NET 9
Language: C#
UI: Spectre.Console
Data Storage: Local JSON
Architecture: Layered
