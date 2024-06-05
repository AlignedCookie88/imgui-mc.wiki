To create a screen with ImGui windows simply extend `ImGuiScreen` and override `initImGui()`:
```java
import imgui.ImGui;
import net.minecraft.network.chat.Component;
import xyz.breadloaf.imguimc.screen.ImGuiScreen;
import xyz.breadloaf.imguimc.screen.ImGuiWindow;
import xyz.breadloaf.imguimc.theme.ImGuiDarkTheme;

import java.util.List;

public class MyScreen extends ImGuiScreen {
    protected MyScreen() {
        super(/*title:*/ Component.literal("My Screen"), /*closeWhenNoWindows:*/ true);
    }

    @Override
    protected List<ImGuiWindow> initImGui() {
        return List.of(
                new ImGuiWindow(
                        new ImGuiDarkTheme(), // Theme
                        Component.literal("My Window"), // Title
                        () -> {
                            // On render
                            ImGui.text("Hello, world!");
                        },
                        true // Can close
                )
        );
    }
}
```

Please note that you must always call super in `onClose()` and `init()` or ImGui will not be rendered.

***TIP:** ImGuiWindow implements Renderable so can be rendered with `Imguimc.pushRenderable()`!*