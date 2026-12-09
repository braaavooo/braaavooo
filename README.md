# OS26 Liquid Glass theme for Windows 11 Taskbar Styler

Author: [WasiXGamer](https://github.com/wasixgamer)

This theme makes the Windows 11 taskbar look like an OS26-inspired "Liquid Glass" dock or taskbar. It features a glassy dock with Liquid Glass backgrounds for apps. It also tweaks the volume and brightness indicators, tray icons, application switcher, context menu, thumbnails, and snap layout for a cleaner look.

## Previews

### Clear MacDock
![Dock-Preview](screenshot-dock.png)

### Clear Taskbar
![Taskbar-Preview](screenshot-taskbar.png)

### Dark MacDock
![Dock-Dark-Preview](screenshot-dock-dark.png)

### Dark Taskbar
![Taskbar-Dark-Preview](screenshot-taskbar-dark.png)

## Other previews

### Volume/brightness indicator
![Indicator-Preview](indicator.png)

### Tray
![Tray-Preview](tray.png)

![Tray-Dark-Preview](tray-dark.png)

### Context menu
![Menu-Preview](menu.png)

### Thumbnail
![Thumbnail-Preview](thumbnail.png)

### Application switcher
![Selector-Preview](selector.png)

---

> [!NOTE]
> Do not use the [Taskbar height and icon size](https://windhawk.net/mods/taskbar-icon-size) mod with this theme!
> It will not work, and it will force the taskbar against the border of the screen.

## Taskbar thumbnail size configuration

The thumbnails look more appropriate with the [Taskbar Thumbnail Size](https://windhawk.net/mods/taskbar-thumbnail-size) mod. The following configuration is preferable:

```yaml
size: 180
useAbsoluteSize: 0
minWidth: 0
minHeight: 0
maxWidth: 0
maxHeight: 0
preserveAspectRatio: 0
```

## Taskbar Dock Animation configuration

The theme can be made to look better and more like macOS by using the [Taskbar Dock Animation](https://windhawk.net/mods/taskbar-dock-animation) mod. The following configuration is recommended:

```yaml
AnimationType: 0
MaxScale: 130
EffectRadius: 180
SpacingFactor: 80
BounceDelay: 500
FocusDuration: 150
MirrorForTopTaskbar: 0
DisableVerticalBounce: 0
TaskbarLabelsMode: 0
ExcludeSystemButtonsMode: 0
LerpSpeed: 60
DisableBounce: 1
```

### Preview
![Animation-Preview](dock-animation-preview.gif)

## Theme selection

The theme is integrated into the mod and can be selected directly from the mod's
settings:

* Open the Windows 11 Taskbar Styler mod in Windhawk.
* Go to the "Settings" tab.
* Select the theme and save the settings.

## Manual installation

The theme styles can also be imported manually. To do that, follow these steps:

* Open the Windows 11 Taskbar Styler mod in Windhawk.
* Go to the "Settings" tab and select "Textual mode".
* Copy the content below to the text box and click "Save settings".

## Clear variants

### Clear MacDock variant
![preview-dock](screenshot-dock-1.png)

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
  - IconBackground=<ImageBrush ImageSource="https://raw.githubusercontent.com/ramensoftware/windows-11-taskbar-styling-guide/refs/heads/main/Themes/OS26%20Liquid%20Glass/Assets/tahoeappbg.png" Stretch="UniformtoFill"/>
  - IconBorder= <LinearGradientBrush EndPoint="1,1" StartPoint="0,0"><GradientStop Color="#F5ffffff" Offset="0.0"/><GradientStop Color="#40ffffff" Offset="0.4"/><GradientStop Color="#20ffffff" Offset="0.6"/><GradientStop Color="#90ffffff" Offset="1.0"/></LinearGradientBrush>
  - // Builds where the tray is an item of the taskbar frame, with a horizontal taskbar. The frame stays at the taskbar's left edge and the repeater at the frame's top left corner there, since Explorer places the tray, its flyouts and the jump lists as if the repeater started there.
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - // Where TrayInFrame is set, the dock's distance from the screen's left edge.
  - DockOffset=max((containerGridWidth-DockRepeaterWidth-20)/2,0)
controlStyles:
  - target: Taskbar.TaskbarFrame > Grid#RootGrid@DockingStates
    styles:
      - Tag=horizontal
      - Tag@DockedLeft=vertical
      - Tag@DockedRight=vertical
      - Tag=>taskbarDock
  - target: Taskbar.TaskbarFrame
    styles:
      - Width={{taskbarDock==`vertical`?skip():`Auto`}}
      - MaxWidth={{$TrayInFrame?skip():containerGridWidth>0?containerGridWidth:`Infinity`}}
      - Grid.Column=1
      - Transitions:=<TransitionCollection><RepositionThemeTransition IsStaggeringEnabled="False"/></TransitionCollection>
      - Height={{taskbarDock==`vertical`?skip():80}}
      - MaxHeight=80
      - HorizontalAlignment={{$TrayInFrame?`Left`:`Center`}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+20:skip()}}
      - // Makes room for the dock background, since the item offset below isn't part of the repeater's width.
  - target: Grid#IconPanel > Image#Icon, Taskbar.TaskListLabeledButtonPanel#IconPanel > Image#Icon
    styles:
      - Height=24
      - Width=24
      - Margin=-1,0,0,0
  - target: Taskbar.TaskListButtonPanel
    styles:
      - Width=55
      - Height=70
  - target: Grid#IconPanel, Taskbar.TaskListLabeledButtonPanel
    styles:
      - Width=55
      - Height=70
  - target: Taskbar.TaskListButton > Grid#IconPanel, Taskbar.TaskListButton > Taskbar.TaskListLabeledButtonPanel#IconPanel
    styles:
      - ColumnDefinitions:=<ColumnDefinitionCollection><ColumnDefinition Width="*"/><ColumnDefinition Width="0"/></ColumnDefinitionCollection>
  - target: SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, ComposerTaskbarUX.SystemComposerEntryButton > Grid > * > Grid#RootPanel
    styles:
      - Width=55
      - Height=70
themeResourceVariables:
  - MediumTaskbarButtonExtent=55
  - SmallTaskbarButtonExtent=55
```
</details>
