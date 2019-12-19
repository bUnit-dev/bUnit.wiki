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
