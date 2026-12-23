# Changelog

## v5.1.1 — 2026-12-23

### Changed

- `make example`, `make test` and `make test_asan` no longer link `-limgui`:
  they do not use ImGui.
- `glScene::light()` with an index out of range prints an error and aborts
  instead of throwing an exception.
- `external/install.sh` no longer installs SDL2, which OGL does not use.
- `make test` compares the saved snapshot with the rendered frame.

### Fixed

- `external/install.sh`: SOIL2 is built for the architecture of the machine. It
  was always x86_64 on macOS, and failed on Linux with the current SOIL2.
- `external/install.sh` with a custom `PREFIX`: GLAD did not find its own headers.
- `glWindow::snapshot()` is documented as to be called before `renderEnd()`.

## v5.1 — 2026-12-01

Changes to the bundled ImGui (`external/imgui`) only; the OGL headers are the
same as in v5.0.

### New

- **imgui-node-editor** is bundled: a node graph editor for ImGui, in the same
  `libimgui.a`. Include `<imgui/imgui_node_editor.h>`.
- **im-neo-sequencer** updated to the latest upstream version (January 2026,
  it was February 2023 with local patches). New calls: `NeoTimelinePlot()`,
  `NeoGetViewRange()`, `NeoBeginTimeCursorTooltip()`, `NeoDrawTimelineRect()`,
  `NeoActiveZone()`.
- `external/imgui/README.md`: where each part comes from, its version and
  license, and how to update it. The license files are now in the repository.

### Changed

- `external/imgui` is split into three folders: `code/` (Dear ImGui),
  `neo-sequencer/` and `node-editor/`. They still build into one library:
  link with `-limgui` as before.
- `external/install.sh` reinstalls ImGui over an installation that does not
  have the node editor yet.
- `make test` also covers objects used from two windows, re-initialization, and
  `glLines`, `glBox` and `glEllipse`.

### Breaking changes

- `<imgui/imgui.hpp>` no longer includes the sequencer. A program that uses it
  must add `#include <imgui/imgui_neo_sequencer.h>`.

### Upgrading

Run `make -C external/imgui install`, then rebuild the programs that link
`-limgui`.

## v5.0 — 2026-11-24

Changes since v4.2.3. This release reworks lighting, text and resource handling
and renames part of the public API: see **Breaking changes** before upgrading.

### New

- **Scene lighting and shadows.** A `glScene` holds the light (directional or
  point) and a shadow map shared by all lit objects. Models, cuboids, spheres,
  ellipsoids, quads and sheets cast and receive shadows through
  `renderDepth()` and `render(camera, &scene)`.
- **New objects**: `glSheet` (open half cylinder, also elliptical) and
  `glInfiniteGrid` (shader-based ground grid with adjustable cell size and
  distance fade).
- **Linear color pipeline.** Colors are given in sRGB, lit in linear space and
  encoded back by the GPU; color textures are uploaded as sRGB.
- **Shapes**: per-object highlight (`setShininess()`, `setSpecularStrength()`)
  and `setUnlit()`; `glPoints` shading modes (`FLAT`, `DIFFUSE`, `PHONG`).
- **`glGrid`**: range mode (`initRange()`, `setRange()`) with lines on the
  multiples of a step inside a rectangle.
- **`glPlot`**: per-axis tick steps, axis crossing point, label side and
  offsets, inward ticks.
- **Window**: `setCloseOnEscape()`, `resetMouse()`; a second `create()` on the
  same window now closes the previous one.
- **Multiple windows**: text, textures and models can be drawn in more than one
  window; each window gets its own copy of the GPU resources.
- **ImGui**: one ImGui context per window; drawing helpers in `ogl::draw`.
- **`OGL_RESOURCE_DIR`**: compile-time location of shaders, fonts and data, for
  installations outside `/usr/local/include/ogl`.
- **Tooling**: `make test` and `make test_asan` (offscreen smoke test),
  `make lint` (`cppcheck` + `clang-tidy`), `make example_imgui`.

### Changed

- **Text** is drawn from a single glyph atlas texture with one draw call per
  string, instead of one texture and one draw call per character.
- The viewport follows the framebuffer size in pixels (HiDPI displays).
- Normal mapping for models (tangent space), and models with a transformed node
  hierarchy are now posed correctly.
- `expandPath()` no longer expands environment variables or shell globs.
- The library builds without warnings with `-Wall -Wextra`, and also with
  `-Wconversion -Wsign-conversion -Wshadow`.

### Fixed

- GPU resources deleted in the wrong window when an object was destroyed or
  re-initialized while another window was current.
- Re-initializing an object: stale geometry shader (WIREFRAME to SOLID), stale
  vertices in `glQuad`, stale colors in `glLines` and `glPoints`.
- `glPlot`: major ticks of a logarithmic axis overdrawn by the minor ones;
  overflow with extreme ranges or tiny tick steps (also in `glGrid`).
- `glPrint3D` dynamic scale in ORBIT camera mode.
- `glPrint2D` / `glPrint3D` built with the name only and rendered without
  `init()` read uninitialized position and scale.
- Shared textures freed while another model was still using them.
- Multi-Sample Anti-Aliasing was not requested on Linux.

### Breaking changes

- **Lights**: `setLight()` on objects and models is gone. Create a `glScene`,
  set its light and pass it to `render(camera, &scene)`.
- **Camera modes** renamed: `FREE`, `TARGET`, `BILLBOARD` are now `FLY`,
  `FIXED`, `ORBIT`.
- **Renames**: `setKeybordSpeed()` is `setKeyboardSpeed()`;
  `disableKeybord()` / `enableKeybord()` are `disableKeyboard()` /
  `enableKeyboard()`.
- **Headers**: include only `<ogl/ogl.hpp>`; the single headers refuse to be
  included directly.
- **Colors** are interpreted as sRGB: lit surfaces render darker than before
  for the same values.
- `glFont::Character_t` no longer has `TextureID` (the glyphs live in one
  atlas); `ogl::imgui::color()` returns `ImU32`.

### Known limitations

See [TODO.md](TODO.md). In short: single-threaded, windows do not share GPU
resources, textures are loaded as RGB (no alpha channel), and the Linux and
HiDPI paths are still to be verified on real hardware.
