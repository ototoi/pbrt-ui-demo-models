# Sainte-Aurélie Cathedral

[Blender scene](Sainte-Aurelie.blend) · [4,800 × 3,200 PNG](Sainte-Aurelie.png) · [Offline gallery](index.html) · [Sources](SOURCES.md) · [CC0 1.0](LICENSE)

[![West towers, flying buttresses and the raised garden of Sainte-Aurélie](preview.jpg)](Sainte-Aurelie.png)

Sainte-Aurélie is a fictional Gothic cathedral inspired by the twin spires of Cologne Cathedral. Follow the spiral stair up to a garden above the cloister, or look east along the flying buttresses to five radiating chapels. The model measures about 159 m from the front stair to the apse. The crosses reach 82 m above the square.

## Open the scene

1. Open **Sainte-Aurelie.blend** in Blender 4.5 LTS. All 60 images, including both skies, are packed. The scene runs without add-ons, external scripts or a network connection.
2. Set the current frame to **1–18** to select a still camera. Press **Numpad 0** to toggle the camera view and **F12** to render with Cycles. For a quick test, set the resolution scale to 25% for 1,200 × 800 pixels.
3. To browse the finished images, open **index.html** locally. Use the arrow keys or swipe to change views. Click to zoom to full size, drag to pan and press Esc to fit.

The Blender file is about 246 MiB. A Git checkout uses [Git LFS](https://git-lfs.com/) for this file. If the file is only a few lines of text, run `git lfs pull` from the repository with Git LFS installed. The standalone release ZIP includes the actual file.

## Editing

The 9,437 mesh objects share 554 meshes, with 8,348,993 triangles counted once per mesh. The exterior, belfries, cloister and garden are modeled. The nave interior is outside the scope of the scene. The stained glass is shaded for exterior views.

Search for **Sculpture** in the Outliner to find six detailed original sculptures used in 258 places. Edit a shared mesh to update every instance. To change just one, make its mesh single-user first. The eagle on the fountain has a bronze material override. The two eagles on the steps use stone. The carved tympana, door reliefs and gargoyles have their own detailed geometry.

## Cameras

| Frame | View | Frame | View |
| ---: | --- | ---: | --- |
| 01 | [Cathedral overview](Sainte-Aurelie.png) | 10 | [Openwork spires](views/spires.png) |
| 02 | [Towers from the square](views/plaza.png) | 11 | [Belfry gargoyle](views/wyvern.png) |
| 03 | [West portals](views/parvis.png) | 12 | [Flying buttresses](views/flying.png) |
| 04 | [Central portal](views/portal.png) | 13 | [Spiral stair](views/spiral.png) |
| 05 | [Bronze doors](views/doors.png) | 14 | [Raised garden](views/parterre.png) |
| 06 | [The Blessing](views/tympanum.png) | 15 | [Garden fountain](views/fountain.png) |
| 07 | [The Canticle](views/canticle.png) | 16 | [Cloister](views/gallery.png) |
| 08 | [The Offering](views/founders.png) | 17 | [Crossing tower](views/crossing.png) |
| 09 | [West rose window](views/rose.png) | 18 | [Radiating chapels](views/chevet.png) |

## Creation and license

Created with Sculta and Blender, with AI assistance from OpenAI Codex. The stained glass and relief designs used OpenAI image generation. The final views are Blender Cycles renders. [SOURCES.md](SOURCES.md) lists the CC0 material, vegetation and sky assets from Poly Haven and describes how the artwork was made.

The scene, images and gallery are offered under [CC0 1.0 Universal](LICENSE) to the extent of the publisher’s rights. Commercial use, modification and redistribution are welcome. Attribution is optional.
