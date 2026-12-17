# Element Viewer Web Target (WasmGC)

Compiles Strata's Periodic Table Element Viewer (`src/element_viewer_app.jl`) to WebAssembly (WasmGC) using Julia 1.12 and `WasmTarget.jl =0.8.1`, with both a CPU framebuffer blit path and a WebGL2 executor (`host/gl_exec.mjs`) using Strata's `GPU_SHADER_ES300` shaders.

## Build & Verify

Run from the repository root with Julia 1.12, Node.js 22+, Bash, Python 3 and system FreeType installed. Instantiate the web environment:

```bash
julia --startup-file=no --project=web -e 'using Pkg; Pkg.instantiate()'
```

Bake the precompiled SDF glyph atlas (`ev_atlas.bin`), emit GLSL ES 3.00 shaders, compile `element_viewer.wasm`, and run `test/check_wasm.mjs`:

```bash
julia --startup-file=no --project=web web/build.jl
```

Bundle the HTML host (`build/web/index.html`) and compressed atlas sidecars (`ev_atlas.bin.gz`, `ev_atlas.bin.br`):

```bash
bash web/make_site.sh
```

Run the Node.js WasmGC smoke test:

```bash
node web/test/smoke_node.mjs
```

Serve locally over HTTP (Chrome/Edge required for WasmGC; `file://` is not supported):

```bash
python3 -m http.server 8780 --bind 127.0.0.1 --directory build/web
```

Open `http://127.0.0.1:8780/?backend=gl` (WebGL2) or `http://127.0.0.1:8780/` (CPU).

## Provenance

The JS host modules under `host/` and the web shims under `src/shims/` were adapted from Dustin's `FUI-Desktop` web target.
