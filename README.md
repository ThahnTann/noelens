<p align="right"><sub>English · <a href="README.vi.md">Tiếng Việt</a></sub></p>

# Noelens

A 3D Christmas photo album you send as a link. The names of the people in it wind into a tree, their photos
circle around it, and the star at the top lights up on the high point of the song.

**[Open the album](https://noelens-demo.demsao.workers.dev/)** · [Full video, 1080p](https://noelens-demo.demsao.workers.dev/demo.mp4)

![Ribbons of names build the tree, then it bursts into photos](images/demo.avif)

Try it with your own names by adding them to the link:
[`?names=An,Bình`](https://noelens-demo.demsao.workers.dev/?names=An,Bình). The pictures in this demo are drawn samples.

| | |
| --- | --- |
| ![The tree with its name ribbons, baubles, gifts and snowman](images/tree.webp) | ![Photos fly across the screen after the tree bursts](images/burst.webp) |
| Drag to turn the tree, scroll or pinch to zoom | Double-tap to burst the tree, tap a photo to view it |

## How it is made

Three.js and Vite, with shaders written in GLSL. Leaves, lights, snow, gifts and the snowman are all points of light.
Phones use fewer points, and the resolution drops by itself when a machine cannot keep up.

## About this repository

It holds the introduction and pictures only. The source code is private. See [LICENSE](LICENSE).
