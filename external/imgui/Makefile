# ==========================
# ImGui for OGL: Dear ImGui plus two extensions, built into ONE static library.
#
#   code/            Dear ImGui and its GLFW / OpenGL3 backends
#   neo-sequencer/   im-neo-sequencer (timeline / sequencer widget)
#   node-editor/     imgui-node-editor (node graph editor)
#
# Everything goes into libimgui.a, so a project links with -limgui only: being
# a static library, the linker takes just the parts the program uses. The
# headers are all installed side by side in <prefix>/include/imgui/.
# See README.md
# ==========================

INCLUDE_INSTALL_PATH=/usr/local/include
LIBRARY_INSTALL_PATH=/usr/local/lib

LIBRARY_NAME=imgui

CXX ?= g++
CXXFLAGS = -march=native -Os

CORE_SOURCES = imgui imgui_draw imgui_widgets imgui_tables imgui_impl_opengl3 imgui_impl_glfw
NEO_SOURCES  = imgui_neo_internal imgui_neo_sequencer
NODE_SOURCES = imgui_node_editor imgui_node_editor_api imgui_canvas crude_json

.PHONY: all install

all: install

# The node editor needs C++14 or later, hence the different standard.
#
# Its headers include ImGui as <imgui.h>, which works in its own tree but not
# once installed next to it in include/imgui/: there the quoted form is the one
# that finds the header in the same folder. The sed below makes that change in
# the installed copies only; the sources in node-editor/ stay as upstream.
install:
	@mkdir -p ./build/lib
	@mkdir -p ./build/include
	@for f in $(CORE_SOURCES); do echo "  code/$$f.cpp"; $(CXX) $(CXXFLAGS) --std=c++11 -c -DIMGUI_IMPL_OPENGL_LOADER_GLAD ./code/$$f.cpp -o ./build/$$f.o || exit 1; done
	@for f in $(NEO_SOURCES); do echo "  neo-sequencer/$$f.cpp"; $(CXX) $(CXXFLAGS) --std=c++11 -c -I./code ./neo-sequencer/$$f.cpp -o ./build/$$f.o || exit 1; done
	@for f in $(NODE_SOURCES); do echo "  node-editor/$$f.cpp"; $(CXX) $(CXXFLAGS) --std=c++17 -c -I./code ./node-editor/$$f.cpp -o ./build/$$f.o || exit 1; done
	@ar rcs ./build/lib/libimgui.a ./build/*.o
	@cp ./code/*.h ./neo-sequencer/*.h ./node-editor/*.inl ./build/include
	@cp imgui.hpp ./build/include
	@for f in ./node-editor/*.h; do sed -E 's|^([[:space:]]*#[[:space:]]*include[[:space:]]*)<(imgui[a-z_]*\.h)>|\1"\2"|' $$f > ./build/include/$$(basename $$f) || exit 1; done
	@mkdir -p $(INCLUDE_INSTALL_PATH)/$(LIBRARY_NAME)/
	@mkdir -p $(LIBRARY_INSTALL_PATH)
	@cp ./build/include/*.h* ./build/include/*.inl $(INCLUDE_INSTALL_PATH)/$(LIBRARY_NAME)/
	@cp ./build/lib/libimgui.a $(LIBRARY_INSTALL_PATH)
	@rm -rf ./build
	@echo "ImGui installed: $(LIBRARY_INSTALL_PATH)/libimgui.a, headers in $(INCLUDE_INSTALL_PATH)/$(LIBRARY_NAME)/"
