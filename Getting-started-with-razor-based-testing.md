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
