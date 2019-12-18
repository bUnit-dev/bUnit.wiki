Testing Blazor components is **_not_** the same as testing a regular class. It basically boils down to that Blazor components are not instantiated directly by you, using the `new` keyword, they are instead rendered, and their output is not directly available.

The following sections will describe how to render a component during testing and how to access the result of the rendering for verification purposes.

_So before you start, take a few minutes to read the rest of this page and hit the ground running._

# Creating a new Blazor test project

To create a project for testing you Blazor components, first install the [Razor Components Testing Project Template](https://www.nuget.org/packages/Razor.Components.Testing.Library.Template/) from NuGet, using this command:

```
dotnet new --install Razor.Components.Testing.Library.Template::1.0.0-beta-2
```

Then to create a new project, use the following command:

```
dotnet new razortest -o MyComponentTests
```

# Basics of Blazor component testing

To test a component, you have to first render it with parameters, cascading values, and services passed into it. Then, you need access to the component's instance and the markup it has produced, so you can inspect both.

This library allows you to render components through the `ITestContext` type in C#-based tests or through the `IRazorTestContext` in Razor-based tests.

The result of a rendering is either a `IRenderedComponent<TComponent>`, where `TComponent` is the type of the rendered component, or a `IRenderedFragment`, when the type of component is unknown or the rendered content is just markup.

In your tests, you use `IRenderedComponent` or `IRenderedFragment` to access and inspect the rendered markup and query it using CSS selectors. If you have an `IRenderedComponent<TComponent>`, you can also access the component's instance and inspect that, and even trigger re-renders, with new parameters if needed.

In the following sections we will look at how this is done. Keep reading, you are almost ready to write your first test.

## Rendering in C#-based tests with `ITestContext`

In C#-based tests, an `ITestContext` is available as the `ComponentTestFixture` abstract base class, which implements the interface. The method to render a component is this:

```csharp
IRenderedComponent<TComponent> RenderComponent<TComponent>(params ComponentParameter[] parameters)
```

- `TComponent` is the type of component.
- `ComponentParameter[] parameters` represents a parameters that will be passed to the component during render.
- `IRenderedComponent<TComponent>` is the representation of the rendered component. Accessing the rendered component and its output is covered below in the [Working with rendered components and fragments](#working-with-rendered-components-and-fragments) section below.

For example:

```csharp
public class ComponentTest : ComponentTestFixture // implements the ITestContext interface
{
  [Fact]
  public void Test1()
  {
    // Renders a MyComponent component and assigns the result to
    // a cut variable. CUT is short for Component Under Test.
    IRenderedComponent<MyComponent> cut = RenderComponent<MyComponent>();
  }
}
```

To learn more about rendering components in C#-based tests, including _passing parameters_ to the component being rendered, see the [C#-based testing](https://github.com/egil/razor-components-testing-library/wiki/C%23-based-testing) page.

## Rendering in Razor-based tests with `IRazorTestContext`

The `IRazorTestContext` inherits from the `ITestContext` type, and exposes four extra methods for getting the component under test and any fragments defined inside the `<Fixture>` component, these are:

```csharp
// Gets (and renders) the markup/component defined in the
// <Fixture><ComponentUnderTest>...<ComponentUnderTest/><Fixture/> element.
IRenderedFragment GetComponentUnderTest()

// Gets (and renders) the component of type TComponent defined in the
// <Fixture><ComponentUnderTest>...<ComponentUnderTest/><Fixture/> element.
IRenderedComponent<TComponent> GetComponentUnderTest<TComponent>()

// Gets (and renders) the markup/component defined in the
// <Fixture><Fragment id="some id">...<Fragment/><Fixture/> element.
IRenderedFragment GetFragment(string? id = null)

// Gets (and renders) the component of type TComponent defined in the
// <Fixture><Fragment id="some id">...<Fragment/><Fixture/> element.
IRenderedComponent<TComponent> GetFragment<TComponent>(string? id = null)
```

- If an `id` is not provided to the `GetFragment` method, the first declared `<Fragment>` is returned.
- For the non-generic overloads, the return type is `IRenderedFragment`, which `IRenderedComponent<TComponent>` derives from. A `IRenderedFragment` does not allow you to re-render or provide a rendered component with new parameters, whereas the `IRenderedComponent<TComponent>` does. This is covered in more detail in the [Working with rendered components and fragments](#working-with-rendered-components-and-fragments) section below.

For example:

```csharp
<Fixture Test="Test1">
  <ComponentUnderTest>
    <MyComponent />
  </ComponentUnderTest>
  <Fragment id="first">
    <h1>First Fragment</h1>
  </Fragment>
  <Fragment id="second">
    <MyOtherComponent />
  </Fragment>
</Fixture>
@code {
  void Test1(IRazorTestContext context)
  {
    // Renders a MyComponent component and assigns the result to
    // a cut variable. CUT is short for Component Under Test.
    IRenderedComponent<MyComponent> cut = context.GetComponentUnderTest<MyComponent>();

    // Renders the markup in the "first" fragment by calling GetFragment without an id.
    IRenderedFragment firstFragment = context.GetFragment();

    // Renders the markup in the "first" fragment by calling GetFragment with an id.
    IRenderedFragment alsoFirstFragment = context.GetFragment("first");

    // Both first fragments refers to the same instance.
    Assert.Equal(firstFragment, alsoFirstFragment);

    // Renders a MyOtherComponent component defined in the second fragment.
    IRenderedComponent<MyOtherComponent> myOtherComponent = context.GetFragment<MyOtherComponent>("second");
  }
}
```

To learn more about rendering components in Razor-based tests, including more details on the `<Fixture>` component, see the [Razor-based testing](https://github.com/egil/razor-components-testing-library/wiki/Razor-based-testing) page.

## Working with rendered components and fragments

## Semantic HTML markup comparison
