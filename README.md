# ElementViewer.jl

Explore all 118 elements at temperatures from 0 to 30,000 K. Select an element to inspect its properties, then drag the temperature slider or choose a preset to see the table change phase at one atmosphere.

[Try the original live demo in the Strata docs](https://dustinthomas.github.io/Strata.jl/stable/demos/element_viewer/) · [Build for the browser](web/README.md)

![Periodic table and element inspector](assets/element_viewer.webp)

## Run on desktop

Install Julia 1.12, then run these commands in a terminal.

```sh
git clone https://github.com/dustinthomas/ElementViewer.jl.git
cd ElementViewer.jl
julia --project=. -e 'using Pkg; Pkg.instantiate()'
julia --project=. element_viewer.jl
```

The desktop app uses OpenGL by default. Add `--backend=cpu` for software rendering.

## Controls

| Input | Action |
| --- | --- |
| Click an element | Inspect its phase, transition temperatures and ionization energy |
| Left / Right | Change temperature by 25 K |
| Shift + Left / Right | Change temperature by 250 K |
| Home / End | Jump to 0 K or 30,000 K |
| Space | Pause or resume particle motion |

The phase model is educational. It uses estimated properties for some elements and labels gas as plasma when the simplified Saha model predicts at least 10% ionization.

## Test

```sh
julia --project=. test/runtests.jl
julia --project=. element_viewer.jl --headless --backend=cpu --frames=5
```

The tests cover the element data, phase transitions, input handling and steady-state frame allocations.

## Source and license

This standalone copy comes from [Strata.jl v1.2.0](https://github.com/dustinthomas/Strata.jl/tree/v1.2.0). Both targets share [the viewer source](src/element_viewer_app.jl) and fetch the pinned Strata release through Julia's package manager. The original demo remains in Strata.

Licensed under [Apache 2.0](LICENSE). See [NOTICE](NOTICE) for attribution.
