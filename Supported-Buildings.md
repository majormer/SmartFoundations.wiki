# Supported Buildings

Smart! supports many buildables, especially those with normal single-click placement. If a building places with one click in vanilla, Smart! can usually scale it into a grid.

## Commonly supported categories

- Foundations, ramps, walls, barriers, railings, walkways, and catwalks.
- Production buildings such as constructors, assemblers, manufacturers, smelters, foundries, refineries, packagers, blenders, converters, quantum encoders, and particle accelerators.
- Storage containers and fluid buffers.
- Power poles, power towers, switches, generators, and power storage.
- Splitters, mergers, smart splitters, programmable splitters, priority mergers, stackable supports, pipeline junctions, pumps, valves, wall holes, and floor holes.
- Many signs, billboards, lights, and factory organization pieces.

## Not supported by design

Some vanilla placements are multi-step or drag-based and do not fit Smart!'s grid-placement model:

- Manual belts and pipes as direct grid items.
- Conveyor lifts as direct grid items.
- Power lines and hypertubes as direct grid items.
- Railways and train signals.

Smart! can still create belts, pipes, hypertubes, lifts, and wires as part of [Auto-Connect](Auto-Connect), [Extend](Extend), or [Smart Walking](Smart-Walking). They are just not usually the primary item you scale directly.

## Blueprints

Your own **blueprints** can be scaled into a grid, with the belt and pipe seams between neighboring copies auto-connected. See [Smart! Blueprints](Blueprints).

## Restricted buildings

A few buildables are intentionally restricted because their placement depends on world state that is not safe to clone like a normal factory building:

- **Resource extractors** (miners) are tied to fixed world resource nodes.
- **Water extractors** can scale in X/Y and spacing when the child placements still validate over water, but vertical scaling is disabled.
- Other special buildables may be restricted when placement depends on snap points, world state, or vanilla behaviors that cannot be safely repeated.

See the [FAQ](FAQ) for more on why miners and some special buildables are unsupported.

---

_Last updated: 2026-07-14 · Smart! v34.2.1_
