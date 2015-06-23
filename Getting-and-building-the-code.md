## Prerequisites
In order to work with the code base, you'll first need to install the following.

* **Visual Studio 2015** - Install the latest [RC of Visual Studio 2015](https://www.visualstudio.com/) and then install [NuGet 3.0 RC2](https://nuget.codeplex.com/releases/view/615507)

* **SQL Server Compact 3.5 SP2** - [Runtime x86/x64](https://www.microsoft.com/en-us/download/details.aspx?id=5783)

## Clone the repository
Using your favorite [git](http://git-scm.com/) client, clone the repository.

``` Batchfile
git clone https://github.com/ErikEJ/EntityFramework.SqlServerCompact.git
```

## Build in Visual Studio
You should be able to open and build the solution in Visual Studio now.

### Run tests

Tests are written using [xUnit.net 2.0](https://github.com/xunit/xunit), and can be run using your favorite runner. I recommend either the built-in Visual Studio test runner or [TestDriven.Net](http://www.testdriven.net/).
