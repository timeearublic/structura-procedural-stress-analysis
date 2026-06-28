# STRUCTURA – Procedural Stress Analysis

STRUCTURA is a Houdini Digital Asset developed as part of my master's thesis, **Designing with Structural Feedback: Interactive Stress Visualisation for Procedural Destruction Workflows**.

The tool provides structural feedback before running a full destruction simulation. It analyses pre-fractured structures under gravity, evaluates how loads travel through the connections between pieces, and visualises potential weak areas using interactive heatmaps. STRUCTURA analyses four type of forces that are compared against material resistance values to produce a combined structural score. Areas experiencing higher stress are highlighted as potential failure points, helping artists identify where a structure may require additional support.

> **Note:** STRUCTURA is an artist-oriented approximation designed for game-development and destruction workflows. It is not an engineering-grade structural solver or a replacement for Finite Element Analysis. FEM was the main reference.

## How to Use the Tool

STRUCTURA can be used as a pre-simulation structural check while creating destructible environments.

1. Install the included Houdini Digital Asset.
2. Connect the STRUCTURA node to the geometry.
3. Adjust the fracture settings, such as chunk size, scatter amount, fracture type, and seed.
4. Choose a visualisation mode to inspect the structure.
5. Modify or remove parts of the structure to observe how the loads are redistributed.

### Visualisation Modes

The tool provides several modes for inspecting the analysed structure:

- Fractured geometry
- Structural stress
- Predicted failure points
- Load propagation
- Grounded and supported pieces
- Structural connections

## Thesis Results

STRUCTURA was evaluated through two iterative testing cycles. The evaluation showed that participants could use the visual feedback to identify weak areas, understand how loads travelled through a structure, and make changes intended to improve its stability.

The results also indicated that:

- The visual heatmaps made structural information easier to interpret.
- Users could identify possible failure areas without running repeated physics simulations.
- The tool was accessible to participants with different levels of Houdini experience.
- Interactive feedback supported experimentation with different structural configurations.
- Performance was suitable for normal use, although very high fracture counts increased calculation time.
- Clear communication of the tool's assumptions and limitations was important for maintaining user trust.

The research concluded that artist-accessible structural feedback can support procedural destruction workflows by providing useful information earlier in the asset-creation process.

## Current Limitations

- The analysis currently focuses on gravity-based loads.
- Material resistance values are primarily designed around concrete.
- The results provide structurally plausible guidance rather than engineering-grade accuracy.
- High fracture counts can significantly increase processing time.
- The current version operates inside Houdini and is not directly integrated into a game engine.
- The structural preview should support, rather than replace, final RBD simulation testing.

## Repository Contents

- **STRUCTURA/** – Houdini Digital Asset and supporting files.
- **Thesis – Designing with Structural Feedback.pdf** – Full research, development process, testing, results, and discussion.
