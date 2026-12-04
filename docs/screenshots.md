# Screenshots

A tour of Paint.MAC's windows, taken on a MacBook Pro in dark mode. The license, update and About screenshots are
from release 0.2 (run as 0.1.1 so that it finds 0.2 as an update); the others are from a development build just
before 0.1, which looks the same. The sample pictures were
drawn for these screenshots. The commit labels in About are covered with a grey
bar; everything else is as the app shows it.

[First launch](#first-launch) · [Workspace](#workspace) · [Selections](#selections) · [Shapes](#shapes) · [Layer properties](#layer-properties) ·
[Menus](#menus) · [Adjustments](#adjustments) · [Effects](#effects) · [New image and resize](#new-image-and-resize) ·
[Colors](#colors) · [ShaderLab](#shaderlab) · [Settings](#settings) · [Keyboard shortcuts](#keyboard-shortcuts) ·
[Image properties](#image-properties) · [Updates](#updates) · [About](#about)

Back to the [README](../README.md) · [Technical overview](technical-overview.md)

## First launch

The first launch shows the freeware license before anything else; the workspace stays hidden until you answer.
**Accept** turns on once you've scrolled to the end of the text, and **Quit** (or Escape) closes Paint.MAC. You're
asked again only if the license terms change. The **Check for updates automatically** box below the text is off
unless you tick it.

![The license prompt on first launch](images/license-prompt.jpg)

## Workspace

One window holds every open image, with their thumbnails at the top right. The Tool Bar under the title shows the
current tool's options (here the Paintbrush), and the four floating panels sit in the corners of the canvas: Tools
top left, Colors bottom left, History top right and Layers bottom right. This image has seven layers; three are in
the **Landscape** group, **Sun glow** uses the Screen blend mode and **Vignette** uses Multiply.

![The Paint.MAC window with a layered image](images/main-window.jpg)

## Selections

The Magic Wand selected the red circle, then a ⌘-click added the blue square (Union). The Tool Bar has the five
selection modes, contiguous or global flood, the tolerance and whether to sample the layer or the whole image. The
status bar shows the selection's size, 660 × 380, and every selection step is in History.

![Magic Wand selection of two shapes](images/magic-wand.jpg)

## Shapes

Shapes stay editable until you commit them: drag the handles to resize, change the options in the Tool Bar, then
press Return or click outside. There are 20 shapes, drawn as an outline, filled, or both.

<table>
  <tr>
    <td width="62%"><img src="images/shapes-tool.jpg" alt="A star shape with its handles"><br><sub>A 5-point star with its handles</sub></td>
    <td width="38%"><img src="images/shapes-menu.jpg" alt="The shape menu"><br><sub>The shape menu</sub></td>
  </tr>
</table>

## Layer properties

Layers › Layer Properties (F4) sets the name, visibility, blend mode and opacity, previewed
on the canvas as you change them. Opacity runs from 0 to 255, as in Paint.NET.

![Layer Properties with the Screen blend mode](images/layer-properties.jpg)

## Menus

Paint.NET's menus, with ⌘ for Ctrl. Adjustments has all 13; Effects has the 48 effects in nine submenus, ShaderLab,
and a Plugins submenu for your own shader effects.

<table>
  <tr>
    <td width="50%"><img src="images/menu-adjustments.jpg" alt="Adjustments menu"><br><sub>Adjustments</sub></td>
    <td width="50%"><img src="images/menu-effects.jpg" alt="Effects menu with the Blurs submenu"><br><sub>Effects › Blurs</sub></td>
  </tr>
</table>

## AI Assist

Commands on Apple's on-device models, in their own menu: selections of the subject, background, people, faces,
animals, text, shapes, documents, barcodes and objects, Live Text and translation, photo fixes such as Scan Document,
layer commands such as Remove Background and Remove Object, and Apple Intelligence commands such as Describe an Edit.
Paint.MAC uploads nothing. Optional third-party models are kept apart in Downloaded Models; each row shows its model
and download size, and nothing downloads until you accept the model's licence.

<table>
  <tr>
    <td width="37%"><img src="images/menu-ai-assist.jpg" alt="The AI Assist menu with its Select submenu open"><br><sub>AI Assist › Select</sub></td>
    <td width="63%"><img src="images/menu-ai-assist-models.jpg" alt="AI Assist › Downloaded Models, each row showing its model and download size"><br><sub>AI Assist › Downloaded Models</sub></td>
  </tr>
  <tr>
    <td><img src="images/model-download-prompt.jpg" alt="The licence and no-warranty prompt shown before a model downloads"><br><sub>The licence prompt before a model downloads</sub></td>
    <td><img src="images/describe-edit.jpg" alt="Describe an Edit listing three planned edits for approval"><br><sub>Describe an Edit</sub></td>
  </tr>
  <tr>
    <td colspan="2"><img src="images/select-subject.jpg" alt="Select Subject around the subject of a photo"><br><sub>Select Subject</sub></td>
  </tr>
</table>

## Adjustments

Every adjustment opens a dialog over the canvas and previews live on the image. Curves edits the luminosity or each
RGB channel with draggable points; Hue / Saturation shifts hue, saturation and lightness, each with its own reset
button.

<table>
  <tr>
    <td width="50%"><img src="images/adjust-curves.jpg" alt="Curves"><br><sub>Curves with an S-curve</sub></td>
    <td width="50%"><img src="images/adjust-hue-saturation.jpg" alt="Hue / Saturation"><br><sub>Hue / Saturation</sub></td>
  </tr>
</table>

## Effects

Effect dialogs are generated from each effect's controls (sliders, angles, check boxes, choices and colours). Each opens in its own window you can move anywhere, and its Preview checkbox shows the result on the canvas or the original.

![The Clouds dialog in its own movable window, with the Preview checkbox](images/effect-dialog-preview.jpg)

## New image and resize

File › New proposes the size of the image on the clipboard, as Paint.NET does, or else the default from Settings ›
Canvas › New images (Full HD unless you change it), and shows the memory the image needs. Its Presets button and the
setting offer Classic 800 × 600, HD, Full HD, QHD, 4K UHD, 5K, 6K and 8K UHD, in landscape or portrait. Image › Resize works by percentage or absolute size with five resampling methods.

<table>
  <tr>
    <td width="50%"><img src="images/new-image.jpg" alt="New Image"><br><sub>New Image</sub></td>
    <td width="50%"><img src="images/resize-image.jpg" alt="Resize Image"><br><sub>Resize Image</sub></td>
  </tr>
</table>

## Colors

The compact Colors panel (in the [workspace](#workspace) picture) has the primary and secondary colours, swap and
reset, the hex value, the Palette menu and the 96-colour palette. **More »** widens it with RGB, HSV and alpha
sliders and fields; **« Less** folds them away again, and Paint.MAC remembers which you chose.

![Colors panel with More](images/colors-more.jpg)

## ShaderLab

Effects › ShaderLab edits a GPU effect: a Metal `pm_effect` function with header comments that declare its name,
category and controls. **Check** compiles it, **Run on Image…** opens it with the standard effect dialog, and
**Save as Plugin** stores it as a `.pmeffect` file that loads at once under Effects › Plugins.

![ShaderLab with the Duotone example](images/shaderlab.jpg)

## Settings

Paint.MAC › Settings (⌘,). Interface sets how much the panels fade and the Paint.NET delete keys; Canvas sets the
size and background of new images, from presets up to 8K or a size of your own; Graphics shows the
Metal device and the canvas cache per image; Plugins lists the loaded shader plugins and any errors.

<table>
  <tr>
    <td width="50%"><img src="images/settings-interface.jpg" alt="Settings: Interface"><br><sub>Interface</sub></td>
    <td width="50%"><img src="images/settings-graphics.jpg" alt="Settings: Graphics"><br><sub>Graphics</sub></td>
  </tr>
  <tr>
    <td><img src="images/settings-canvas.jpg" alt="Settings: Canvas, with the New images size presets"><br><sub>Canvas</sub></td>
    <td><img src="images/settings-plugins.jpg" alt="Settings: Plugins"><br><sub>Plugins</sub></td>
  </tr>
</table>

## Keyboard shortcuts

Help › Keyboard Shortcuts lists every tool key and menu shortcut, with a filter.

![Keyboard Shortcuts](images/keyboard-shortcuts.jpg)

## Image properties

Image › Properties (⌥⌘I, from 0.9.2) shows the image's file, size and colour profile, and the photo metadata kept
from the file you opened: camera and lens, exposure, date taken, location, title, keywords and rating. Show in Maps
opens the location in Maps; Remove Location drops it, so the next save leaves it out. The sample photo's tags were
made up for this screenshot.

![Image Properties with camera, exposure, date and location](images/image-properties.jpg)

## Updates

With automatic checks on, a bar under the title announces a new release once a day; **Update…** opens Software
Update, **Later** hides the bar until the next check. Paint.MAC › Check for Updates… opens the same window at any
time: what's new, how to update (Homebrew installs get **Update in Terminal**, others **Download**), **Skip This
Version** and **Remind Me Later**. Settings › Updates turns the daily check on or off and checks now.

![The update bar under the window title](images/update-bar.jpg)

<table>
  <tr>
    <td width="47%"><img src="images/update-window.jpg" alt="Software Update with release notes"><br><sub>Software Update</sub></td>
    <td width="53%"><img src="images/settings-updates.jpg" alt="Settings: Updates"><br><sub>Settings › Updates</sub></td>
  </tr>
</table>

## About

Paint.MAC › About Paint.MAC (also Help › What's New) shows the version and build, the author, a link to this page,
whether an update is available (or when Paint.MAC last checked) and the changes in this build. **Copy** puts it all on the clipboard for a bug report, and **License…** shows the
license again, with when you accepted it.

<table>
  <tr>
    <td width="50%"><img src="images/about.jpg" alt="About Paint.MAC"><br><sub>About Paint.MAC</sub></td>
    <td width="50%"><img src="images/license.jpg" alt="The License sheet in About"><br><sub>About › License…</sub></td>
  </tr>
</table>
