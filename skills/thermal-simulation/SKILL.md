---
name: thermal-simulation
description: Runs CFD and thermal simulations with the Gradient Dynamics MCP server, on almost any design, covering external aerodynamics (vehicles, wings), internal flow (pipes, ducts, manifolds, valves), pumps and fans, heat transfer and cooling (heat sinks, cold plates, battery packs, electronics). Use when the user wants drag, lift or forces, pressure drop, flow distribution, temperatures against a limit, heat transfer or conjugate heat transfer (CHT), or wants to compare designs from a template or their own STEP or STL. Covers template or upload, geometry inspection, cost estimate, meshing, GPU simulation and reading quality flags, within a budget a person set. Not for hand calculations, electrical, structural or acoustic analysis, or running other solvers.
compatibility: Requires the Gradient Dynamics connector, signed in for anything beyond discovery and estimates.
metadata:
  author: gradient-dynamics
  version: "0.1.2"
---

# CFD and thermal simulation with Gradient Dynamics

Gradient Dynamics runs GPU-native CFD and conjugate heat transfer (CHT) on almost any
design; cooling hardware is one use among many. You drive it through the Gradient Dynamics connector's tools.
Meshing and simulation cost real money from a budget a person set, so **estimate
first, get a yes, and never loop on failures.**

## When to use this skill

Use it when the user wants to:

- find drag, lift, forces or pressure on a vehicle, wing or other body in an
  external flow, from low speed to supersonic;
- find the pressure drop, flow split or velocity through a pipe, duct, manifold or
  valve, with a gas or a liquid;
- see the flow through a pump, fan or impeller at a given speed;
- predict temperatures under a given heat load and flow, for example in a heat
  sink, cold plate, heat exchanger, battery module, electronics or an enclosure;
- check a design against limits, such as drag, pressure drop, maximum temperature,
  or a pump or fan budget;
- compare design options or run a small parameter study;
- run steady RANS, URANS or CHT flow on geometry they have (STEP or STL), or on a
  template;
- see 3D results: geometry, mesh sections, temperature, pressure and velocity
  fields, streamlines.

## When not to use it

- **Quick estimates:** back-of-envelope thermal resistance or a ΔT = P/(ṁ·cp)
  check. Do those by hand, or use `estimate_cost` only if the user asks what a
  simulation would cost.
- **Other physics:** structural, electrical, EMC, acoustic or chemistry analysis.
- **Other solvers:** the connector runs Gradient Dynamics' own solvers. For the
  user's OpenFOAM case or their own code, use whatever tools they have for it.
- **Certification:** a single simulation is not a certification. Say so when the
  user treats one run as sign-off.

## Connect first

1. **Check the tools.** Look for tools such as `list_templates`, `estimate_cost`
   and `create_mesh`. If your client loads tools on demand, search for
   "Gradient Dynamics" or call `search_tools`.
2. **If they're missing,** say that the Gradient Dynamics connector isn't connected
   and ask the user to connect it. If they would rather go on without it, help with
   the tools you have and say that the result isn't a Gradient Dynamics simulation.
3. **Without signing in,** you can use discovery and estimates:
   `get_capabilities`, `list_templates`, `get_template`, `get_request_schema`,
   `search_tools`, `get_tool_schema` and `estimate_cost`. For anything else, ask the
   user to sign in with their app's connect button; they can sign up there too.
4. **Signing in happens in the browser,** so there is nothing to paste into the chat.

## Workflow

### 0. Pin down the question

Before any compute, ask for what changes the answer and isn't given:

- **always:** the fluid, the operating condition (speed, Mach number, flow rate or
  pressure), its temperature, the results wanted and any limits;
- **external flow:** the flow direction, whether there's a ground plane, and the
  reference area and length for coefficients;
- **rotating parts:** the rotation axis, direction and speed;
- **heat transfer:** the heat load in W and where it's applied (which face,
  component or zone), the solid materials, and the temperature limit.

If the user delegates choices, use reasonable stated assumptions and list them.

### 1. Geometry

- **From scratch:** for any part without a fitting template, call
  `search_design_library` (with `introduction: true` the first time), write the
  design from the user's requirements, check it with `validate_geometry`, then call
  `create_design_preview`.
