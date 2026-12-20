# Sainte-Aurélie Cathedral · 聖アウレリア大聖堂

[Blender scene](Sainte-Aurelie.blend) · [4,800 × 3,200 PNG](Sainte-Aurelie.png) · [Offline gallery](index.html) · [Sources](SOURCES.md) · [CC0 1.0](LICENSE)

[![West towers, flying buttresses and the raised garden of Sainte-Aurélie](preview.jpg)](Sainte-Aurelie.png)

Sainte-Aurélie is a fictional Gothic cathedral inspired by the twin spires of Cologne Cathedral. Follow the spiral stair up to a garden above the cloister, or look east along the flying buttresses to five radiating chapels. The model measures about 159 m from the front stair to the apse. The crosses reach 82 m above the square.

## Open the scene

1. Open **Sainte-Aurelie.blend** in Blender 4.5 LTS. All 60 images, including both skies, are packed. The scene runs without add-ons, external scripts or a network connection.
2. Set the current frame to **1–18** to select a still camera. Press **Numpad 0** to toggle the camera view and **F12** to render with Cycles. For a quick test, set the resolution scale to 25% for 1,200 × 800 pixels.
3. To browse the finished images, open **index.html** locally. Use the arrow keys or swipe to change views. Click to zoom to full size, drag to pan and press Esc to fit.

The Blender file is about 240 MiB. A Git checkout uses [Git LFS](https://git-lfs.com/) for this file. If the file is only a few lines of text, run `git lfs pull` from the repository with Git LFS installed. The standalone release ZIP includes the actual file.

## Editing

The 9,437 mesh objects share 554 meshes, with 8,102,111 triangles counted once per mesh. The exterior, belfries, cloister and garden are modeled. The nave interior is outside the scope of the scene. The stained glass is shaded for exterior views.

Search for **Proxy** in the Outliner to find six low-poly sculptures used in 258 places. Edit a shared mesh to update every instance. To change just one, make its mesh single-user first. The eagle on the fountain has a bronze material override. The two eagles on the steps use stone. The carved tympana, door reliefs and gargoyles have their own detailed geometry.

## 日本語ガイド

ケルン大聖堂の双塔をモチーフにした架空の聖堂です。正面階段から後陣まで約159 m、広場から十字架の先端まで約82 mあります。外観、鐘楼、回廊、庭園を収録しています。身廊の内部は制作範囲外です。ステンドグラスは外から見たときの彩色と反射を表現しています。

1. **Sainte-Aurelie.blend** を Blender 4.5 LTS で開きます。空を含む画像60点は埋め込み済みで、追加の素材やスクリプトは不要です。Git で取得したファイルが数行のテキストの場合は、Git LFS を導入した環境で `git lfs pull` を実行してください。配布用 ZIP には約240 MiB の実ファイルを収録しています。
2. **フレーム 1〜18** で静止画の構図を選びます。テンキー **0** でカメラ表示に切り替え、**F12** で描画します。試し描きには解像度を25%に下げると便利です。
3. 画像は **index.html** で一覧できます。左右キーまたはスワイプで切り替え、クリックで原寸表示、ドラッグで移動、Esc で全体表示に戻ります。

彫像は独自制作の簡易メッシュ6種を258か所で共有しています。アウトライナーで **Proxy** を検索すると見つかります。同じ像をまとめて変更するときは共有メッシュを編集し、1体だけ変更するときは先にメッシュをシングルユーザー化してください。階段の石の鷲と噴水の青銅の鷲は形状を共有しています。扉口の浮彫り、青銅扉の動物紋、翼竜には細部まで立体化したメッシュを使いました。

## Cameras · 構図

| Frame | View | Frame | View |
| ---: | --- | ---: | --- |
| 01 | [Cathedral overview · 全景](Sainte-Aurelie.png) | 10 | [Openwork spires · 双塔](views/spires.png) |
| 02 | [Towers from the square · 広場](views/plaza.png) | 11 | [Belfry gargoyle · 翼竜](views/wyvern.png) |
| 03 | [West portals · 西正面](views/parvis.png) | 12 | [Flying buttresses · 飛梁](views/flying.png) |
| 04 | [Central portal · 中央扉口](views/portal.png) | 13 | [Spiral stair · 螺旋階段](views/spiral.png) |
| 05 | [Bronze doors · 青銅扉](views/doors.png) | 14 | [Raised garden · 空中庭園](views/parterre.png) |
| 06 | [The Blessing · 祝福](views/tympanum.png) | 15 | [Garden fountain · 噴水](views/fountain.png) |
| 07 | [The Canticle · 讃歌](views/canticle.png) | 16 | [Cloister · 回廊](views/gallery.png) |
| 08 | [The Offering · 奉献](views/founders.png) | 17 | [Crossing tower · 交差塔](views/crossing.png) |
| 09 | [West rose window · 薔薇窓](views/rose.png) | 18 | [Radiating chapels · 東端の礼拝堂](views/chevet.png) |

## Creation and license · 制作とライセンス

Created with Sculta and Blender, with AI assistance from OpenAI Codex. The stained glass and relief designs used OpenAI image generation. The final views are Blender Cycles renders. [SOURCES.md](SOURCES.md) lists the CC0 material, vegetation and sky assets from Poly Haven and describes how the artwork was made.

The scene, images and gallery are offered under [CC0 1.0 Universal](LICENSE) to the extent of the publisher’s rights. Commercial use, modification and redistribution are welcome. Attribution is optional.

制作には Sculta、Blender、OpenAI Codex を使いました。ステンドグラスと浮彫りの図案には OpenAI の画像生成を使用し、完成画像は Cycles で描画しました。Poly Haven の CC0 素材と制作方法は[出典一覧](SOURCES.md)に記載しています。

公開者が権利を持つ範囲で、シーン、画像、ギャラリーを [CC0 1.0 全世界](LICENSE) で提供します。商用利用、改変、再配布が可能で、クレジットの表示は任意です。
