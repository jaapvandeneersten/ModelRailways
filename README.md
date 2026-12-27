# From a Little Oval to Valkenau

[Run the simulations](https://jaapvandeneersten.github.io/ModelRailways/) · [Watch the film](https://www.youtube.com/watch?v=05loJwxVd5A)

An N scale railway designed with AI, from a four-metre station to a 3.80 m layout with a staging yard 70 mm below the station. The original film and the evolving layout have independent links.

| Start here | What to try |
| --- | --- |
| [Film layout](https://jaapvandeneersten.github.io/ModelRailways/film.html#video) | Choose **Follow a train** in the camera menu. F toggles cinema view. |
| [Shunting](https://jaapvandeneersten.github.io/ModelRailways/film.html#shunting) | Start with the arrival of G 63. Use **Drop off** or **Pick up** to inspect a move. |
| [Current layout](https://jaapvandeneersten.github.io/ModelRailways/valkenau.html) | Switch between **Scenery**, **All tracks** and **S70 only** (staging tracks and ramps). |
| [Camera experiment](https://jaapvandeneersten.github.io/ModelRailways/camera.html) | Simulated signals, obstacles and a noisy image. This experiment uses a virtual camera. |
| [Track plan](https://jaapvandeneersten.github.io/ModelRailways/track-plan.html) | Inspect the gradients alongside the [PDF](Valkenau-S70.pdf) and [DXF and CSV files](Valkenau-S70.zip). |
| [Track editor](https://jaapvandeneersten.github.io/ModelRailways/track-editor.html) | Download the sample JSON on the home page. Use **Open** to import it and **Save** to save a copy. The sample is an earlier upper-level design. |
| [Grade calculator](https://jaapvandeneersten.github.io/ModelRailways/grades.html) | Compare alternative grades on an earlier set of curves. Export the table as CSV. |

The plans are design studies. Check the geometry, coupling behaviour, clearances and gradients on a test board before construction.

## Running and updating

Use a modern browser with WebGL for the 3D views. To run locally, open index.html or run `python3 -m http.server 8080 --bind 127.0.0.1` in this folder and visit http://127.0.0.1:8080/. No build step or external dependencies.

Use English for all public text, including control labels, help, live announcements, exported files and plans. Keep the place names Valkenau and Bergheim.

GitHub Pages serves the root of main. Keep the existing URLs stable. Test changes on a branch, then merge into main to publish. Preserve the two film fragment links when updating the original simulation. Keep video masters, sound files, personal notes and credentials outside the published folder.

## Credits

Created by Jaap van den Eersten. The station was inspired by the [passenger station and yard design from Model Railroad Designs](https://www.youtube.com/watch?v=0h9eBIwS4_8). This is an independent project.

The original software is available under the [MIT License](LICENSE). The licence does not cover the video, images, railway plans, third-party works or trademarks.