- **Template:** only when one fits. Call `list_templates`, then `get_template` for parameters,
  bounds and output names. Then call `create_design_preview`, which creates a
  project if needed and shows a 3D viewer; continue a pending design with
  `get_design_preview`. The generic `cold_plate` template has a `Solid` body and a
  `Coolant` body. It's a concept, not a verified design for a particular GPU.
- **The user's CAD:** use `import_surface_attachment` for a file attached in chat
  (STL, STEP or 3MF). Use `open_surface_upload` only when the host can't hand the
  attachment over. Reuse an existing ready artifact rather than asking for another
  upload. Run 3MF through `reconstruct_cad` first.
- **Show it:** `view_geometry` opens it in the browser. Ask whether this is the
  geometry they meant before spending money on it.

### 2. Inspect: get the real names

- `inspect_mesh_geometry` returns actual component IDs, bounds in mm and
  watertightness. Structured internal-fluid, solid and CHT meshes must use these
  IDs.
- `read_artifact_summary` on the design artifact shows outputs and mesh
  requirements.
- `get_request_schema` with `operation: "mesh"`, then `"simulation"`, returns the
  exact contract, units and limits.

### 3. Estimate, then get approval (always)

Call `estimate_cost` before every mesh, simulation or study:

```json
{"operation": "mesh", "cells": 2000000}
{"operation": "simulation", "simulation_type": "cht", "cells": 2000000}
```

It returns credits and wall time as a low, expected and high range. Signed
in, it also says whether the plan, credits and connection budget would admit the
run. Tell the user the range and what's left in their budget, then ask: "Proceed?"
Wait for an explicit yes, unless they have already approved a spending limit for
this task and you're inside it.

### 4. Mesh

1. Check the request with `validate_mesh`. It costs nothing.
2. Submit `create_mesh` with a **fresh** `idempotency_key` for every new job.
   Reuse a key only to retry the same job after a network error.
3. Pick the engine:
   - `engine: "structured"`: stair-step or cut-cell; workflows external, internal,
     CHT and solid;
   - `engine: "octree_prism"`: unstructured, with prism layers; the usual choice for
     an unstructured request.

   Ask about consequential choices (stair-step or cut-cell, boundary layers, cell
   budget); otherwise disclose your defaults.
4. Know the limits: up to 50 million cells unstructured and 20 million structured,
   less on some plans. A simulation takes a mesh of up to 20 million cells.
   Leave the default ±30% cell-count tolerance unless asked.
5. Poll `get_job` at least 5 seconds apart, and use `get_job_events` for
   progress.
6. On success, `read_artifact_summary` on the `mesh_cgns` artifact lists the real
   **zone and patch names** and the mesh quality. Use `view_mesh_section` to show
   cells.

### 5. Set up the simulation

1. Map the user's words onto the **actual** patch and zone names from step 4.
   "Inlet", "outlet", "heated base" and "coolant" must each match a real name.
   If the mapping is ambiguous, show the candidates and ask. **Never invent a
   patch or zone name, and never rename one to make validation pass.**
2. Use SI units:
   - temperature in K (25 °C = 298.15 K);
   - volumetric flow in m³/s (L/min ÷ 60000);
   - power in W;
   - pressure absolute in Pa (convert gauge explicitly);
   - viscosity in Pa·s.
3. CHT needs explicit material properties:
   - coolant: density, dynamic viscosity and molecular weight;
   - solid: conductivity, density and heat capacity.

   The defaults are for air, so for any liquid, with or without heat transfer, give
   its own density and viscosity. State the values you assumed.
4. Check with `validate_simulation`. For a cold plate from a brief with a CSV heat
   map, use `prepare_cold_plate_simulation`. It assigns every heat-map
   cell to a solid zone exactly once and conserves total watts. Don't average
   hotspots without telling the user.

### 6. Estimate again on the real mesh, then run

1. Call `estimate_cost` with `mesh_artifact_id` (uses the verified cell count),
   and confirm with the user.
2. Call `run_simulation` with a **fresh** `idempotency_key`. It returns a job ID
   immediately.
3. Follow progress with `get_job` (at least 5 seconds apart) and
   `get_job_events`. A closed chat doesn't cancel the job; use `cancel_job` only
   when the user asks.

