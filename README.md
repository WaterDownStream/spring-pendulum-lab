# Spring Pendulum Lab

[Open Coupled Dynamics 3D Lab](https://spring-pendulum-lab.waterdownstream.chatgpt.site) to experiment with two nonlinear systems. Both simulations run in the browser, with a 3D view, live plots, and the equations of motion alongside the controls.

## Two experiments

**Cart–spring pendulum** · A pendulum hangs from a cart attached to a spring. The moving cart drives the pendulum, and the swinging bob pushes back on the cart. Set both damping controls to zero and watch the total energy as the motion shifts between the cart and the bob. Turn damping back on and compare the traces.

**Bead on a rotating hoop** · Keep the default radius of 1.3 m and gravity of 9.81 m/s². Compare drive speeds of 2 and 3.4 rad/s. The bottom of the hoop changes from stable to unstable as the speed passes the critical speed **Ωc = √(g/R) ≈ 2.75 rad/s**.

Above that speed, the bead has two stable equilibrium angles. The plot shows how the bead moves relative to equilibrium.

## Explore the code

The [TypeScript and React app](source/app) integrates both models with a fourth-order Runge–Kutta method. [Read the solver excerpts](CODE_EXAMPLES.md) or [download the 32-file source archive](spring-pendulum-lab-source.zip). The [checksum](SHA256SUMS.txt) covers the ZIP.

The [cart model](source/app/page.tsx) and [rotating hoop](source/app/hoop-lab.tsx) are available in the repository and in the ZIP. Each file includes the equations, integration step, energy calculation, and display code.

## Run locally

Use Linux with Node.js 22.13 or newer, npm, Bash, curl, flock, and GNU timeout. The source omits the hosting metadata imported by `vite.config.ts`. For local use without database or storage bindings, supply an empty configuration if the file is missing. Run these commands in [source](source/) or in the extracted `spring-pendulum-lab/` folder.

```sh
mkdir -p .openai
if [ ! -f .openai/hosting.json ]; then
  printf '%s\n' '{}' > .openai/hosting.json
fi
chmod +x scripts/*.sh
npm run install:ci
npm run dev
```

Open the local URL printed by Vite. The two solver examples above were checked directly against the archived code. The full local development setup has not been tested.

## More to explore

Take the same ideas about motion and energy into the [orbit simulator and astrophysics lessons](labs/README.md), or browse [all my projects](PROJECTS.md).
