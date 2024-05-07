This page refers to the SonarScanner for .NET, formerly known as SonarScanner for MSBuild (or S4MSB). You can read more about how to install and use it in the [SonarQube](https://docs.sonarsource.com/sonarqube/latest/analyzing-source-code/scanners/sonarscanner-for-dotnet) or [SonarCloud documentation](https://docs.sonarsource.com/sonarcloud/advanced-setup/ci-based-analysis/sonarscanner-for-net/) about the SonarScanner for .NET.

### Analyzer references

* The SonarScanner for .NET adds the SonarAnalyzer.CSharp and SonarAnalyzer.VB analyzers on the fly during the build, even if they are not specifically referenced in the .NET project. The set of rules to execute is determined by the project type and quality profile defined on the server.
* All third-party analyzers referenced by the .NET project (for example, via NuGet package references) will be executed as part of the build. Issues from those analyzers will be uploaded to [SonarQube](https://docs.sonarsource.com/sonarqube/latest/analyzing-source-code/importing-external-issues/external-analyzer-reports/) or [SonarCloud](https://docs.sonarsource.com/sonarcloud/enriching/external-analyzer-reports/). You can configure the third-party rules as you normally would using a [rule set](https://learn.microsoft.com/en-us/visualstudio/code-quality/using-rule-sets-to-group-code-analysis-rules?view=vs-2019) or [EditorConfig file](https://learn.microsoft.com/en-us/visualstudio/ide/create-portable-custom-editor-options?view=vs-2022). \
\
During the build, SonarScanner for .NET will merge your custom rule set with a rule set generated from the quality profile. In the event of a conflict, the settings in the generated rule set take precedence.

## Differences between analysis of main projects and test projects

The Sonarscanner for .NET analyzes main projects differently from test projects.

* Main projects implement new functionalities; an example would be a project for production or tooling.
* Test projects test functionalities implemented by main projects and are typically using a test framework.

#### Analysis of main projects

* Analysis rules will be run against main projects unless the rule or project is explicitly excluded. Raised issues raised will be uploaded to SonarQube or SonarCloud.
* Only the rules related to main project code will be executed.
* The metrics for commercial versions of [SonarQube](https://docs.sonarsource.com/sonarqube/latest/user-guide/metric-definitions/) or private [SonarCloud](https://docs.sonarsource.com/sonarcloud/digging-deeper/metric-definitions/) projects are calculated.
* Lines of Code (LOC) limits for commercial versions of [SonarQube](https://docs.sonarsource.com/sonarqube/latest/instance-administration/monitoring/lines-of-code/) or private [SonarCloud](https://docs.sonarsource.com/sonarcloud/managing-your-subscription/lines-of-code/) projects are calculated.
* Syntax colorization and symbol highlighting are supported for both main projects and test projects.

#### Analysis of test projects

* Analysis rules will be run against test projects unless the rule or project is explicitly excluded. Raised issues raised will be uploaded to SonarQube or SonarCloud.
* Only the rules related to test code will be executed on test projects. Likewise, rules that are explicitly excluded will not be executed.
* Test projects do not count towards the Lines of Code ("LOC") limit for commercial versions of SonarQube or private SonarCloud projects.
* Metrics and copy/paste detection data are not calculated for test projects. 
* Syntax colorization and symbol highlighting are supported for both main projects and test projects.

#### Analysis of excluded test projects

* Analysis rules are not run against excluded test projects, no issues will be reported to SonarQube or SonarCloud. This is the case even if the test project references third-party NuGet analyzer packages; those analyzers will not be executed.
* In SonarQube 9.9+ and on SonarCloud, all test projects can be excluded from analysis by adding the `/d:sonar.dotnet.excludeTestProjects=true` SonarScanner for .NET parameter in the command line.
* In versions 8.8 and older, all test projects are excluded from analysis on SonarQube.

#### Analysis of projects excluded with `<SonarQubeExclude>true</SonarQubeExclude>`

* Any project can be excluded from analysis using `<SonarQubeExclude>true</SonarQubeExclude>` in a project file.
* No rule diagnostics, metrics, syntax colorization, or symbol highlighting will be calculated during the analysis. Excluding these can help to reduce the time it takes to run an analysis.

## Explicit project categorization
It is possible to explicitly mark a project as being a test project by setting the MSBuild property `SonarQubeTestProject` to `true` or `false` e.g.

```
<PropertyGroup>
  <SonarQubeTestProject>false</SonarQubeTestProject>
</PropertyGroup>
```
Setting this property takes precedence over the default project categorization behavior.

## Implicit project categorization
SonarScanner for .NET decides whether a project contains main code or test code by looking at data in the project file. Categorization is assigned at the project level. In other words, all of the code within a project is considered _as main code or test code_; it is not possible to treat some of the code within the same project _as main code and other code as test code_.

The SonarScanner for .NET will treat the project as containing test code if any of the following are true:
* The project file contains the `MSTest ProjectTypeGuid`:`3AC096D0-A1C2-E12C-1390-A8335801FDAB`.
* The project file contains the MSTest GUID (`{3AC096D0-A1C2-E12C-1390-A8335801FDAB}`) in the `ProjectTypeGuid` property.
* The project file contains the legacy Service GUID (`{82A7F48D-3B50-4B1E-B82E-3ADA8210C358}`) which is added by the Test Explorer to mark a project as containing tests.
* The project file contains the `ProjectCapability TestContainer` for [SDK-style MSBuild projects](https://learn.microsoft.com/en-us/dotnet/core/project-sdk/overview#project-files). Note: this property can be set indirectly as a result of importing a NuGet package. See below for more information.
* The project file name matches the RegEx set in the deprecated property `sonar.msbuild.testProjectPattern`.
* The project references a known unit test-related assembly. The list of recognized assemblies is [here](https://github.com/SonarSource/sonar-scanner-msbuild/blob/master/src/SonarScanner.MSBuild.Tasks/IsTestByReference.cs#L35).

There are a few special project types for which MSBuild will create and build a temporary project (e.g. Microsoft Fakes, WPF) as part of the "main" build. The SonarScanner for .NET ignores such temporary projects. The "main" project will be categorized and treated as normal.

### Importing third-party unit test NuGet packages
A project can be classified as a test project because it references a third-party unit test NuGet package. Packages can add MSBuild targets into the build.

For example, if your project references e.g. XUnit as follows:
```
<PackageReference Include="xunit" Version="2.4.1" />
```
Then the XUnit package will add a target to the build containing the following property assignment:
```
  <ItemGroup>
    <ProjectCapability Include="TestContainer" />
  </ItemGroup>
```
This will cause your project to be classified as a test project, and the MSBuild output will contain a message like the following:

```
Sonar: (MyProject.csproj) project has the ProjectCapability 'TestContainer' -> test project
```

## Project categorization
SonarScanner for .NET writes information about the project categorization to the MSBuild output log. The information will appear in logs at `normal` verbosity or greater.

When building with `MSBuild.exe`, the default logging verbosity is `normal`. Therefore, the categorization messages will be logged automatically by default.

When building with `dotnet build`, the default logging verbosity is `minimal`. Therefore, you must increase the logging verbosity to see categorization messages; this is achieved, for example, by passing a `-v:n` argument to `dotnet build`. For reference, here is the Microsoft documentation on [.NET build options](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-build#options).

Please note that this log output was added to SonarScanner for .NET in [v4.7](https://github.com/SonarSource/sonar-scanner-msbuild/releases/tag/4.7.0.2295).


#### Examples
The following examples are taken from an analysis setup used in the [SonarLint for Visual Studio](https://github.com/sonarsource/sonarlint-visualstudio) repository:

```
...
SonarQubeCategoriseProject:
  Sonar: (Progress.csproj) Categorizing project as test or product code...
  Sonar: (Progress.csproj) Project categorized. SonarQubeTestProject=False
...

...
SonarQubeCategoriseProject:
  Sonar: (Progress.TestFramework.csproj) Categorizing project as test or product code...
  Sonar: (Progress.TestFramework.csproj) SonarQubeTestProject has been set explicitly to true
  Sonar: (Progress.TestFramework.csproj) Project categorized. SonarQubeTestProject=true
...

...
SonarQubeCategoriseProject:
  Sonar: (SonarQube.Client.Tests.csproj) Categorizing project as test or product code...
  Sonar: (SonarQube.Client.Tests.csproj) project is evaluated as a test project based on the project name
  Sonar: (SonarQube.Client.Tests.csproj) Project categorized. SonarQubeTestProject=True
...
```

Please note that when a file is categorized as a test, verbose mode will show similar logs in the END step. for more details, please check `sonar.verbose` in the list of [command line parameters](https://docs.sonarsource.com/sonarqube/latest/analyzing-source-code/scanners/sonarscanner-for-dotnet/#begin) for the BEGIN step.

```
DEBUG: 'foo/bar/baz/SomeClass.cs' generated metadata as test  with charset 'UTF-8'
DEBUG: 'foo\bar\baz\SomeClass.cs' indexed as test with language 'cs'
```