### 7. Read results honestly

1. Call `get_job` and `read_artifact_summary` for residuals, convergence and
   quality flags, and published metrics (temperatures, pressure drop, forces, y+).
2. **Completion isn't convergence.** Report `converged` and `usable` flags
   alongside any number. Report non-converged or diverged runs as such. Metrics
   that weren't published are unknown: don't estimate them.
3. Use `view_simulation_result` for surface, section or streamline views of saved
   fields, and `assemble_simulation_viewer` to combine up to 8 views. Share the
   viewer link as given.
4. Compare against the user's limits, state your assumptions, and propose the next
   step: mesh refinement for independence, a design change or a small study. Don't
   rerun automatically.

### Studies

`plan_geometry_study` validates up to 16 variants for free. `submit_study`
submits chosen variants with one combined estimate, one budget check and a
concurrency cap. Agree the number of cases and a total budget first. Compare only
converged, usable results; for cold plates, `compare_cold_plate_candidates` does
this. A finite study never yields a "global optimum".

## Errors: when to stop

| Signal | What it means | What to do |
|---|---|---|
| 401, or "sign in required" | The tool needs the user's account, or the sign-in expired | Ask the user to sign in again in their app. Don't retry in a loop |
| 402, or a tool error with `insufficient_allowance` | Not enough allowance or credit | **Stop.** Show the message, the estimate, `remaining` and the `top_up_url` or `upgrade_url`. A person can also ask for a payment link (`create_topup_link`); you never handle card details |
| `key_budget_exhausted` | This connection's own budget is used up | **Stop.** The person raises the budget in Studio → Developer |
| `overage_cap_reached` | The organisation's monthly cap is reached | **Stop.** An admin decides |
| `plan_limit_exceeded` (e.g. cells) | The request exceeds the plan | Offer a smaller mesh or the plan named in the error; never shrink the job silently |
| `"retryable": false` on any error | Retrying can't help | Don't retry. Report it and propose a change |
| Validation error (422) | The request contract is wrong | Fix the named field from the schema once. If unsure, ask; don't brute-force variants |
| `submission_unknown` | The submission may or may not have reached the provider | **Never resubmit.** Report the job ID; an operator reconciles it |
| Job failed or diverged | The solver ran and failed | It's charged for the GPU time used. Report the evidence (`get_job_events`, the summary) and propose one change; don't auto-rerun |
| 429 | Rate limited | Wait, honouring `Retry-After` if present, then continue at a slower pace |

**Never switch to another connection to get round a budget or a refusal.** Never switch the physics (for example CHT to external flow, or
internal to external) to get round a failure.

## Budget etiquette

- **Estimate first.** Quote the price range and the remaining budget before every
  charged step.
- **Use the cheap steps.** Validation, schemas, inspection and viewers of existing
  results cost little or nothing. Use them to get it right before meshing.
- **Start coarse.** Use a coarse mesh to check the setup, then refine for the
  answer, with the user's agreement.
- **One job at a time** unless the user approves a study. The sandbox allows one
  concurrent job.
- **Reuse finished work** (meshes, results) when the user agrees; don't recompute
  it.

## Tool quick reference

| Step | Tools |
|---|---|
| Discover | `search_tools`, `get_tool_schema`, `get_capabilities`, `get_request_schema` |
| Price | `estimate_cost`, `create_topup_link` |
| Geometry | `list_templates`, `get_template`, `create_design_preview`, `get_design_preview`, `create_geometry`, `import_surface_attachment`, `open_surface_upload`, `view_geometry` |
| Inspect | `inspect_mesh_geometry`, `read_artifact_summary`, `get_artifact` |
| Mesh | `validate_mesh`, `create_mesh`, `view_mesh`, `view_mesh_section` |
| Simulate | `validate_simulation`, `prepare_cold_plate_simulation`, `run_simulation` |
| Monitor | `get_job`, `get_job_events`, `list_jobs`, `cancel_job`, `get_operation` |
| Results | `read_artifact_summary`, `view_simulation_result`, `assemble_simulation_viewer`, `get_artifact_download` |
| Studies | `plan_geometry_study`, `submit_study`, `plan_cold_plate`, `compare_cold_plate_candidates` |
