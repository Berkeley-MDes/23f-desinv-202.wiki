[See this link for a Photon 2 Tutorial created by Sudhu.](https://github.com/loopstick/Photon2_Tutorial)

This tutorial assumes that you...
* Have [VS Code installed](https://github.com/Berkeley-MDes/desinv-202/wiki/TDF-Software:-Installing)
* Have the [Particle Workbench VSCode Extension installed.](https://github.com/Berkeley-MDes/desinv-202/wiki/TDF-Software:-Installing#particle-workbench)

### Configure Particle Workbench for your device

<!--**Note:** these primers repeatedly refer to the _Command Palette_, which can be exposed in VS Code with the `command-shift-p` / `control-shift-p` key combo-->

1. Open VS Code
1. Use `command-shift-p` / `control-shift-p` to expose the command palette in VS Code.
1. Type `Configure Project for Device`, then click this option after it has popped up in the palette
1. Select your device OS (as of this writing, the current stable revision is `OS@5.4.1`; you'll want to make sure you see `p2` in the list).  The newest should appear at the top of the list.  Hit `enter`.
1. select your device (`p2`) and hit `enter`.
1. You will be prompted to enter in your device ID.  If you do not know your device ID, you can obtain it either by following the instructions [here](https://github.com/Berkeley-MDes/desinv-202/wiki/Particle:-claim-your-device), or typing `particle identify` into the terminal in Particle Workbench.  Copy/paste the device ID into this field, then hit `enter`.

---

### Building in VS Code via Particle Workbench

There are two main types of builds you can author with the Particle Workbench: Local builds and Cloud-based builds. <br>
Particle.io offers some step-by-step tutorials for both:

– [Local building and flashing](https://docs.particle.io/getting-started/developer-tools/workbench/#local-build-and-flash)

– [Cloud-based building and flashing](https://docs.particle.io/getting-started/developer-tools/workbench/#cloud-build-and-flash)

– [Build in the cloud and flash locally](https://docs.particle.io/getting-started/developer-tools/workbench/#cloud-build-and-flash-locally)

---

### Flashing applications with the Particle Web IDE

You can also build applications in the browser with the Particle Web IDE.

– [Getting started information regarding the Web IDE](https://docs.particle.io/getting-started/developer-tools/build/)

– [The Web IDE itself](https://build.particle.io/build/)