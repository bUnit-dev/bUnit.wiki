Testing Blazor components is **_not_** the same as testing a regular class. It basically boils down to that Blazor components are not instantiated directly by you, using the `new` keyword, they are instead rendered, and their output is not directly available.

The following sections will describe how to render a component during testing and how to access the result of the rendering for verification purposes.

_So before you start, take a few minutes to read the rest of this page and hit the ground running._

# Creating a new Blazor test project

To create a project for testing you Blazor components, first install the [Razor Components Testing Project Template](https://www.nuget.org/packages/Razor.Components.Testing.Library.Template/) from NuGet, using this command:

```
dotnet new --install Razor.Components.Testing.Library.Template::1.0.0-beta-3
```

Then to create a new project, use the following command:

```
dotnet new razortest -o MyComponentTests
```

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

# Basics of Blazor component testing

To test a component, you first have to render it with parameters, cascading values, and services passed into it. Then, you need access to the component's instance and the markup it has produced, so you can inspect and interact with both.

There are three different ways of doing this in the library:

1. **C# based tests**  
   With C# based tests, you write all your testing logic in C# files, i.e. like regular unit tests.
2. **Razor based tests _(EXPERIMENTAL FEATURE)_**  
   With Razor based tests, you write tests in `.razor` files, which allows you to declare, in Razor syntax, the component under test and other markup fragments you need. You still write your assertions via C# in the .razor file, inside `@code {...}` blocks.
3. **Snapshot tests _(EXPERIMENTAL FEATURE)_**  
   Snapshot tests are written in `.razor` files. A test contains a definition of an input markup/component and the expected output markup. The library will then automatically perform an semantic HTML comparison. Very little C# is needed in this, usually only to configure services.

In _Snapshot testing_, the rendering and verification is automatic.

For _C# based tests_ and _Razor based tests_, we have the following concepts to help us render our components and markup fragments:

- `ITestContext` for rendering using the RenderComponent method. The test context also allows you to configure services that should be available during rendering of components.
- `IRazorTestContext` extends `ITestContext` with methods for getting the declared components under test and any (markup) fragments in Razor based tests.

And the following concepts to help us access the rendered markup and component:

- `IRenderedFragment` is returned when a fragment is rendered. It has query methods (`Find` and `FindAll`) for querying the rendered markup using CSS selectors. It also provides access to the raw markup via the `GetMarkup` method and to a DOM tree representation of the rendered markup via the `GetNodes` method. The library also provides extension methods attached to `elements` in the DOM tree, that allow you to trigger attached Razor event handlers, e.g. an `@onclick` event handler on a `<button @onclick="...">`.

  _NOTE:_ The DOM tree implementation is provided by the [AngleSharp](https://anglesharp.github.io/) library, which provides a full HTML5 compatible implementation of DOM APIs. That means you can use all the DOM APIs you know from the browser to inspect the rendered nodes.

- `IRenderedComponent<TComponent>` extends `IRenderedFragment` with methods for rendering a component again with new parameters if needed, and a property for accessing the instance of the component.

The diagram below shows the four interfaces, their relationships to each other, and available methods.

![Test context and rendered fragment/component diagram](images/test-context-rendered-fragment-diagram.png)

This is the basics of how components and markup is rendered and afterword's accessed for verification and further inspection.

Now it is time to pick a testing style, the links below will take you to a getting guide of your choice:

- [C# based testing](https://github.com/egil/razor-components-testing-library/wiki/C%23-based-testing)
- [Razor based testing](https://github.com/egil/razor-components-testing-library/wiki/Razor-based-testing)
- [Snapshot testing](https://github.com/egil/razor-components-testing-library/wiki/Snapshot-testing)

If you are unsure, go with _C# based testing_, as it is more stable and resembles the structure of normal unit tests.

If you want a more Razor-native feel when declaring your tests, the _Razor based testing or Snapshot testing_ approach is worth a look. But be warned, the API is likely to change.
