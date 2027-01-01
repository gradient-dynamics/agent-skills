# Gradient Dynamics

Run CFD and thermal simulation from a conversation, on almost any design: external
aerodynamics, internal flow, pumps and fans, heat transfer and cooling. Examples include
vehicles, wings, pipes, manifolds, heat sinks, cold plates and electronics. This plugin
adds the Gradient Dynamics connector and one skill, `thermal-simulation`, which teaches
Claude the workflow.

Claude can:

1. design a part, pick a template or import your CAD;
2. inspect it for its real component, zone and patch names;
3. estimate the cost and ask before spending;
4. mesh it and run GPU flow or heat-transfer simulation;
5. report results with their convergence and quality flags, and interactive 3D views.

It stops when a run isn't funded or can't succeed.

## What it can do in your name

The connector's tools act on your Gradient Dynamics account, after you sign in and
choose a monthly budget for the connection.

- **Spend credits.** Meshing, simulation, studies and predictions use your credits. If
  your plan bills after use, they add to that bill. The skill asks for your yes to a cost
  estimate first, and a run beyond the connection's budget is refused.
- **Pay.** No tool takes a payment or changes your plan. One creates a checkout page
  link, so you can choose to buy credits in your browser.
- **Send.** The files and requirements you use are sent to Gradient Dynamics, which
  stores them in your workspace. If you give a web address for job
  notices, a signed notice goes there when the job finishes: its ID, status and credits
  used, never your files or results. No tool sends email or messages.
- **Publish.** Nothing is made public. A shared draft appears in your own workspace's
  Design Studio, for your team to review. Results open through private viewer links:
  anyone you give the full link to can open that view.
- **Delete and cancel.** Tools can cancel a running job, file import or shared draft,
  discard a mesh that is waiting for your decision, and remove a finished job from your
  project. Removing a job keeps its files and billing history.
- **Create and change.** Tools create projects, designs, meshes, simulations and
  studies, rename jobs, and save edits to imported CAD as a new version. Your original
  file is not changed.
- **Change access.** No tool changes members, roles or sign-in details.

Without signing in, Claude can only browse templates and estimate costs.

## What's inside

| Part | What it is |
|---|---|
| `thermal-simulation` skill | When to simulate, the workflow, estimating before running, and when to stop |
| Gradient Dynamics connector | The remote server at `https://api.gradient-dynamics.com/mcp`. You sign in through your browser |

The plugin runs nothing on your computer.

To set it up, or to use the connector or the skill in another app, see
[Connect from Claude](https://docs.gradient-dynamics.com/connect/from-claude.html).
