### Install the Particle toolchain:

1. open up VS Code
1. open Particle Workbench
1. click on "Install toolchain"
1. click the topmost deviceOS revision (includes p2 which stands for Photon2)
1. click "ok"

### Project setup:

1. type command-shift-p
1. type "particle" and navigate to the option labeled "Particle: Create New Project"
1. locate an area on your project to install the project folder structure
1. select "Choose project's parent folder"
1. a dialog will pop up asking you for the project name
1. enter project name, then type `enter`
1. (navigate to 'ok', then) type enter
1. using the explorer panel, open up the `/src` directory to expose the contents of the `.ino` file, and select it
1. edit your `.ino` file (i.e., write your application)

### Compiling / Flashing:

<img width="257" alt="Screen Shot 2023-08-07 at 10 23 01 AM" src="https://github.com/Berkeley-MDes/desinv-202/assets/2237372/818081de-8842-434a-b1d9-7cabc91ca61b"><br>

1. locate the verify icon (checkmark) at the top right of the screen
1. click on "verify" to verify that the code has no errors
1. if you get errors, please rectify these, then try again
1. once your code has been verified, click on the "flash project" icon (lightning bolt icon)
1. refer to [this article](https://docs.particle.io/troubleshooting/led/photon/) regarding the various states you can put your Photon 2 into