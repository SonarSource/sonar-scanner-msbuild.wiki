### No coverage shown for .NET Core reports

Problem: code coverage is correctly configured for a .NET Core project, the scanner finds and processes the coverage reports, but no coverage information is shown in SonarQube/SonarCloud.

#### Possible causes:
*  [VSTest issue 800: Code coverage requires DebugType full](https://github.com/Microsoft/vstest/issues/800). Check that the `DebugType` property is set to `Full` in the project file.