# The War Memorial Roundabout — Sheringham (Gazebo Model)

## Overview

This repository contains a Gazebo model of the War Memorial roundabout in Sheringham. The model includes an SDF scene, material definitions, meshes and textures suitable for use in Gazebo (classic) and ROS/Gazebo workflows.

## Contents

- `preview_world.sdf` — small world file showcasing the model.
- `gazebo/model.config` — Gazebo model metadata.
- `gazebo/model.sdf` — main model SDF used to spawn the model in Gazebo.
- `meshes/` — geometry files and source meshes.
- `textures/` — texture images used by the model.
- `source/` — source material files and assets.

## Installation

There are two common ways to make this model available to Gazebo:

1. Per-user installation (recommended for testing)

   - Copy the whole folder into your Gazebo models directory:

     mkdir -p ~/.gazebo/models
     cp -r /path/to/the_war_memorial_roundabout_sheringham ~/.gazebo/models/

2. Use `GAZEBO_MODEL_PATH` (recommended for development)

   - From a shell, add the model folder to `GAZEBO_MODEL_PATH`:

     export GAZEBO_MODEL_PATH=$GAZEBO_MODEL_PATH:/home/ubuntu/ardu_ws/src/ardupilot_sitl_models/Gazebo/models/the_war_memorial_roundabout_sheringham

   - To make this persistent, add the same `export` line to your `~/.bashrc` or shell profile.

## Usage

1. Launch Gazebo (classic) and insert the model from the model database if installed, or spawn directly from the SDF:

   - Using the Gazebo GUI: open Gazebo, then insert the model by name once the model path is available.

   - Using ROS (if `gazebo_ros` is available):

     rosrun gazebo_ros spawn_model -file /home/ubuntu/ardu_ws/src/ardupilot_sitl_models/Gazebo/models/the_war_memorial_roundabout_sheringham/gazebo/model.sdf -sdf -model sheringham_roundabout

   - Using `gz` CLI (Gazebo tools may differ by version):

     gz model --spawn-file=gazebo/model.sdf --model-name=sheringham_roundabout

2. Preview world

   - You can launch `preview_world.sdf` directly with Gazebo to view the model in a minimal world:

     gazebo preview_world.sdf

## File map (local)

- `preview_world.sdf` — small demo world.
- `gazebo/model.sdf` — main SDF; edit this to change links, pose, or materials.
- `gazebo/model.config` — used by Gazebo to discover the model.
- `meshes/` — contains the mesh files used by the model geometry.
- `textures/` — texture bitmaps referenced by materials.
- `source/` — original source files and material templates.

## Meshes and Materials

Meshes are stored under `meshes/` (including `meshes/source`) and materials are described in the material files under `source/` and may reference images from `textures/`. If you replace or update textures, confirm material paths in the `.mtl` and `.material` files.

## Tips & Troubleshooting

- If the model does not appear in Gazebo, ensure `GAZEBO_MODEL_PATH` includes the parent directory that contains `model.config`.
- If textures are missing (model appears gray), check the texture file paths in the material definitions and that the `textures/` folder is present.
- For scale or orientation issues, open `gazebo/model.sdf` and inspect links/poses; adjust `pose` fields as needed.

## Contributing

If you want to improve the model (better LODs, optimized meshes, or corrected textures):

1. Edit source meshes in `meshes/source`.
2. Regenerate exported meshes in `meshes/` (keep file names consistent with `model.sdf`).
3. Update materials in `source/` and test with `preview_world.sdf`.
4. Submit a PR with a short description of changes and any tools used.

## Licensing

This model does not include an explicit license file. Before using or redistributing the model, verify whether there are any licensing restrictions on the meshes/textures. If you add the model to a public repository, consider adding a `LICENSE` file describing usage terms.

## Contact / Notes

If you need help integrating this model with a specific vehicle stack or simulation setup (ArduPilot SITL, ROS launch files, etc.), tell me which stack and I can add example launch instructions.

---

Generated and added to this folder for easier testing and integration with Gazebo.
