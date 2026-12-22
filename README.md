[![build-test](https://github.com/benday-inc/deploy-ef-core-migration/actions/workflows/test.yml/badge.svg)](https://github.com/benday-inc/deploy-ef-core-migration/actions/workflows/test.yml)

# Deploy Entity Framework Core Migrations from a DLL

Written by Benjamin Day  
Pluralsight Author | Microsoft MVP  
https://www.benday.com  
https://www.benday.com/honest-cheetah  
info@benday.com  
YouTube: https://www.youtube.com/@_benday  

*Got ideas for GitHub Actions you'd like to see? Found a bug? Let us know by submitting an issue https://github.com/benday-inc/deploy-ef-core-migration/issues. Want to contribute? Submit a pull request.*

This action helps you to deploy Entity Framework (EF Core) migrations from a DLL instead of from the source code.  This is helpful when you are deploying pre-compiled code during a release workflow.  

### How to use this

In order to use this action, it's probably helpful to show you some sample code.  Let's say that you have a solution like the one below.  There's an MVC project (Benday.Demo123.WebUi) and a class library project (Benday.Demo123.Api).  The Migrations are in the Benday.Demo123.API project.  NOTE: When the application runs, the startup assembly is going to be the web project (Benday.Demo123.WebUi).  In this sample code, the DbContext class that governs the migrations is `MyDbContext`.

![A .NET Core solution with EF Core migrations](solution-explorer.png)

If you're going to distribute this application in compiled form, you'd go to the command line and run `dotnet build` followed by `dotnet publish -o build-output`.  The `dotnet publish` command publishes the compiled code and all of it's dependencies to a directory.  The `-o build-output` argument specifies the location to publish to -- in this case, a directory called `build-output`.  After running `dotnet publish` you'll have a directory with contents that look something like the image below.  

![Compiled DLLs for a .NET Core solution](build-output.png)

This action assumes that you have already configured the connection string for the EF Core migration code.  Figuring out how EF Core migrations are going to choose a connection string can sometimes be a little unpredictable.  In order to make your life easier, I'd highly recommend [adding an implementation of IDesignTimeDbContextFactory to your project](https://www.benday.com/2017/12/19/ef-core-2-0-migrations-without-hard-coded-connection-strings/).

## What's new in v3

- Action now runs on **Node 24** (was Node 20). Self-hosted runners must have Node 24 available; GitHub-hosted runners are unaffected.
- Modernized dependencies: `@actions/core` 2.x, `jest` 30, `prettier` 3, `eslint` 9 (flat config), `@typescript-eslint` 8.
- 0 npm vulnerabilities.

**Migration:** consumers should switch from `uses: benday-inc/deploy-ef-core-migration@v2` to `@v3`.

## Usage

To deploy entity framework migrations:  
```yaml
- name: deploy entity framework core migrations
  uses: benday-inc/deploy-ef-core-migration@v3
  with:
    path_to_directory: '${{ github.workspace }}/build-output'
    migrations_dll: 'Benday.Demo123.Api.dll'
    migrations_namespace: 'Benday.Demo123.Api'
    startup_dll: 'Benday.Demo123.WebUi.dll'
    dbcontext_class_name: 'MyDbContext'
```

----
## Action Spec:

### Environment variables
- None

### Inputs
- `path_to_directory` - path to directory that contains the compiled code and its dependencies (HINT: the output from `dotnet publish`)
- `migrations_dll` - filename of the DLL that contains your migrations
- `migrations_namespace` - .NET namespace for the DbContext class
- `startup_dll` - filename of the DLL that is the startup DLL for this published application
- `dbcontext_class_name` - Class name for the DbContext that controls the migrations to deploy

### Outputs
- None

## Other GitHub Actions from Benjamin Day Consulting

- [set-property-value-in-appsettings](https://github.com/benday-inc/set-property-value-in-appsettings): set a property value in a JSON file
- [edit-dbconnstr-in-appsettings](https://github.com/benday-inc/edit-dbconnstr-in-appsettings): set a connection string in appsettings.json
- [download-latest-artifact](https://github.com/benday-inc/download-latest-artifact): download the latest artifact from another workflow
- [download-artifact](https://github.com/benday-inc/download-artifact): download an artifact from a specific workflow run
