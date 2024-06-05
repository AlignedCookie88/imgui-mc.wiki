Create a class that implements `Renderable`:
```java
import imgui.ImGui;
import xyz.breadloaf.imguimc.interfaces.Renderable;
import xyz.breadloaf.imguimc.interfaces.Theme;
import xyz.breadloaf.imguimc.theme.ImGuiDarkTheme;

public class MyWindow implements Renderable {
    @Override
    public String getName() {
        return "My Window";
    }

    @Override
    public Theme getTheme() {
        return new ImGuiDarkTheme();
    }

    @Override
    public void render() {
        ImGui.begin(getName());
        ImGui.text("Hello, world!");
        ImGui.end();
    }
}

```

To start rendering:
```java
MyWindow window = new MyWindow();
Imguimc.pushRenderable(window);
```

And to stop:
```java
Imguimc.pullRenderable(window);
```

To stop during a render call:
```java
    @Override
    public void render() {
        // ...
        Imguimc.pullRenderableAfterRender(this);
        return; // The method will continue running without a return statement
        // ...
    }
```