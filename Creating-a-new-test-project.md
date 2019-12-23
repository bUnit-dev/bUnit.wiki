To create a project for testing you Blazor components, first install the [Razor Components Testing Project Template](https://www.nuget.org/packages/Razor.Components.Testing.Library.Template/) from NuGet, using this command:

```
dotnet new --install Razor.Components.Testing.Library.Template::1.0.0-beta-3
```

Then to create a new project, use the following command:

```
dotnet new razortest -o <NAME OF PROJECT>
```

where `-o <NAME OF PROJECT>` is used to name the test project.

## Creating a new Blazor test project manually

If you do not want to use the Blazor test project template, you can create an empty class library and the modify the `.csproj` to match the following:

```xml
<Project Sdk="Microsoft.NET.Sdk.Razor">

  <PropertyGroup>
    <TargetFramework>netcoreapp3.1</TargetFramework>
    <RazorLangVersion>3.0</RazorLangVersion>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.AspNetCore.Components" Version="3.1.0" />
    <PackageReference Include="Microsoft.AspNetCore.Components.Web" Version="3.1.0" />
    <PackageReference Include="Razor.Components.Testing.Library" Version="1.0.0-beta-3" />
    <PackageReference Include="Microsoft.NET.Test.Sdk" Version="16.4.0" />
    <PackageReference Include="xunit" Version="2.4.1" />
    <PackageReference Include="xunit.runner.visualstudio" Version="2.4.1">
      <PrivateAssets>all</PrivateAssets>
      <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
    </PackageReference>
  </ItemGroup>

</Project>
```

## Projects structure and tips and tricks
