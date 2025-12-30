# GitHub Actions CI Failure

The CI failure is **NOT specific to this branch** - it's a general issue with the imgui-node-editor project itself.

## Root Cause

- The CI uses `FetchContent` to download ImGui from `thedmd/imgui.git` at the `layouts` branch (see `examples/cmake/Findimgui.cmake`, lines 9-10)
- **No commit is pinned** - it always fetches the latest
- The `layouts` branch was updated with breaking changes:
  - `ImGuiContextHookType_BeginWindow` / `ImGuiContextHookType_EndWindow` removed
  - `ImGuiNextWindowData.WindowFlags` removed

## Affected Code

The errors occur in `imgui_canvas.cpp` which uses these internal ImGui APIs that no longer exist in the latest `layouts` branch.

## This Does NOT Affect imgui_bundle

When used as part of `imgui_bundle`, this submodule uses imgui provided by the parent project, not the FetchContent mechanism. The CI workflow is only relevant for standalone builds of the examples.

## Possible Fixes

1. **Pin imgui to a working commit** - Find a commit before the breaking changes and update `Findimgui.cmake`
2. **Update imgui_canvas.cpp** - Adapt the code to work with the newer ImGui internal APIs
3. **Disable the workflow** - If standalone example builds are not a priority
