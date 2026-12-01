# ImGui for OGL

Dear ImGui and two extensions, built into **one** static library, `libimgui.a`.

| Folder | What | Version here | Where it comes from | License |
|:-------|:-----|:-------------|:--------------------|:--------|
| `code/` | Dear ImGui with the GLFW and OpenGL3 backends | 1.92.1 | https://github.com/ocornut/imgui | MIT, `code/LICENSE.txt` |
| `neo-sequencer/` | im-neo-sequencer, a timeline / sequencer widget | commit `4569c9b` (2026-01-23), `main` | https://github.com/Daandelange/im-neo-sequencer | MIT, `neo-sequencer/LICENSE` |
| `node-editor/` | imgui-node-editor, a node graph editor | commit `1e0e494` (2026-10-14), `master` | https://github.com/thedmd/imgui-node-editor | MIT, `node-editor/LICENSE` |

## Build and install

```bash
make install
```

It compiles the three folders, puts every object into `libimgui.a` and installs
the library in `/usr/local/lib` and all the headers, side by side, in
`/usr/local/include/imgui/`. For another prefix:

```bash
make install INCLUDE_INSTALL_PATH=/your/prefix/include LIBRARY_INSTALL_PATH=/your/prefix/lib
```

`external/install.sh` runs this for you, and runs it again over an installation
that does not have the node editor yet.

## Use

Link with `-limgui`, whatever you use: it is a static library, so the linker
takes only the parts the program calls, and a program that does not touch the
extensions does not carry them.

The includes are separate:

```cpp
#include <imgui/imgui.hpp>                // Dear ImGui + backends (OGL includes it for you)
#include <imgui/imgui_neo_sequencer.h>    // only if you use the sequencer
#include <imgui/imgui_node_editor.h>      // only if you use the node editor
```

The node editor needs C++14 or later.

## Updating

Replace the files of a folder with the ones from its repository, then
`make install`.

- **`code/`**: the `imgui*.cpp/.h` and `imstb_*.h` files from the root of the
  ImGui repository, plus `imgui_impl_glfw.*`, `imgui_impl_opengl3.*` and
  `imgui_impl_opengl3_loader.h` from its `backends/` folder.
- **`neo-sequencer/`**: the four `imgui_neo_*` files from the root of its
  repository, unchanged.
- **`node-editor/`**: the `.cpp`, `.h` and `.inl` files from the root of its
  repository, unchanged. Its headers include ImGui as `<imgui.h>`; the Makefile
  turns that into `"imgui.h"` in the installed copies only, so that they find
  ImGui in the same `include/imgui/` folder.
