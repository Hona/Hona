<!-- HONA // TWO-TONE 3D WEBGL HORROR README (facet normal 0 0 0 black-void shading hack!) -->

<details name="hona-os" open>
<summary><picture><img src="./assets/lab/tab-boot.svg" alt="01 // BOOT.SH"></picture></summary>
<picture>
  <source media="(max-width: 720px)" srcset="./assets/lab/screen-boot-narrow.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/lab/screen-boot-light.svg">
  <img src="./assets/lab/screen-boot-dark.svg" alt="Hona CRT Terminal">
</picture>
</details>

<details name="hona-os">
<summary><picture><img src="./assets/lab/tab-mesh.svg" alt="02 // MESH.SYS"></picture></summary>
<img src="./assets/lab/screen-mesh.svg" alt="OpenCode Mesh Topology">
</details>

<details name="hona-os">
<summary><picture><img src="./assets/lab/tab-rune.svg" alt="03 // RUNE.RS"></picture></summary>
<img src="./assets/lab/screen-rune.svg" alt="Native Rust Stack 3D CSS Cube">
</details>

<details name="hona-os">
<summary><picture><img src="./assets/lab/tab-playsrc.svg" alt="04 // PLAYSRC.BSP"></picture></summary>
<img src="./assets/lab/screen-playsrc.svg" alt="TF2 in Browser BSP Demo">
</details>

---

## DO NOT INSPECT THE TERMINAL (Interactive Two-Tone 3D WebGL Horror)

> **Controls:** Drag to orbit 360° · Zoom **into the CRT screen** · Flip **underneath the floor** · Toggle **Wireframe** in the top-right toolbar.  
> *Uses a two-tone GitHub STL shader exploit: `facet normal 0 0 0` forces pitch-black shadow materials inside a monochrome format.*

<details name="corridor" open>
<summary><b>ROOM 01 // THE TERMINAL — Inspect the desk. Spin behind the monitor. Flip the floor upside down.</b></summary>

```stl
solid room01
facet normal 0 0 1
outer loop
vertex -7 -6 0.5
vertex 7 -6 0.5
vertex 7 6.5 0.5
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -7 -6 0.5
vertex 7 6.5 0.5
vertex -7 6.5 0.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -7 6.5 0
vertex 7 6.5 0
vertex 7 -6 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -7 6.5 0
vertex 7 -6 0
vertex -7 -6 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -7 -6 0
vertex 7 -6 0
vertex 7 -6 0.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -7 -6 0
vertex 7 -6 0.5
vertex -7 -6 0.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7 6.5 0
vertex -7 6.5 0
vertex -7 6.5 0.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7 6.5 0
vertex -7 6.5 0.5
vertex 7 6.5 0.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -7 6.5 0
vertex -7 -6 0
vertex -7 -6 0.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -7 6.5 0
vertex -7 -6 0.5
vertex -7 6.5 0.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 7 -6 0
vertex 7 6.5 0
vertex 7 6.5 0.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 7 -6 0
vertex 7 6.5 0.5
vertex 7 -6 0.5
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -7 5.8 8.2
vertex -2.4 5.8 8.2
vertex -2.4 6.5 8.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -7 5.8 8.2
vertex -2.4 6.5 8.2
vertex -7 6.5 8.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -7 6.5 0.5
vertex -2.4 6.5 0.5
vertex -2.4 5.8 0.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -7 6.5 0.5
vertex -2.4 5.8 0.5
vertex -7 5.8 0.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -7 5.8 0.5
vertex -2.4 5.8 0.5
vertex -2.4 5.8 8.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -7 5.8 0.5
vertex -2.4 5.8 8.2
vertex -7 5.8 8.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.4 6.5 0.5
vertex -7 6.5 0.5
vertex -7 6.5 8.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.4 6.5 0.5
vertex -7 6.5 8.2
vertex -2.4 6.5 8.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -7 6.5 0.5
vertex -7 5.8 0.5
vertex -7 5.8 8.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -7 6.5 0.5
vertex -7 5.8 8.2
vertex -7 6.5 8.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.4 5.8 0.5
vertex -2.4 6.5 0.5
vertex -2.4 6.5 8.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.4 5.8 0.5
vertex -2.4 6.5 8.2
vertex -2.4 5.8 8.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.4 5.8 8.2
vertex 7 5.8 8.2
vertex 7 6.5 8.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.4 5.8 8.2
vertex 7 6.5 8.2
vertex 2.4 6.5 8.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.4 6.5 0.5
vertex 7 6.5 0.5
vertex 7 5.8 0.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.4 6.5 0.5
vertex 7 5.8 0.5
vertex 2.4 5.8 0.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.4 5.8 0.5
vertex 7 5.8 0.5
vertex 7 5.8 8.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.4 5.8 0.5
vertex 7 5.8 8.2
vertex 2.4 5.8 8.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7 6.5 0.5
vertex 2.4 6.5 0.5
vertex 2.4 6.5 8.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7 6.5 0.5
vertex 2.4 6.5 8.2
vertex 7 6.5 8.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.4 6.5 0.5
vertex 2.4 5.8 0.5
vertex 2.4 5.8 8.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.4 6.5 0.5
vertex 2.4 5.8 8.2
vertex 2.4 6.5 8.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 7 5.8 0.5
vertex 7 6.5 0.5
vertex 7 6.5 8.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 7 5.8 0.5
vertex 7 6.5 8.2
vertex 7 5.8 8.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.4 5.8 8.2
vertex 2.4 5.8 8.2
vertex 2.4 6.5 8.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.4 5.8 8.2
vertex 2.4 6.5 8.2
vertex -2.4 6.5 8.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.4 6.5 6.2
vertex 2.4 6.5 6.2
vertex 2.4 5.8 6.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.4 6.5 6.2
vertex 2.4 5.8 6.2
vertex -2.4 5.8 6.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.4 5.8 6.2
vertex 2.4 5.8 6.2
vertex 2.4 5.8 8.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.4 5.8 6.2
vertex 2.4 5.8 8.2
vertex -2.4 5.8 8.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.4 6.5 6.2
vertex -2.4 6.5 6.2
vertex -2.4 6.5 8.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.4 6.5 6.2
vertex -2.4 6.5 8.2
vertex 2.4 6.5 8.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.4 6.5 6.2
vertex -2.4 5.8 6.2
vertex -2.4 5.8 8.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.4 6.5 6.2
vertex -2.4 5.8 8.2
vertex -2.4 6.5 8.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.4 5.8 6.2
vertex 2.4 6.5 6.2
vertex 2.4 6.5 8.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.4 5.8 6.2
vertex 2.4 6.5 8.2
vertex 2.4 5.8 8.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -6.3 -5.4 7.6
vertex -5.4 -5.3 7.6
vertex -5.5 -4.5 7.6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -6.3 -5.4 7.6
vertex -5.5 -4.5 7.6
vertex -6.3 -4.6 7.6
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.6 -4.3 0.4
vertex -5.7 -4.2 0.4
vertex -5.7 -5 0.4
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.6 -4.3 0.4
vertex -5.7 -5 0.4
vertex -6.5 -5.1 0.4
endloop
endfacet
facet normal 0.1 -1 0
outer loop
vertex -6.5 -5.1 0.4
vertex -5.7 -5 0.4
vertex -5.4 -5.3 7.6
endloop
endfacet
facet normal 0.1 -1 0
outer loop
vertex -6.5 -5.1 0.4
vertex -5.4 -5.3 7.6
vertex -6.3 -5.4 7.6
endloop
endfacet
facet normal -0.1 1 0
outer loop
vertex -5.7 -4.2 0.4
vertex -6.6 -4.3 0.4
vertex -6.3 -4.6 7.6
endloop
endfacet
facet normal -0.1 1 0
outer loop
vertex -5.7 -4.2 0.4
vertex -6.3 -4.6 7.6
vertex -5.5 -4.5 7.6
endloop
endfacet
facet normal -1 -0.1 0
outer loop
vertex -6.6 -4.3 0.4
vertex -6.5 -5.1 0.4
vertex -6.3 -5.4 7.6
endloop
endfacet
facet normal -1 -0.1 0
outer loop
vertex -6.6 -4.3 0.4
vertex -6.3 -5.4 7.6
vertex -6.3 -4.6 7.6
endloop
endfacet
facet normal 1 0.1 0
outer loop
vertex -5.7 -5 0.4
vertex -5.7 -4.2 0.4
vertex -5.5 -4.5 7.6
endloop
endfacet
facet normal 1 0.1 0
outer loop
vertex -5.7 -5 0.4
vertex -5.5 -4.5 7.6
vertex -5.4 -5.3 7.6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.4 -5 7.6
vertex 6.2 -5.1 7.6
vertex 6.3 -4.3 7.6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.4 -5 7.6
vertex 6.3 -4.3 7.6
vertex 5.4 -4.2 7.6
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.8 -4.5 0.4
vertex 6.6 -4.6 0.4
vertex 6.6 -5.4 0.4
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.8 -4.5 0.4
vertex 6.6 -5.4 0.4
vertex 5.7 -5.3 0.4
endloop
endfacet
facet normal -0.1 -1 0
outer loop
vertex 5.7 -5.3 0.4
vertex 6.6 -5.4 0.4
vertex 6.2 -5.1 7.6
endloop
endfacet
facet normal -0.1 -1 0
outer loop
vertex 5.7 -5.3 0.4
vertex 6.2 -5.1 7.6
vertex 5.4 -5 7.6
endloop
endfacet
facet normal 0.1 1 0
outer loop
vertex 6.6 -4.6 0.4
vertex 5.8 -4.5 0.4
vertex 5.4 -4.2 7.6
endloop
endfacet
facet normal 0.1 1 0
outer loop
vertex 6.6 -4.6 0.4
vertex 5.4 -4.2 7.6
vertex 6.3 -4.3 7.6
endloop
endfacet
facet normal -1 0.1 0
outer loop
vertex 5.8 -4.5 0.4
vertex 5.7 -5.3 0.4
vertex 5.4 -5 7.6
endloop
endfacet
facet normal -1 0.1 0
outer loop
vertex 5.8 -4.5 0.4
vertex 5.4 -5 7.6
vertex 5.4 -4.2 7.6
endloop
endfacet
facet normal 1 -0.1 0
outer loop
vertex 6.6 -5.4 0.4
vertex 6.6 -4.6 0.4
vertex 6.3 -4.3 7.6
endloop
endfacet
facet normal 1 -0.1 0
outer loop
vertex 6.6 -5.4 0.4
vertex 6.3 -4.3 7.6
vertex 6.2 -5.1 7.6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4 -1.8 3.4
vertex 4 -1.8 3.4
vertex 4 2 3.4
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4 -1.8 3.4
vertex 4 2 3.4
vertex -4 2 3.4
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4 2 3
vertex 4 2 3
vertex 4 -1.8 3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4 2 3
vertex 4 -1.8 3
vertex -4 -1.8 3
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4 -1.8 3
vertex 4 -1.8 3
vertex 4 -1.8 3.4
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4 -1.8 3
vertex 4 -1.8 3.4
vertex -4 -1.8 3.4
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4 2 3
vertex -4 2 3
vertex -4 2 3.4
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4 2 3
vertex -4 2 3.4
vertex 4 2 3.4
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4 2 3
vertex -4 -1.8 3
vertex -4 -1.8 3.4
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4 2 3
vertex -4 -1.8 3.4
vertex -4 2 3.4
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 4 -1.8 3
vertex 4 2 3
vertex 4 2 3.4
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 4 -1.8 3
vertex 4 2 3.4
vertex 4 -1.8 3.4
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.7 -1.5 3
vertex -3.3 -1.5 3
vertex -3.3 -1.1 3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.7 -1.5 3
vertex -3.3 -1.1 3
vertex -3.7 -1.1 3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.7 -1.1 0.5
vertex -3.3 -1.1 0.5
vertex -3.3 -1.5 0.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.7 -1.1 0.5
vertex -3.3 -1.5 0.5
vertex -3.7 -1.5 0.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.7 -1.5 0.5
vertex -3.3 -1.5 0.5
vertex -3.3 -1.5 3
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.7 -1.5 0.5
vertex -3.3 -1.5 3
vertex -3.7 -1.5 3
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.3 -1.1 0.5
vertex -3.7 -1.1 0.5
vertex -3.7 -1.1 3
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.3 -1.1 0.5
vertex -3.7 -1.1 3
vertex -3.3 -1.1 3
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.7 -1.1 0.5
vertex -3.7 -1.5 0.5
vertex -3.7 -1.5 3
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.7 -1.1 0.5
vertex -3.7 -1.5 3
vertex -3.7 -1.1 3
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.3 -1.5 0.5
vertex -3.3 -1.1 0.5
vertex -3.3 -1.1 3
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.3 -1.5 0.5
vertex -3.3 -1.1 3
vertex -3.3 -1.5 3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.3 -1.5 3
vertex 3.7 -1.5 3
vertex 3.7 -1.1 3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.3 -1.5 3
vertex 3.7 -1.1 3
vertex 3.3 -1.1 3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.3 -1.1 0.5
vertex 3.7 -1.1 0.5
vertex 3.7 -1.5 0.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.3 -1.1 0.5
vertex 3.7 -1.5 0.5
vertex 3.3 -1.5 0.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.3 -1.5 0.5
vertex 3.7 -1.5 0.5
vertex 3.7 -1.5 3
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.3 -1.5 0.5
vertex 3.7 -1.5 3
vertex 3.3 -1.5 3
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.7 -1.1 0.5
vertex 3.3 -1.1 0.5
vertex 3.3 -1.1 3
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.7 -1.1 0.5
vertex 3.3 -1.1 3
vertex 3.7 -1.1 3
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3.3 -1.1 0.5
vertex 3.3 -1.5 0.5
vertex 3.3 -1.5 3
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3.3 -1.1 0.5
vertex 3.3 -1.5 3
vertex 3.3 -1.1 3
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.7 -1.5 0.5
vertex 3.7 -1.1 0.5
vertex 3.7 -1.1 3
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.7 -1.5 0.5
vertex 3.7 -1.1 3
vertex 3.7 -1.5 3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.7 1.3 3
vertex -3.3 1.3 3
vertex -3.3 1.7 3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.7 1.3 3
vertex -3.3 1.7 3
vertex -3.7 1.7 3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.7 1.7 0.5
vertex -3.3 1.7 0.5
vertex -3.3 1.3 0.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.7 1.7 0.5
vertex -3.3 1.3 0.5
vertex -3.7 1.3 0.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.7 1.3 0.5
vertex -3.3 1.3 0.5
vertex -3.3 1.3 3
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.7 1.3 0.5
vertex -3.3 1.3 3
vertex -3.7 1.3 3
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.3 1.7 0.5
vertex -3.7 1.7 0.5
vertex -3.7 1.7 3
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.3 1.7 0.5
vertex -3.7 1.7 3
vertex -3.3 1.7 3
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.7 1.7 0.5
vertex -3.7 1.3 0.5
vertex -3.7 1.3 3
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.7 1.7 0.5
vertex -3.7 1.3 3
vertex -3.7 1.7 3
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.3 1.3 0.5
vertex -3.3 1.7 0.5
vertex -3.3 1.7 3
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.3 1.3 0.5
vertex -3.3 1.7 3
vertex -3.3 1.3 3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.3 1.3 3
vertex 3.7 1.3 3
vertex 3.7 1.7 3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.3 1.3 3
vertex 3.7 1.7 3
vertex 3.3 1.7 3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.3 1.7 0.5
vertex 3.7 1.7 0.5
vertex 3.7 1.3 0.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.3 1.7 0.5
vertex 3.7 1.3 0.5
vertex 3.3 1.3 0.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.3 1.3 0.5
vertex 3.7 1.3 0.5
vertex 3.7 1.3 3
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.3 1.3 0.5
vertex 3.7 1.3 3
vertex 3.3 1.3 3
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.7 1.7 0.5
vertex 3.3 1.7 0.5
vertex 3.3 1.7 3
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.7 1.7 0.5
vertex 3.3 1.7 3
vertex 3.7 1.7 3
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3.3 1.7 0.5
vertex 3.3 1.3 0.5
vertex 3.3 1.3 3
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3.3 1.7 0.5
vertex 3.3 1.3 3
vertex 3.3 1.7 3
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.7 1.3 0.5
vertex 3.7 1.7 0.5
vertex 3.7 1.7 3
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.7 1.3 0.5
vertex 3.7 1.7 3
vertex 3.7 1.3 3
endloop
endfacet
facet normal 0 -0.1 1
outer loop
vertex -1.8 -1.6 3.6
vertex 1.4 -1.3 3.6
vertex 1.4 -0.2 3.7
endloop
endfacet
facet normal 0 -0.1 1
outer loop
vertex -1.8 -1.6 3.6
vertex 1.4 -0.2 3.7
vertex -1.8 -0.5 3.7
endloop
endfacet
facet normal 0 0.1 -1
outer loop
vertex -1.8 -0.5 3.5
vertex 1.4 -0.2 3.5
vertex 1.4 -1.3 3.4
endloop
endfacet
facet normal 0 0.1 -1
outer loop
vertex -1.8 -0.5 3.5
vertex 1.4 -1.3 3.4
vertex -1.8 -1.6 3.4
endloop
endfacet
facet normal 0.1 -1 -0.1
outer loop
vertex -1.8 -1.6 3.4
vertex 1.4 -1.3 3.4
vertex 1.4 -1.3 3.6
endloop
endfacet
facet normal 0.1 -1 -0.1
outer loop
vertex -1.8 -1.6 3.4
vertex 1.4 -1.3 3.6
vertex -1.8 -1.6 3.6
endloop
endfacet
facet normal -0.1 1 0.1
outer loop
vertex 1.4 -0.2 3.5
vertex -1.8 -0.5 3.5
vertex -1.8 -0.5 3.7
endloop
endfacet
facet normal -0.1 1 0.1
outer loop
vertex 1.4 -0.2 3.5
vertex -1.8 -0.5 3.7
vertex 1.4 -0.2 3.7
endloop
endfacet
facet normal -1 -0.1 0
outer loop
vertex -1.8 -0.5 3.5
vertex -1.8 -1.6 3.4
vertex -1.8 -1.6 3.6
endloop
endfacet
facet normal -1 -0.1 0
outer loop
vertex -1.8 -0.5 3.5
vertex -1.8 -1.6 3.6
vertex -1.8 -0.5 3.7
endloop
endfacet
facet normal 1 0.1 0
outer loop
vertex 1.4 -1.3 3.4
vertex 1.4 -0.2 3.5
vertex 1.4 -0.2 3.7
endloop
endfacet
facet normal 1 0.1 0
outer loop
vertex 1.4 -1.3 3.4
vertex 1.4 -0.2 3.7
vertex 1.4 -1.3 3.6
endloop
endfacet
facet normal 0.2 0 1
outer loop
vertex 1 -5.2 1.7
vertex 2.7 -4.3 1.3
vertex 1.8 -2.6 1.4
endloop
endfacet
facet normal 0.2 0 1
outer loop
vertex 1 -5.2 1.7
vertex 1.8 -2.6 1.4
vertex 0.1 -3.5 1.8
endloop
endfacet
facet normal -0.2 0 -1
outer loop
vertex 0.1 -3.5 1.6
vertex 1.8 -2.6 1.2
vertex 2.7 -4.3 1.1
endloop
endfacet
facet normal -0.2 0 -1
outer loop
vertex 0.1 -3.5 1.6
vertex 2.7 -4.3 1.1
vertex 1 -5.2 1.5
endloop
endfacet
facet normal 0.5 -0.9 0
outer loop
vertex 1 -5.2 1.5
vertex 2.7 -4.3 1.1
vertex 2.7 -4.3 1.3
endloop
endfacet
facet normal 0.5 -0.9 0
outer loop
vertex 1 -5.2 1.5
vertex 2.7 -4.3 1.3
vertex 1 -5.2 1.7
endloop
endfacet
facet normal -0.5 0.9 0
outer loop
vertex 1.8 -2.6 1.2
vertex 0.1 -3.5 1.6
vertex 0.1 -3.5 1.8
endloop
endfacet
facet normal -0.5 0.9 0
outer loop
vertex 1.8 -2.6 1.2
vertex 0.1 -3.5 1.8
vertex 1.8 -2.6 1.4
endloop
endfacet
facet normal -0.9 -0.5 0.2
outer loop
vertex 0.1 -3.5 1.6
vertex 1 -5.2 1.5
vertex 1 -5.2 1.7
endloop
endfacet
facet normal -0.9 -0.5 0.2
outer loop
vertex 0.1 -3.5 1.6
vertex 1 -5.2 1.7
vertex 0.1 -3.5 1.8
endloop
endfacet
facet normal 0.9 0.5 -0.2
outer loop
vertex 2.7 -4.3 1.1
vertex 1.8 -2.6 1.2
vertex 1.8 -2.6 1.4
endloop
endfacet
facet normal 0.9 0.5 -0.2
outer loop
vertex 2.7 -4.3 1.1
vertex 1.8 -2.6 1.4
vertex 2.7 -4.3 1.3
endloop
endfacet
facet normal 0 0.2 1
outer loop
vertex 1.1 -5.1 3.8
vertex 2.9 -4.1 3.6
vertex 2.8 -3.9 3.5
endloop
endfacet
facet normal 0 0.2 1
outer loop
vertex 1.1 -5.1 3.8
vertex 2.8 -3.9 3.5
vertex 1 -4.8 3.8
endloop
endfacet
facet normal 0 -0.2 -1
outer loop
vertex 0.9 -5.3 1.6
vertex 2.7 -4.3 1.4
vertex 2.8 -4.6 1.4
endloop
endfacet
facet normal 0 -0.2 -1
outer loop
vertex 0.9 -5.3 1.6
vertex 2.8 -4.6 1.4
vertex 1 -5.5 1.7
endloop
endfacet
facet normal 0.5 -0.9 0.1
outer loop
vertex 1 -5.5 1.7
vertex 2.8 -4.6 1.4
vertex 2.9 -4.1 3.6
endloop
endfacet
facet normal 0.5 -0.9 0.1
outer loop
vertex 1 -5.5 1.7
vertex 2.9 -4.1 3.6
vertex 1.1 -5.1 3.8
endloop
endfacet
facet normal -0.5 0.9 -0.1
outer loop
vertex 2.7 -4.3 1.4
vertex 0.9 -5.3 1.6
vertex 1 -4.8 3.8
endloop
endfacet
facet normal -0.5 0.9 -0.1
outer loop
vertex 2.7 -4.3 1.4
vertex 1 -4.8 3.8
vertex 2.8 -3.9 3.5
endloop
endfacet
facet normal -0.9 -0.5 0.1
outer loop
vertex 0.9 -5.3 1.6
vertex 1 -5.5 1.7
vertex 1.1 -5.1 3.8
endloop
endfacet
facet normal -0.9 -0.5 0.1
outer loop
vertex 0.9 -5.3 1.6
vertex 1.1 -5.1 3.8
vertex 1 -4.8 3.8
endloop
endfacet
facet normal 0.9 0.5 -0.1
outer loop
vertex 2.8 -4.6 1.4
vertex 2.7 -4.3 1.4
vertex 2.8 -3.9 3.5
endloop
endfacet
facet normal 0.9 0.5 -0.1
outer loop
vertex 2.8 -4.6 1.4
vertex 2.8 -3.9 3.5
vertex 2.9 -4.1 3.6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.4 -0.1 3.9
vertex 2.4 -0.1 3.9
vertex 2.4 2.6 3.9
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.4 -0.1 3.9
vertex 2.4 2.6 3.9
vertex -2.4 2.6 3.9
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.4 2.6 3.4
vertex 2.4 2.6 3.4
vertex 2.4 -0.1 3.4
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.4 2.6 3.4
vertex 2.4 -0.1 3.4
vertex -2.4 -0.1 3.4
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.4 -0.1 3.4
vertex 2.4 -0.1 3.4
vertex 2.4 -0.1 3.9
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.4 -0.1 3.4
vertex 2.4 -0.1 3.9
vertex -2.4 -0.1 3.9
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.4 2.6 3.4
vertex -2.4 2.6 3.4
vertex -2.4 2.6 3.9
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.4 2.6 3.4
vertex -2.4 2.6 3.9
vertex 2.4 2.6 3.9
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.4 2.6 3.4
vertex -2.4 -0.1 3.4
vertex -2.4 -0.1 3.9
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.4 2.6 3.4
vertex -2.4 -0.1 3.9
vertex -2.4 2.6 3.9
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.4 -0.1 3.4
vertex 2.4 2.6 3.4
vertex 2.4 2.6 3.9
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.4 -0.1 3.4
vertex 2.4 2.6 3.9
vertex 2.4 -0.1 3.9
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.4 -0.1 7.6
vertex 2.4 -0.1 7.6
vertex 2.4 2.6 7.6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.4 -0.1 7.6
vertex 2.4 2.6 7.6
vertex -2.4 2.6 7.6
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.4 2.6 7.2
vertex 2.4 2.6 7.2
vertex 2.4 -0.1 7.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.4 2.6 7.2
vertex 2.4 -0.1 7.2
vertex -2.4 -0.1 7.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.4 -0.1 7.2
vertex 2.4 -0.1 7.2
vertex 2.4 -0.1 7.6
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.4 -0.1 7.2
vertex 2.4 -0.1 7.6
vertex -2.4 -0.1 7.6
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.4 2.6 7.2
vertex -2.4 2.6 7.2
vertex -2.4 2.6 7.6
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.4 2.6 7.2
vertex -2.4 2.6 7.6
vertex 2.4 2.6 7.6
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.4 2.6 7.2
vertex -2.4 -0.1 7.2
vertex -2.4 -0.1 7.6
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.4 2.6 7.2
vertex -2.4 -0.1 7.6
vertex -2.4 2.6 7.6
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.4 -0.1 7.2
vertex 2.4 2.6 7.2
vertex 2.4 2.6 7.6
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.4 -0.1 7.2
vertex 2.4 2.6 7.6
vertex 2.4 -0.1 7.6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.4 -0.1 7.2
vertex -1.9 -0.1 7.2
vertex -1.9 2.6 7.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.4 -0.1 7.2
vertex -1.9 2.6 7.2
vertex -2.4 2.6 7.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.4 2.6 3.9
vertex -1.9 2.6 3.9
vertex -1.9 -0.1 3.9
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.4 2.6 3.9
vertex -1.9 -0.1 3.9
vertex -2.4 -0.1 3.9
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.4 -0.1 3.9
vertex -1.9 -0.1 3.9
vertex -1.9 -0.1 7.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.4 -0.1 3.9
vertex -1.9 -0.1 7.2
vertex -2.4 -0.1 7.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.9 2.6 3.9
vertex -2.4 2.6 3.9
vertex -2.4 2.6 7.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.9 2.6 3.9
vertex -2.4 2.6 7.2
vertex -1.9 2.6 7.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.4 2.6 3.9
vertex -2.4 -0.1 3.9
vertex -2.4 -0.1 7.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.4 2.6 3.9
vertex -2.4 -0.1 7.2
vertex -2.4 2.6 7.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.9 -0.1 3.9
vertex -1.9 2.6 3.9
vertex -1.9 2.6 7.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.9 -0.1 3.9
vertex -1.9 2.6 7.2
vertex -1.9 -0.1 7.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2 -0.1 7.2
vertex 2.4 -0.1 7.2
vertex 2.4 2.6 7.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2 -0.1 7.2
vertex 2.4 2.6 7.2
vertex 2 2.6 7.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2 2.6 3.9
vertex 2.4 2.6 3.9
vertex 2.4 -0.1 3.9
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2 2.6 3.9
vertex 2.4 -0.1 3.9
vertex 2 -0.1 3.9
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2 -0.1 3.9
vertex 2.4 -0.1 3.9
vertex 2.4 -0.1 7.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2 -0.1 3.9
vertex 2.4 -0.1 7.2
vertex 2 -0.1 7.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.4 2.6 3.9
vertex 2 2.6 3.9
vertex 2 2.6 7.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.4 2.6 3.9
vertex 2 2.6 7.2
vertex 2.4 2.6 7.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2 2.6 3.9
vertex 2 -0.1 3.9
vertex 2 -0.1 7.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2 2.6 3.9
vertex 2 -0.1 7.2
vertex 2 2.6 7.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.4 -0.1 3.9
vertex 2.4 2.6 3.9
vertex 2.4 2.6 7.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.4 -0.1 3.9
vertex 2.4 2.6 7.2
vertex 2.4 -0.1 7.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2 2.2 7.2
vertex 2 2.2 7.2
vertex 2 2.6 7.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2 2.2 7.2
vertex 2 2.6 7.2
vertex -2 2.6 7.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2 2.6 3.9
vertex 2 2.6 3.9
vertex 2 2.2 3.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2 2.6 3.9
vertex 2 2.2 3.9
vertex -2 2.2 3.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2 2.2 3.9
vertex 2 2.2 3.9
vertex 2 2.2 7.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2 2.2 3.9
vertex 2 2.2 7.2
vertex -2 2.2 7.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2 2.6 3.9
vertex -2 2.6 3.9
vertex -2 2.6 7.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2 2.6 3.9
vertex -2 2.6 7.2
vertex 2 2.6 7.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2 2.6 3.9
vertex -2 2.2 3.9
vertex -2 2.2 7.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2 2.6 3.9
vertex -2 2.2 7.2
vertex -2 2.6 7.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2 2.2 3.9
vertex 2 2.6 3.9
vertex 2 2.6 7.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2 2.2 3.9
vertex 2 2.6 7.2
vertex 2 2.2 7.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.5 2.6 6.7
vertex 1.5 2.6 6.7
vertex 1.5 3.8 6.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.5 2.6 6.7
vertex 1.5 3.8 6.7
vertex -1.5 3.8 6.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.5 3.8 4.2
vertex 1.5 3.8 4.2
vertex 1.5 2.6 4.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.5 3.8 4.2
vertex 1.5 2.6 4.2
vertex -1.5 2.6 4.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.5 2.6 4.2
vertex 1.5 2.6 4.2
vertex 1.5 2.6 6.7
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.5 2.6 4.2
vertex 1.5 2.6 6.7
vertex -1.5 2.6 6.7
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.5 3.8 4.2
vertex -1.5 3.8 4.2
vertex -1.5 3.8 6.7
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.5 3.8 4.2
vertex -1.5 3.8 6.7
vertex 1.5 3.8 6.7
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.5 3.8 4.2
vertex -1.5 2.6 4.2
vertex -1.5 2.6 6.7
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.5 3.8 4.2
vertex -1.5 2.6 6.7
vertex -1.5 3.8 6.7
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.5 2.6 4.2
vertex 1.5 3.8 4.2
vertex 1.5 3.8 6.7
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.5 2.6 4.2
vertex 1.5 3.8 6.7
vertex 1.5 2.6 6.7
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -0.9 0.4 6.4
vertex 0.7 0.4 6.6
vertex 0.7 1.8 6.7
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -0.9 0.4 6.4
vertex 0.7 1.8 6.7
vertex -0.9 1.8 6.5
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -0.8 1.9 5.9
vertex 0.7 1.9 6.1
vertex 0.7 0.5 5.9
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -0.8 1.9 5.9
vertex 0.7 0.5 5.9
vertex -0.8 0.5 5.8
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -0.8 0.5 5.8
vertex 0.7 0.5 5.9
vertex 0.7 0.4 6.6
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -0.8 0.5 5.8
vertex 0.7 0.4 6.6
vertex -0.9 0.4 6.4
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 0.7 1.9 6.1
vertex -0.8 1.9 5.9
vertex -0.9 1.8 6.5
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 0.7 1.9 6.1
vertex -0.9 1.8 6.5
vertex 0.7 1.8 6.7
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -0.8 1.9 5.9
vertex -0.8 0.5 5.8
vertex -0.9 0.4 6.4
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -0.8 1.9 5.9
vertex -0.9 0.4 6.4
vertex -0.9 1.8 6.5
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 0.7 0.5 5.9
vertex 0.7 1.9 6.1
vertex 0.7 1.8 6.7
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 0.7 0.5 5.9
vertex 0.7 1.8 6.7
vertex 0.7 0.4 6.6
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -0.8 1.1 6.1
vertex 0.7 1.1 6.3
vertex 0.6 1.8 6.3
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -0.8 1.1 6.1
vertex 0.6 1.8 6.3
vertex -0.8 1.8 6.2
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -0.7 1.9 4.8
vertex 0.8 1.9 5
vertex 0.8 1.2 4.9
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -0.7 1.9 4.8
vertex 0.8 1.2 4.9
vertex -0.6 1.2 4.7
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -0.6 1.2 4.7
vertex 0.8 1.2 4.9
vertex 0.7 1.1 6.3
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -0.6 1.2 4.7
vertex 0.7 1.1 6.3
vertex -0.8 1.1 6.1
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 0.8 1.9 5
vertex -0.7 1.9 4.8
vertex -0.8 1.8 6.2
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 0.8 1.9 5
vertex -0.8 1.8 6.2
vertex 0.6 1.8 6.3
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -0.7 1.9 4.8
vertex -0.6 1.2 4.7
vertex -0.8 1.1 6.1
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -0.7 1.9 4.8
vertex -0.8 1.1 6.1
vertex -0.8 1.8 6.2
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 0.8 1.2 4.9
vertex 0.8 1.9 5
vertex 0.6 1.8 6.3
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 0.8 1.2 4.9
vertex 0.6 1.8 6.3
vertex 0.7 1.1 6.3
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -0.9 0.5 6
vertex -0.6 0.5 6
vertex -0.6 1.4 6.1
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -0.9 0.5 6
vertex -0.6 1.4 6.1
vertex -0.9 1.4 6.1
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -0.7 1.5 5
vertex -0.4 1.5 5.1
vertex -0.4 0.6 5
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -0.7 1.5 5
vertex -0.4 0.6 5
vertex -0.7 0.6 4.9
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -0.7 0.6 4.9
vertex -0.4 0.6 5
vertex -0.6 0.5 6
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -0.7 0.6 4.9
vertex -0.6 0.5 6
vertex -0.9 0.5 6
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex -0.4 1.5 5.1
vertex -0.7 1.5 5
vertex -0.9 1.4 6.1
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex -0.4 1.5 5.1
vertex -0.9 1.4 6.1
vertex -0.6 1.4 6.1
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -0.7 1.5 5
vertex -0.7 0.6 4.9
vertex -0.9 0.5 6
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -0.7 1.5 5
vertex -0.9 0.5 6
vertex -0.9 1.4 6.1
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex -0.4 0.6 5
vertex -0.4 1.5 5.1
vertex -0.6 1.4 6.1
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex -0.4 0.6 5
vertex -0.6 1.4 6.1
vertex -0.6 0.5 6
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex 0.4 0.5 6.1
vertex 0.7 0.5 6.2
vertex 0.7 1.4 6.3
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex 0.4 0.5 6.1
vertex 0.7 1.4 6.3
vertex 0.4 1.4 6.2
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex 0.6 1.5 5.2
vertex 0.8 1.5 5.2
vertex 0.9 0.6 5.1
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex 0.6 1.5 5.2
vertex 0.9 0.6 5.1
vertex 0.6 0.6 5.1
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex 0.6 0.6 5.1
vertex 0.9 0.6 5.1
vertex 0.7 0.5 6.2
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex 0.6 0.6 5.1
vertex 0.7 0.5 6.2
vertex 0.4 0.5 6.1
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 0.8 1.5 5.2
vertex 0.6 1.5 5.2
vertex 0.4 1.4 6.2
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 0.8 1.5 5.2
vertex 0.4 1.4 6.2
vertex 0.7 1.4 6.3
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex 0.6 1.5 5.2
vertex 0.6 0.6 5.1
vertex 0.4 0.5 6.1
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex 0.6 1.5 5.2
vertex 0.4 0.5 6.1
vertex 0.4 1.4 6.2
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 0.9 0.6 5.1
vertex 0.8 1.5 5.2
vertex 0.7 1.4 6.3
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 0.9 0.6 5.1
vertex 0.7 1.4 6.3
vertex 0.7 0.5 6.2
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -0.2 0.4 6
vertex 0.1 0.4 6
vertex 0.1 1.2 6.1
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -0.2 0.4 6
vertex 0.1 1.2 6.1
vertex -0.2 1.2 6
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -0.1 1.2 5.4
vertex 0.1 1.2 5.4
vertex 0.1 0.4 5.3
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -0.1 1.2 5.4
vertex 0.1 0.4 5.3
vertex -0.1 0.4 5.3
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -0.1 0.4 5.3
vertex 0.1 0.4 5.3
vertex 0.1 0.4 6
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -0.1 0.4 5.3
vertex 0.1 0.4 6
vertex -0.2 0.4 6
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 0.1 1.2 5.4
vertex -0.1 1.2 5.4
vertex -0.2 1.2 6
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 0.1 1.2 5.4
vertex -0.2 1.2 6
vertex 0.1 1.2 6.1
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -0.1 1.2 5.4
vertex -0.1 0.4 5.3
vertex -0.2 0.4 6
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -0.1 1.2 5.4
vertex -0.2 0.4 6
vertex -0.2 1.2 6
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 0.1 0.4 5.3
vertex 0.1 1.2 5.4
vertex 0.1 1.2 6.1
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 0.1 0.4 5.3
vertex 0.1 1.2 6.1
vertex 0.1 0.4 6
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -0.7 0.5 5.3
vertex -0.1 0.5 5.4
vertex -0.1 1 5.4
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -0.7 0.5 5.3
vertex -0.1 1 5.4
vertex -0.7 1 5.4
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -0.7 1 5.1
vertex -0.1 1 5.2
vertex -0.1 0.5 5.1
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -0.7 1 5.1
vertex -0.1 0.5 5.1
vertex -0.7 0.5 5.1
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -0.7 0.5 5.1
vertex -0.1 0.5 5.1
vertex -0.1 0.5 5.4
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -0.7 0.5 5.1
vertex -0.1 0.5 5.4
vertex -0.7 0.5 5.3
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex -0.1 1 5.2
vertex -0.7 1 5.1
vertex -0.7 1 5.4
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex -0.1 1 5.2
vertex -0.7 1 5.4
vertex -0.1 1 5.4
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -0.7 1 5.1
vertex -0.7 0.5 5.1
vertex -0.7 0.5 5.3
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -0.7 1 5.1
vertex -0.7 0.5 5.3
vertex -0.7 1 5.4
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex -0.1 0.5 5.1
vertex -0.1 1 5.2
vertex -0.1 1 5.4
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex -0.1 0.5 5.1
vertex -0.1 1 5.4
vertex -0.1 0.5 5.4
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex 0.2 0.5 5.4
vertex 0.7 0.5 5.5
vertex 0.7 1 5.5
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex 0.2 0.5 5.4
vertex 0.7 1 5.5
vertex 0.2 1 5.5
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex 0.2 1 5.2
vertex 0.8 1 5.3
vertex 0.8 0.5 5.2
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex 0.2 1 5.2
vertex 0.8 0.5 5.2
vertex 0.2 0.5 5.2
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex 0.2 0.5 5.2
vertex 0.8 0.5 5.2
vertex 0.7 0.5 5.5
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex 0.2 0.5 5.2
vertex 0.7 0.5 5.5
vertex 0.2 0.5 5.4
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 0.8 1 5.3
vertex 0.2 1 5.2
vertex 0.2 1 5.5
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 0.8 1 5.3
vertex 0.2 1 5.5
vertex 0.7 1 5.5
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex 0.2 1 5.2
vertex 0.2 0.5 5.2
vertex 0.2 0.5 5.4
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex 0.2 1 5.2
vertex 0.2 0.5 5.4
vertex 0.2 1 5.5
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 0.8 0.5 5.2
vertex 0.8 1 5.3
vertex 0.7 1 5.5
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 0.8 0.5 5.2
vertex 0.7 1 5.5
vertex 0.7 0.5 5.5
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -0.5 0.5 4.7
vertex 0.6 0.5 4.9
vertex 0.6 1.3 4.9
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -0.5 0.5 4.7
vertex 0.6 1.3 4.9
vertex -0.5 1.3 4.8
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -0.4 1.4 4.5
vertex 0.7 1.4 4.7
vertex 0.7 0.5 4.6
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -0.4 1.4 4.5
vertex 0.7 0.5 4.6
vertex -0.4 0.5 4.4
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -0.4 0.5 4.4
vertex 0.7 0.5 4.6
vertex 0.6 0.5 4.9
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -0.4 0.5 4.4
vertex 0.6 0.5 4.9
vertex -0.5 0.5 4.7
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 0.7 1.4 4.7
vertex -0.4 1.4 4.5
vertex -0.5 1.3 4.8
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 0.7 1.4 4.7
vertex -0.5 1.3 4.8
vertex 0.6 1.3 4.9
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -0.4 1.4 4.5
vertex -0.4 0.5 4.4
vertex -0.5 0.5 4.7
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -0.4 1.4 4.5
vertex -0.5 0.5 4.7
vertex -0.5 1.3 4.8
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 0.7 0.5 4.6
vertex 0.7 1.4 4.7
vertex 0.6 1.3 4.9
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 0.7 0.5 4.6
vertex 0.6 1.3 4.9
vertex 0.6 0.5 4.9
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -0.5 0.8 5.2
vertex -0.3 0.8 5.2
vertex -0.3 1.4 5.2
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -0.5 0.8 5.2
vertex -0.3 1.4 5.2
vertex -0.6 1.4 5.2
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -0.5 1.4 4.6
vertex -0.3 1.4 4.7
vertex -0.3 0.8 4.6
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -0.5 1.4 4.6
vertex -0.3 0.8 4.6
vertex -0.5 0.8 4.6
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -0.5 0.8 4.6
vertex -0.3 0.8 4.6
vertex -0.3 0.8 5.2
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -0.5 0.8 4.6
vertex -0.3 0.8 5.2
vertex -0.5 0.8 5.2
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex -0.3 1.4 4.7
vertex -0.5 1.4 4.6
vertex -0.6 1.4 5.2
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex -0.3 1.4 4.7
vertex -0.6 1.4 5.2
vertex -0.3 1.4 5.2
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -0.5 1.4 4.6
vertex -0.5 0.8 4.6
vertex -0.5 0.8 5.2
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -0.5 1.4 4.6
vertex -0.5 0.8 5.2
vertex -0.6 1.4 5.2
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex -0.3 0.8 4.6
vertex -0.3 1.4 4.7
vertex -0.3 1.4 5.2
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex -0.3 0.8 4.6
vertex -0.3 1.4 5.2
vertex -0.3 0.8 5.2
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex 0.4 0.8 5.3
vertex 0.6 0.8 5.3
vertex 0.6 1.4 5.4
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex 0.4 0.8 5.3
vertex 0.6 1.4 5.4
vertex 0.4 1.4 5.3
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex 0.5 1.4 4.8
vertex 0.7 1.4 4.8
vertex 0.7 0.8 4.7
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex 0.5 1.4 4.8
vertex 0.7 0.8 4.7
vertex 0.5 0.8 4.7
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex 0.5 0.8 4.7
vertex 0.7 0.8 4.7
vertex 0.6 0.8 5.3
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex 0.5 0.8 4.7
vertex 0.6 0.8 5.3
vertex 0.4 0.8 5.3
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 0.7 1.4 4.8
vertex 0.5 1.4 4.8
vertex 0.4 1.4 5.3
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 0.7 1.4 4.8
vertex 0.4 1.4 5.3
vertex 0.6 1.4 5.4
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex 0.5 1.4 4.8
vertex 0.5 0.8 4.7
vertex 0.4 0.8 5.3
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex 0.5 1.4 4.8
vertex 0.4 0.8 5.3
vertex 0.4 1.4 5.3
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 0.7 0.8 4.7
vertex 0.7 1.4 4.8
vertex 0.6 1.4 5.4
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 0.7 0.8 4.7
vertex 0.6 1.4 5.4
vertex 0.6 0.8 5.3
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.7 1 6
vertex 0.5 1 6.1
vertex 0.5 1.2 6.1
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.7 1 6
vertex 0.5 1.2 6.1
vertex -0.7 1.2 6
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.6 1.3 5.3
vertex 0.6 1.3 5.5
vertex 0.6 1.1 5.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.6 1.3 5.3
vertex 0.6 1.1 5.5
vertex -0.6 1.1 5.3
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.6 1.1 5.3
vertex 0.6 1.1 5.5
vertex 0.5 1 6.1
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.6 1.1 5.3
vertex 0.5 1 6.1
vertex -0.7 1 6
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.6 1.3 5.5
vertex -0.6 1.3 5.3
vertex -0.7 1.2 6
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.6 1.3 5.5
vertex -0.7 1.2 6
vertex 0.5 1.2 6.1
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.6 1.3 5.3
vertex -0.6 1.1 5.3
vertex -0.7 1 6
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.6 1.3 5.3
vertex -0.7 1 6
vertex -0.7 1.2 6
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.6 1.1 5.5
vertex 0.6 1.3 5.5
vertex 0.5 1.2 6.1
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.6 1.1 5.5
vertex 0.5 1.2 6.1
vertex 0.5 1 6.1
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.4 1 5.2
vertex 0.5 1 5.4
vertex 0.5 1.3 5.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.4 1 5.2
vertex 0.5 1.3 5.4
vertex -0.4 1.3 5.3
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 1.3 4.7
vertex 0.5 1.3 4.8
vertex 0.5 1.1 4.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 1.3 4.7
vertex 0.5 1.1 4.8
vertex -0.3 1.1 4.7
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 1.1 4.7
vertex 0.5 1.1 4.8
vertex 0.5 1 5.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 1.1 4.7
vertex 0.5 1 5.4
vertex -0.4 1 5.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.5 1.3 4.8
vertex -0.3 1.3 4.7
vertex -0.4 1.3 5.3
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.5 1.3 4.8
vertex -0.4 1.3 5.3
vertex 0.5 1.3 5.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 1.3 4.7
vertex -0.3 1.1 4.7
vertex -0.4 1 5.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 1.3 4.7
vertex -0.4 1 5.2
vertex -0.4 1.3 5.3
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.5 1.1 4.8
vertex 0.5 1.3 4.8
vertex 0.5 1.3 5.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.5 1.1 4.8
vertex 0.5 1.3 5.4
vertex 0.5 1 5.4
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -0.5 0.9 5.7
vertex -0.3 0.9 5.7
vertex -0.3 1 5.7
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -0.5 0.9 5.7
vertex -0.3 1 5.7
vertex -0.5 1 5.7
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -0.4 1 5.6
vertex -0.3 1 5.6
vertex -0.3 0.9 5.6
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -0.4 1 5.6
vertex -0.3 0.9 5.6
vertex -0.4 0.9 5.6
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -0.4 0.9 5.6
vertex -0.3 0.9 5.6
vertex -0.3 0.9 5.7
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -0.4 0.9 5.6
vertex -0.3 0.9 5.7
vertex -0.5 0.9 5.7
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex -0.3 1 5.6
vertex -0.4 1 5.6
vertex -0.5 1 5.7
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex -0.3 1 5.6
vertex -0.5 1 5.7
vertex -0.3 1 5.7
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -0.4 1 5.6
vertex -0.4 0.9 5.6
vertex -0.5 0.9 5.7
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -0.4 1 5.6
vertex -0.5 0.9 5.7
vertex -0.5 1 5.7
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex -0.3 0.9 5.6
vertex -0.3 1 5.6
vertex -0.3 1 5.7
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex -0.3 0.9 5.6
vertex -0.3 1 5.7
vertex -0.3 0.9 5.7
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex 0.3 0.9 5.8
vertex 0.4 0.9 5.8
vertex 0.4 1 5.8
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex 0.3 0.9 5.8
vertex 0.4 1 5.8
vertex 0.3 1 5.8
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex 0.3 1 5.7
vertex 0.4 1 5.7
vertex 0.4 0.9 5.7
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex 0.3 1 5.7
vertex 0.4 0.9 5.7
vertex 0.3 0.9 5.6
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex 0.3 0.9 5.6
vertex 0.4 0.9 5.7
vertex 0.4 0.9 5.8
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex 0.3 0.9 5.6
vertex 0.4 0.9 5.8
vertex 0.3 0.9 5.8
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 0.4 1 5.7
vertex 0.3 1 5.7
vertex 0.3 1 5.8
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 0.4 1 5.7
vertex 0.3 1 5.8
vertex 0.4 1 5.8
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex 0.3 1 5.7
vertex 0.3 0.9 5.6
vertex 0.3 0.9 5.8
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex 0.3 1 5.7
vertex 0.3 0.9 5.8
vertex 0.3 1 5.8
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 0.4 0.9 5.7
vertex 0.4 1 5.7
vertex 0.4 1 5.8
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 0.4 0.9 5.7
vertex 0.4 1 5.8
vertex 0.4 0.9 5.8
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -0.4 0.6 5.2
vertex -0.3 0.6 5.2
vertex -0.3 0.7 5.2
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -0.4 0.6 5.2
vertex -0.3 0.7 5.2
vertex -0.4 0.7 5.2
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -0.3 0.7 5
vertex -0.2 0.7 5
vertex -0.2 0.6 5
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -0.3 0.7 5
vertex -0.2 0.6 5
vertex -0.3 0.6 5
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -0.3 0.6 5
vertex -0.2 0.6 5
vertex -0.3 0.6 5.2
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -0.3 0.6 5
vertex -0.3 0.6 5.2
vertex -0.4 0.6 5.2
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex -0.2 0.7 5
vertex -0.3 0.7 5
vertex -0.4 0.7 5.2
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex -0.2 0.7 5
vertex -0.4 0.7 5.2
vertex -0.3 0.7 5.2
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -0.3 0.7 5
vertex -0.3 0.6 5
vertex -0.4 0.6 5.2
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -0.3 0.7 5
vertex -0.4 0.6 5.2
vertex -0.4 0.7 5.2
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex -0.2 0.6 5
vertex -0.2 0.7 5
vertex -0.3 0.7 5.2
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex -0.2 0.6 5
vertex -0.3 0.7 5.2
vertex -0.3 0.6 5.2
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -0.3 0.7 4.9
vertex -0.2 0.7 4.9
vertex -0.2 0.8 4.9
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -0.3 0.7 4.9
vertex -0.2 0.8 4.9
vertex -0.3 0.8 4.9
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -0.2 0.8 4.7
vertex -0.1 0.8 4.7
vertex -0.1 0.7 4.7
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -0.2 0.8 4.7
vertex -0.1 0.7 4.7
vertex -0.2 0.7 4.7
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -0.2 0.7 4.7
vertex -0.1 0.7 4.7
vertex -0.2 0.7 4.9
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -0.2 0.7 4.7
vertex -0.2 0.7 4.9
vertex -0.3 0.7 4.9
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex -0.1 0.8 4.7
vertex -0.2 0.8 4.7
vertex -0.3 0.8 4.9
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex -0.1 0.8 4.7
vertex -0.3 0.8 4.9
vertex -0.2 0.8 4.9
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -0.2 0.8 4.7
vertex -0.2 0.7 4.7
vertex -0.3 0.7 4.9
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -0.2 0.8 4.7
vertex -0.3 0.7 4.9
vertex -0.3 0.8 4.9
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex -0.1 0.7 4.7
vertex -0.1 0.8 4.7
vertex -0.2 0.8 4.9
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex -0.1 0.7 4.7
vertex -0.2 0.8 4.9
vertex -0.2 0.7 4.9
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex 0 0.6 5.2
vertex 0.1 0.6 5.3
vertex 0.1 0.7 5.3
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex 0 0.6 5.2
vertex 0.1 0.7 5.3
vertex 0 0.7 5.3
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex 0 0.7 5
vertex 0.1 0.7 5.1
vertex 0.1 0.6 5
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex 0 0.7 5
vertex 0.1 0.6 5
vertex 0 0.6 5
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex 0 0.6 5
vertex 0.1 0.6 5
vertex 0.1 0.6 5.3
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex 0 0.6 5
vertex 0.1 0.6 5.3
vertex 0 0.6 5.2
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 0.1 0.7 5.1
vertex 0 0.7 5
vertex 0 0.7 5.3
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 0.1 0.7 5.1
vertex 0 0.7 5.3
vertex 0.1 0.7 5.3
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex 0 0.7 5
vertex 0 0.6 5
vertex 0 0.6 5.2
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex 0 0.7 5
vertex 0 0.6 5.2
vertex 0 0.7 5.3
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 0.1 0.6 5
vertex 0.1 0.7 5.1
vertex 0.1 0.7 5.3
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 0.1 0.6 5
vertex 0.1 0.7 5.3
vertex 0.1 0.6 5.3
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex 0.1 0.7 4.9
vertex 0.2 0.7 4.9
vertex 0.2 0.8 4.9
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex 0.1 0.7 4.9
vertex 0.2 0.8 4.9
vertex 0.1 0.8 4.9
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex 0.1 0.8 4.8
vertex 0.2 0.8 4.8
vertex 0.2 0.7 4.8
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex 0.1 0.8 4.8
vertex 0.2 0.7 4.8
vertex 0.1 0.7 4.7
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex 0.1 0.7 4.7
vertex 0.2 0.7 4.8
vertex 0.2 0.7 4.9
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex 0.1 0.7 4.7
vertex 0.2 0.7 4.9
vertex 0.1 0.7 4.9
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 0.2 0.8 4.8
vertex 0.1 0.8 4.8
vertex 0.1 0.8 4.9
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 0.2 0.8 4.8
vertex 0.1 0.8 4.9
vertex 0.2 0.8 4.9
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex 0.1 0.8 4.8
vertex 0.1 0.7 4.7
vertex 0.1 0.7 4.9
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex 0.1 0.8 4.8
vertex 0.1 0.7 4.9
vertex 0.1 0.8 4.9
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 0.2 0.7 4.8
vertex 0.2 0.8 4.8
vertex 0.2 0.8 4.9
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 0.2 0.7 4.8
vertex 0.2 0.8 4.9
vertex 0.2 0.7 4.9
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex 0.3 0.6 5.3
vertex 0.4 0.6 5.3
vertex 0.4 0.7 5.3
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex 0.3 0.6 5.3
vertex 0.4 0.7 5.3
vertex 0.3 0.7 5.3
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex 0.4 0.7 5.1
vertex 0.5 0.7 5.1
vertex 0.5 0.6 5.1
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex 0.4 0.7 5.1
vertex 0.5 0.6 5.1
vertex 0.4 0.6 5.1
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex 0.4 0.6 5.1
vertex 0.5 0.6 5.1
vertex 0.4 0.6 5.3
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex 0.4 0.6 5.1
vertex 0.4 0.6 5.3
vertex 0.3 0.6 5.3
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 0.5 0.7 5.1
vertex 0.4 0.7 5.1
vertex 0.3 0.7 5.3
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 0.5 0.7 5.1
vertex 0.3 0.7 5.3
vertex 0.4 0.7 5.3
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex 0.4 0.7 5.1
vertex 0.4 0.6 5.1
vertex 0.3 0.6 5.3
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex 0.4 0.7 5.1
vertex 0.3 0.6 5.3
vertex 0.3 0.7 5.3
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 0.5 0.6 5.1
vertex 0.5 0.7 5.1
vertex 0.4 0.7 5.3
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 0.5 0.6 5.1
vertex 0.4 0.7 5.3
vertex 0.4 0.6 5.3
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex 0.4 0.7 5
vertex 0.5 0.7 5
vertex 0.5 0.8 5
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex 0.4 0.7 5
vertex 0.5 0.8 5
vertex 0.4 0.8 5
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex 0.5 0.8 4.8
vertex 0.6 0.8 4.8
vertex 0.6 0.7 4.8
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex 0.5 0.8 4.8
vertex 0.6 0.7 4.8
vertex 0.5 0.7 4.8
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex 0.5 0.7 4.8
vertex 0.6 0.7 4.8
vertex 0.5 0.7 5
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex 0.5 0.7 4.8
vertex 0.5 0.7 5
vertex 0.4 0.7 5
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 0.6 0.8 4.8
vertex 0.5 0.8 4.8
vertex 0.4 0.8 5
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 0.6 0.8 4.8
vertex 0.4 0.8 5
vertex 0.5 0.8 5
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex 0.5 0.8 4.8
vertex 0.5 0.7 4.8
vertex 0.4 0.7 5
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex 0.5 0.8 4.8
vertex 0.4 0.7 5
vertex 0.4 0.8 5
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 0.6 0.7 4.8
vertex 0.6 0.8 4.8
vertex 0.5 0.8 5
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 0.6 0.7 4.8
vertex 0.5 0.8 5
vertex 0.5 0.7 5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.5 2.5 8
vertex -1.8 2.7 8
vertex -1.8 2.8 7.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.5 2.5 8
vertex -1.8 2.8 7.8
vertex -2.5 2.6 7.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.4 2 7.3
vertex -1.7 2.2 7.3
vertex -1.7 2.1 7.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.4 2 7.3
vertex -1.7 2.1 7.5
vertex -2.4 1.9 7.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.4 1.9 7.5
vertex -1.7 2.1 7.5
vertex -1.8 2.7 8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.4 1.9 7.5
vertex -1.8 2.7 8
vertex -2.5 2.5 8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.7 2.2 7.3
vertex -2.4 2 7.3
vertex -2.5 2.6 7.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.7 2.2 7.3
vertex -2.5 2.6 7.8
vertex -1.8 2.8 7.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.4 2 7.3
vertex -2.4 1.9 7.5
vertex -2.5 2.5 8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.4 2 7.3
vertex -2.5 2.5 8
vertex -2.5 2.6 7.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.7 2.1 7.5
vertex -1.7 2.2 7.3
vertex -1.8 2.8 7.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.7 2.1 7.5
vertex -1.8 2.8 7.8
vertex -1.8 2.7 8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.5 2.6 7.8
vertex -2.6 2.5 7.8
vertex -2.8 2.6 8.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.5 2.6 7.8
vertex -2.8 2.6 8.4
vertex -2.8 2.6 8.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.6 2.5 7.8
vertex -2.4 2.4 7.9
vertex -2.8 2.6 8.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.6 2.5 7.8
vertex -2.8 2.6 8.4
vertex -2.8 2.6 8.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.4 2.4 7.9
vertex -2.5 2.6 7.8
vertex -2.8 2.6 8.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.4 2.4 7.9
vertex -2.8 2.6 8.4
vertex -2.8 2.6 8.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.5 2.6 7.8
vertex -2.4 2.4 7.9
vertex -2.6 2.5 7.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.8 2.6 8.4
vertex -2.8 2.6 8.4
vertex -2.8 2.6 8.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.4 2.7 7.9
vertex -2.4 2.5 7.9
vertex -2.6 2.9 8.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.4 2.7 7.9
vertex -2.6 2.9 8.9
vertex -2.5 3 8.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.4 2.5 7.9
vertex -2.3 2.5 7.9
vertex -2.5 2.9 8.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.4 2.5 7.9
vertex -2.5 2.9 8.9
vertex -2.6 2.9 8.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.3 2.5 7.9
vertex -2.4 2.7 7.9
vertex -2.5 3 8.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.3 2.5 7.9
vertex -2.5 3 8.8
vertex -2.5 2.9 8.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.4 2.7 7.9
vertex -2.3 2.5 7.9
vertex -2.4 2.5 7.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.5 3 8.8
vertex -2.6 2.9 8.9
vertex -2.5 2.9 8.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.2 2.7 7.9
vertex -2.3 2.6 7.9
vertex -2.3 3.1 9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.2 2.7 7.9
vertex -2.3 3.1 9
vertex -2.3 3.1 9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.3 2.6 7.9
vertex -2.1 2.6 7.9
vertex -2.3 3.1 9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.3 2.6 7.9
vertex -2.3 3.1 9
vertex -2.3 3.1 9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.1 2.6 7.9
vertex -2.2 2.7 7.9
vertex -2.3 3.1 9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.1 2.6 7.9
vertex -2.3 3.1 9
vertex -2.3 3.1 9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.2 2.7 7.9
vertex -2.1 2.6 7.9
vertex -2.3 2.6 7.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.3 3.1 9
vertex -2.3 3.1 9
vertex -2.3 3.1 9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2 2.8 7.9
vertex -2.1 2.6 7.9
vertex -2 3.1 8.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2 2.8 7.9
vertex -2 3.1 8.9
vertex -2 3.1 8.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.1 2.6 7.9
vertex -1.9 2.6 7.9
vertex -2 3.1 8.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.1 2.6 7.9
vertex -2 3.1 8.9
vertex -2 3.1 8.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.9 2.6 7.9
vertex -2 2.8 7.9
vertex -2 3.1 8.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.9 2.6 7.9
vertex -2 3.1 8.8
vertex -2 3.1 8.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2 2.8 7.9
vertex -1.9 2.6 7.9
vertex -2.1 2.6 7.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2 3.1 8.8
vertex -2 3.1 8.9
vertex -2 3.1 8.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.7 2.6 7.8
vertex -1.8 2.7 7.8
vertex -1.7 3.1 8.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.7 2.6 7.8
vertex -1.7 3.1 8.5
vertex -1.7 3 8.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.8 2.7 7.8
vertex -1.9 2.6 7.9
vertex -1.7 3 8.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.8 2.7 7.8
vertex -1.7 3 8.5
vertex -1.7 3.1 8.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.9 2.6 7.9
vertex -1.7 2.6 7.8
vertex -1.7 3 8.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.9 2.6 7.9
vertex -1.7 3 8.5
vertex -1.7 3 8.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.7 2.6 7.8
vertex -1.9 2.6 7.9
vertex -1.8 2.7 7.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.7 3 8.5
vertex -1.7 3.1 8.5
vertex -1.7 3 8.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.8 2.7 8
vertex 2.5 2.5 8
vertex 2.5 2.6 7.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.8 2.7 8
vertex 2.5 2.6 7.8
vertex 1.8 2.8 7.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.7 2.2 7.3
vertex 2.4 2 7.3
vertex 2.4 1.9 7.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.7 2.2 7.3
vertex 2.4 1.9 7.5
vertex 1.7 2.1 7.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.7 2.1 7.5
vertex 2.4 1.9 7.5
vertex 2.5 2.5 8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.7 2.1 7.5
vertex 2.5 2.5 8
vertex 1.8 2.7 8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.4 2 7.3
vertex 1.7 2.2 7.3
vertex 1.8 2.8 7.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.4 2 7.3
vertex 1.8 2.8 7.8
vertex 2.5 2.6 7.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.7 2.2 7.3
vertex 1.7 2.1 7.5
vertex 1.8 2.7 8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.7 2.2 7.3
vertex 1.8 2.7 8
vertex 1.8 2.8 7.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.4 1.9 7.5
vertex 2.4 2 7.3
vertex 2.5 2.6 7.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.4 1.9 7.5
vertex 2.5 2.6 7.8
vertex 2.5 2.5 8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 2.7 7.8
vertex 1.7 2.7 7.8
vertex 1.6 2.9 8.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 2.7 7.8
vertex 1.6 2.9 8.4
vertex 1.6 2.9 8.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.7 2.7 7.8
vertex 1.8 2.6 7.9
vertex 1.6 2.8 8.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.7 2.7 7.8
vertex 1.6 2.8 8.4
vertex 1.6 2.9 8.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.8 2.6 7.9
vertex 1.9 2.7 7.8
vertex 1.6 2.9 8.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.8 2.6 7.9
vertex 1.6 2.9 8.4
vertex 1.6 2.8 8.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 2.7 7.8
vertex 1.8 2.6 7.9
vertex 1.7 2.7 7.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.6 2.9 8.4
vertex 1.6 2.9 8.4
vertex 1.6 2.8 8.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2 2.8 7.9
vertex 1.9 2.6 7.9
vertex 2 3.1 8.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2 2.8 7.9
vertex 2 3.1 8.9
vertex 2 3.1 8.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 2.6 7.9
vertex 2.1 2.6 7.9
vertex 2 3.1 8.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 2.6 7.9
vertex 2 3.1 8.9
vertex 2 3.1 8.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.1 2.6 7.9
vertex 2 2.8 7.9
vertex 2 3.1 8.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.1 2.6 7.9
vertex 2 3.1 8.8
vertex 2 3.1 8.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2 2.8 7.9
vertex 2.1 2.6 7.9
vertex 1.9 2.6 7.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2 3.1 8.8
vertex 2 3.1 8.9
vertex 2 3.1 8.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.2 2.7 7.9
vertex 2.1 2.6 7.9
vertex 2.3 3.1 9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.2 2.7 7.9
vertex 2.3 3.1 9
vertex 2.3 3.1 9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.1 2.6 7.9
vertex 2.3 2.6 7.9
vertex 2.3 3.1 9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.1 2.6 7.9
vertex 2.3 3.1 9
vertex 2.3 3.1 9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.3 2.6 7.9
vertex 2.2 2.7 7.9
vertex 2.3 3.1 9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.3 2.6 7.9
vertex 2.3 3.1 9
vertex 2.3 3.1 9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.2 2.7 7.9
vertex 2.3 2.6 7.9
vertex 2.1 2.6 7.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.3 3.1 9
vertex 2.3 3.1 9
vertex 2.3 3.1 9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.4 2.7 7.9
vertex 2.3 2.5 7.9
vertex 2.5 2.9 8.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.4 2.7 7.9
vertex 2.5 2.9 8.9
vertex 2.5 3 8.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.3 2.5 7.9
vertex 2.4 2.5 7.9
vertex 2.6 2.9 8.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.3 2.5 7.9
vertex 2.6 2.9 8.9
vertex 2.5 2.9 8.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.4 2.5 7.9
vertex 2.4 2.7 7.9
vertex 2.5 3 8.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.4 2.5 7.9
vertex 2.5 3 8.8
vertex 2.6 2.9 8.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.4 2.7 7.9
vertex 2.4 2.5 7.9
vertex 2.3 2.5 7.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.5 3 8.8
vertex 2.5 2.9 8.9
vertex 2.6 2.9 8.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.5 2.4 7.8
vertex 2.5 2.5 7.8
vertex 2.8 2.8 8.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.5 2.4 7.8
vertex 2.8 2.8 8.5
vertex 2.8 2.7 8.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.5 2.5 7.8
vertex 2.4 2.4 7.9
vertex 2.7 2.8 8.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.5 2.5 7.8
vertex 2.7 2.8 8.5
vertex 2.8 2.8 8.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.4 2.4 7.9
vertex 2.5 2.4 7.8
vertex 2.8 2.7 8.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.4 2.4 7.9
vertex 2.8 2.7 8.5
vertex 2.7 2.8 8.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.5 2.4 7.8
vertex 2.4 2.4 7.9
vertex 2.5 2.5 7.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.8 2.7 8.5
vertex 2.8 2.8 8.5
vertex 2.7 2.8 8.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.1 6.7 0.5
vertex -1.3 6.3 0.5
vertex -1 5.9 4.1
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.1 6.7 0.5
vertex -1 5.9 4.1
vertex -0.8 6.2 4.1
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.3 6.3 0.5
vertex -0.9 6.3 0.5
vertex -0.6 5.9 4.1
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.3 6.3 0.5
vertex -0.6 5.9 4.1
vertex -1 5.9 4.1
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.9 6.3 0.5
vertex -1.1 6.7 0.5
vertex -0.8 6.2 4.1
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.9 6.3 0.5
vertex -0.8 6.2 4.1
vertex -0.6 5.9 4.1
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.1 6.7 0.5
vertex -0.9 6.3 0.5
vertex -1.3 6.3 0.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.8 6.2 4.1
vertex -1 5.9 4.1
vertex -0.6 5.9 4.1
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.1 6.7 0.5
vertex 0.9 6.3 0.5
vertex 0.6 5.9 4.1
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.1 6.7 0.5
vertex 0.6 5.9 4.1
vertex 0.8 6.2 4.1
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.9 6.3 0.5
vertex 1.3 6.3 0.5
vertex 1 5.9 4.1
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.9 6.3 0.5
vertex 1 5.9 4.1
vertex 0.6 5.9 4.1
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.3 6.3 0.5
vertex 1.1 6.7 0.5
vertex 0.8 6.2 4.1
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.3 6.3 0.5
vertex 0.8 6.2 4.1
vertex 1 5.9 4.1
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.1 6.7 0.5
vertex 1.3 6.3 0.5
vertex 0.9 6.3 0.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.8 6.2 4.1
vertex 0.6 5.9 4.1
vertex 1 5.9 4.1
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.9 5.7 4.1
vertex -0.5 6.1 3.9
vertex 0.4 5.9 5.1
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.9 5.7 4.1
vertex 0.4 5.9 5.1
vertex -0.1 5.4 5.3
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.5 6.1 3.9
vertex -1 6.2 4.3
vertex -0.3 6.1 5.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.5 6.1 3.9
vertex -0.3 6.1 5.5
vertex 0.4 5.9 5.1
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1 6.2 4.3
vertex -0.9 5.7 4.1
vertex -0.1 5.4 5.3
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1 6.2 4.3
vertex -0.1 5.4 5.3
vertex -0.3 6.1 5.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.9 5.7 4.1
vertex -1 6.2 4.3
vertex -0.5 6.1 3.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.1 5.4 5.3
vertex 0.4 5.9 5.1
vertex -0.3 6.1 5.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.7 6.3 4.1
vertex 0.6 5.8 3.9
vertex -0.3 5.5 5.1
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.7 6.3 4.1
vertex -0.3 5.5 5.1
vertex -0.1 6.2 5.3
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.6 5.8 3.9
vertex 1.1 5.9 4.3
vertex 0.4 5.7 5.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.6 5.8 3.9
vertex 0.4 5.7 5.5
vertex -0.3 5.5 5.1
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.1 5.9 4.3
vertex 0.7 6.3 4.1
vertex -0.1 6.2 5.3
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.1 5.9 4.3
vertex -0.1 6.2 5.3
vertex 0.4 5.7 5.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.7 6.3 4.1
vertex 1.1 5.9 4.3
vertex 0.6 5.8 3.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.1 6.2 5.3
vertex -0.3 5.5 5.1
vertex 0.4 5.7 5.5
endloop
endfacet
facet normal 0.3 -0.2 0.9
outer loop
vertex -0.4 5 7.3
vertex 0.8 5 6.9
vertex 0.9 6.1 7.2
endloop
endfacet
facet normal 0.3 -0.2 0.9
outer loop
vertex -0.4 5 7.3
vertex 0.9 6.1 7.2
vertex -0.3 6.1 7.5
endloop
endfacet
facet normal -0.3 0.2 -0.9
outer loop
vertex -0.5 6.3 7
vertex 0.7 6.3 6.7
vertex 0.7 5.1 6.4
endloop
endfacet
facet normal -0.3 0.2 -0.9
outer loop
vertex -0.5 6.3 7
vertex 0.7 5.1 6.4
vertex -0.6 5.1 6.7
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex -0.6 5.1 6.7
vertex 0.7 5.1 6.4
vertex 0.8 5 6.9
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex -0.6 5.1 6.7
vertex 0.8 5 6.9
vertex -0.4 5 7.3
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex 0.7 6.3 6.7
vertex -0.5 6.3 7
vertex -0.3 6.1 7.5
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex 0.7 6.3 6.7
vertex -0.3 6.1 7.5
vertex 0.9 6.1 7.2
endloop
endfacet
facet normal -1 0 0.3
outer loop
vertex -0.5 6.3 7
vertex -0.6 5.1 6.7
vertex -0.4 5 7.3
endloop
endfacet
facet normal -1 0 0.3
outer loop
vertex -0.5 6.3 7
vertex -0.4 5 7.3
vertex -0.3 6.1 7.5
endloop
endfacet
facet normal 1 0 -0.3
outer loop
vertex 0.7 5.1 6.4
vertex 0.7 6.3 6.7
vertex 0.9 6.1 7.2
endloop
endfacet
facet normal 1 0 -0.3
outer loop
vertex 0.7 5.1 6.4
vertex 0.9 6.1 7.2
vertex 0.8 5 6.9
endloop
endfacet
facet normal 0.3 -0.2 0.9
outer loop
vertex -0.4 5.6 7.1
vertex 0.7 5.6 6.7
vertex 0.8 6.2 6.9
endloop
endfacet
facet normal 0.3 -0.2 0.9
outer loop
vertex -0.4 5.6 7.1
vertex 0.8 6.2 6.9
vertex -0.4 6.2 7.2
endloop
endfacet
facet normal -0.3 0.2 -0.9
outer loop
vertex -0.7 6.4 6.2
vertex 0.5 6.4 5.8
vertex 0.4 5.9 5.7
endloop
endfacet
facet normal -0.3 0.2 -0.9
outer loop
vertex -0.7 6.4 6.2
vertex 0.4 5.9 5.7
vertex -0.7 5.9 6
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex -0.7 5.9 6
vertex 0.4 5.9 5.7
vertex 0.7 5.6 6.7
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex -0.7 5.9 6
vertex 0.7 5.6 6.7
vertex -0.4 5.6 7.1
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex 0.5 6.4 5.8
vertex -0.7 6.4 6.2
vertex -0.4 6.2 7.2
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex 0.5 6.4 5.8
vertex -0.4 6.2 7.2
vertex 0.8 6.2 6.9
endloop
endfacet
facet normal -1 0 0.3
outer loop
vertex -0.7 6.4 6.2
vertex -0.7 5.9 6
vertex -0.4 5.6 7.1
endloop
endfacet
facet normal -1 0 0.3
outer loop
vertex -0.7 6.4 6.2
vertex -0.4 5.6 7.1
vertex -0.4 6.2 7.2
endloop
endfacet
facet normal 1 0 -0.3
outer loop
vertex 0.4 5.9 5.7
vertex 0.5 6.4 5.8
vertex 0.8 6.2 6.9
endloop
endfacet
facet normal 1 0 -0.3
outer loop
vertex 0.4 5.9 5.7
vertex 0.8 6.2 6.9
vertex 0.7 5.6 6.7
endloop
endfacet
facet normal 0.3 -0.2 0.9
outer loop
vertex -0.5 5.1 6.9
vertex -0.3 5.1 6.9
vertex -0.2 5.9 7
endloop
endfacet
facet normal 0.3 -0.2 0.9
outer loop
vertex -0.5 5.1 6.9
vertex -0.2 5.9 7
vertex -0.5 5.9 7.1
endloop
endfacet
facet normal -0.3 0.2 -0.9
outer loop
vertex -0.7 6.1 6.3
vertex -0.5 6.1 6.2
vertex -0.5 5.3 6.1
endloop
endfacet
facet normal -0.3 0.2 -0.9
outer loop
vertex -0.7 6.1 6.3
vertex -0.5 5.3 6.1
vertex -0.7 5.3 6.1
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex -0.7 5.3 6.1
vertex -0.5 5.3 6.1
vertex -0.3 5.1 6.9
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex -0.7 5.3 6.1
vertex -0.3 5.1 6.9
vertex -0.5 5.1 6.9
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex -0.5 6.1 6.2
vertex -0.7 6.1 6.3
vertex -0.5 5.9 7.1
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex -0.5 6.1 6.2
vertex -0.5 5.9 7.1
vertex -0.2 5.9 7
endloop
endfacet
facet normal -1 0 0.3
outer loop
vertex -0.7 6.1 6.3
vertex -0.7 5.3 6.1
vertex -0.5 5.1 6.9
endloop
endfacet
facet normal -1 0 0.3
outer loop
vertex -0.7 6.1 6.3
vertex -0.5 5.1 6.9
vertex -0.5 5.9 7.1
endloop
endfacet
facet normal 1 0 -0.3
outer loop
vertex -0.5 5.3 6.1
vertex -0.5 6.1 6.2
vertex -0.2 5.9 7
endloop
endfacet
facet normal 1 0 -0.3
outer loop
vertex -0.5 5.3 6.1
vertex -0.2 5.9 7
vertex -0.3 5.1 6.9
endloop
endfacet
facet normal 0.3 -0.2 0.9
outer loop
vertex 0.5 5.1 6.6
vertex 0.7 5.1 6.6
vertex 0.8 5.9 6.7
endloop
endfacet
facet normal 0.3 -0.2 0.9
outer loop
vertex 0.5 5.1 6.6
vertex 0.8 5.9 6.7
vertex 0.5 5.9 6.8
endloop
endfacet
facet normal -0.3 0.2 -0.9
outer loop
vertex 0.3 6.1 6
vertex 0.5 6.1 6
vertex 0.5 5.3 5.8
endloop
endfacet
facet normal -0.3 0.2 -0.9
outer loop
vertex 0.3 6.1 6
vertex 0.5 5.3 5.8
vertex 0.3 5.3 5.8
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex 0.3 5.3 5.8
vertex 0.5 5.3 5.8
vertex 0.7 5.1 6.6
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex 0.3 5.3 5.8
vertex 0.7 5.1 6.6
vertex 0.5 5.1 6.6
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex 0.5 6.1 6
vertex 0.3 6.1 6
vertex 0.5 5.9 6.8
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex 0.5 6.1 6
vertex 0.5 5.9 6.8
vertex 0.8 5.9 6.7
endloop
endfacet
facet normal -1 0 0.3
outer loop
vertex 0.3 6.1 6
vertex 0.3 5.3 5.8
vertex 0.5 5.1 6.6
endloop
endfacet
facet normal -1 0 0.3
outer loop
vertex 0.3 6.1 6
vertex 0.5 5.1 6.6
vertex 0.5 5.9 6.8
endloop
endfacet
facet normal 1 0 -0.3
outer loop
vertex 0.5 5.3 5.8
vertex 0.5 6.1 6
vertex 0.8 5.9 6.7
endloop
endfacet
facet normal 1 0 -0.3
outer loop
vertex 0.5 5.3 5.8
vertex 0.8 5.9 6.7
vertex 0.7 5.1 6.6
endloop
endfacet
facet normal 0.3 -0.2 0.9
outer loop
vertex 0 5 6.7
vertex 0.2 5 6.6
vertex 0.2 5.7 6.8
endloop
endfacet
facet normal 0.3 -0.2 0.9
outer loop
vertex 0 5 6.7
vertex 0.2 5.7 6.8
vertex 0 5.7 6.8
endloop
endfacet
facet normal -0.3 0.2 -0.9
outer loop
vertex -0.1 5.8 6.3
vertex 0.1 5.8 6.3
vertex 0 5.2 6.1
endloop
endfacet
facet normal -0.3 0.2 -0.9
outer loop
vertex -0.1 5.8 6.3
vertex 0 5.2 6.1
vertex -0.2 5.2 6.2
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex -0.2 5.2 6.2
vertex 0 5.2 6.1
vertex 0.2 5 6.6
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex -0.2 5.2 6.2
vertex 0.2 5 6.6
vertex 0 5 6.7
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex 0.1 5.8 6.3
vertex -0.1 5.8 6.3
vertex 0 5.7 6.8
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex 0.1 5.8 6.3
vertex 0 5.7 6.8
vertex 0.2 5.7 6.8
endloop
endfacet
facet normal -1 0 0.3
outer loop
vertex -0.1 5.8 6.3
vertex -0.2 5.2 6.2
vertex 0 5 6.7
endloop
endfacet
facet normal -1 0 0.3
outer loop
vertex -0.1 5.8 6.3
vertex 0 5 6.7
vertex 0 5.7 6.8
endloop
endfacet
facet normal 1 0 -0.3
outer loop
vertex 0 5.2 6.1
vertex 0.1 5.8 6.3
vertex 0.2 5.7 6.8
endloop
endfacet
facet normal 1 0 -0.3
outer loop
vertex 0 5.2 6.1
vertex 0.2 5.7 6.8
vertex 0.2 5 6.6
endloop
endfacet
facet normal 0.3 -0.2 0.9
outer loop
vertex -0.6 5.2 6.4
vertex -0.2 5.2 6.3
vertex -0.1 5.6 6.3
endloop
endfacet
facet normal 0.3 -0.2 0.9
outer loop
vertex -0.6 5.2 6.4
vertex -0.1 5.6 6.3
vertex -0.6 5.6 6.5
endloop
endfacet
facet normal -0.3 0.2 -0.9
outer loop
vertex -0.6 5.7 6.3
vertex -0.2 5.7 6.2
vertex -0.2 5.3 6.1
endloop
endfacet
facet normal -0.3 0.2 -0.9
outer loop
vertex -0.6 5.7 6.3
vertex -0.2 5.3 6.1
vertex -0.7 5.3 6.2
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex -0.7 5.3 6.2
vertex -0.2 5.3 6.1
vertex -0.2 5.2 6.3
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex -0.7 5.3 6.2
vertex -0.2 5.2 6.3
vertex -0.6 5.2 6.4
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex -0.2 5.7 6.2
vertex -0.6 5.7 6.3
vertex -0.6 5.6 6.5
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex -0.2 5.7 6.2
vertex -0.6 5.6 6.5
vertex -0.1 5.6 6.3
endloop
endfacet
facet normal -1 0 0.3
outer loop
vertex -0.6 5.7 6.3
vertex -0.7 5.3 6.2
vertex -0.6 5.2 6.4
endloop
endfacet
facet normal -1 0 0.3
outer loop
vertex -0.6 5.7 6.3
vertex -0.6 5.2 6.4
vertex -0.6 5.6 6.5
endloop
endfacet
facet normal 1 0 -0.3
outer loop
vertex -0.2 5.3 6.1
vertex -0.2 5.7 6.2
vertex -0.1 5.6 6.3
endloop
endfacet
facet normal 1 0 -0.3
outer loop
vertex -0.2 5.3 6.1
vertex -0.1 5.6 6.3
vertex -0.2 5.2 6.3
endloop
endfacet
facet normal 0.3 -0.2 0.9
outer loop
vertex 0.1 5.2 6.2
vertex 0.5 5.2 6.1
vertex 0.5 5.6 6.2
endloop
endfacet
facet normal 0.3 -0.2 0.9
outer loop
vertex 0.1 5.2 6.2
vertex 0.5 5.6 6.2
vertex 0.1 5.6 6.3
endloop
endfacet
facet normal -0.3 0.2 -0.9
outer loop
vertex 0 5.7 6.1
vertex 0.5 5.7 6
vertex 0.5 5.3 5.9
endloop
endfacet
facet normal -0.3 0.2 -0.9
outer loop
vertex 0 5.7 6.1
vertex 0.5 5.3 5.9
vertex 0 5.3 6
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex 0 5.3 6
vertex 0.5 5.3 5.9
vertex 0.5 5.2 6.1
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex 0 5.3 6
vertex 0.5 5.2 6.1
vertex 0.1 5.2 6.2
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex 0.5 5.7 6
vertex 0 5.7 6.1
vertex 0.1 5.6 6.3
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex 0.5 5.7 6
vertex 0.1 5.6 6.3
vertex 0.5 5.6 6.2
endloop
endfacet
facet normal -1 0 0.3
outer loop
vertex 0 5.7 6.1
vertex 0 5.3 6
vertex 0.1 5.2 6.2
endloop
endfacet
facet normal -1 0 0.3
outer loop
vertex 0 5.7 6.1
vertex 0.1 5.2 6.2
vertex 0.1 5.6 6.3
endloop
endfacet
facet normal 1 0 -0.3
outer loop
vertex 0.5 5.3 5.9
vertex 0.5 5.7 6
vertex 0.5 5.6 6.2
endloop
endfacet
facet normal 1 0 -0.3
outer loop
vertex 0.5 5.3 5.9
vertex 0.5 5.6 6.2
vertex 0.5 5.2 6.1
endloop
endfacet
facet normal 0.3 -0.2 0.9
outer loop
vertex -0.6 5.3 5.9
vertex 0.2 5.3 5.6
vertex 0.3 6 5.8
endloop
endfacet
facet normal 0.3 -0.2 0.9
outer loop
vertex -0.6 5.3 5.9
vertex 0.3 6 5.8
vertex -0.6 6 6
endloop
endfacet
facet normal -0.3 0.2 -0.9
outer loop
vertex -0.6 6 5.8
vertex 0.2 6 5.6
vertex 0.2 5.3 5.4
endloop
endfacet
facet normal -0.3 0.2 -0.9
outer loop
vertex -0.6 6 5.8
vertex 0.2 5.3 5.4
vertex -0.7 5.3 5.7
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex -0.7 5.3 5.7
vertex 0.2 5.3 5.4
vertex 0.2 5.3 5.6
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex -0.7 5.3 5.7
vertex 0.2 5.3 5.6
vertex -0.6 5.3 5.9
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex 0.2 6 5.6
vertex -0.6 6 5.8
vertex -0.6 6 6
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex 0.2 6 5.6
vertex -0.6 6 6
vertex 0.3 6 5.8
endloop
endfacet
facet normal -1 0 0.3
outer loop
vertex -0.6 6 5.8
vertex -0.7 5.3 5.7
vertex -0.6 5.3 5.9
endloop
endfacet
facet normal -1 0 0.3
outer loop
vertex -0.6 6 5.8
vertex -0.6 5.3 5.9
vertex -0.6 6 6
endloop
endfacet
facet normal 1 0 -0.3
outer loop
vertex 0.2 5.3 5.4
vertex 0.2 6 5.6
vertex 0.3 6 5.8
endloop
endfacet
facet normal 1 0 -0.3
outer loop
vertex 0.2 5.3 5.4
vertex 0.3 6 5.8
vertex 0.2 5.3 5.6
endloop
endfacet
facet normal 0.3 -0.2 0.9
outer loop
vertex -0.5 5.5 6.3
vertex -0.4 5.5 6.2
vertex -0.3 5.9 6.3
endloop
endfacet
facet normal 0.3 -0.2 0.9
outer loop
vertex -0.5 5.5 6.3
vertex -0.3 5.9 6.3
vertex -0.5 5.9 6.4
endloop
endfacet
facet normal -0.3 0.2 -0.9
outer loop
vertex -0.6 6 5.9
vertex -0.5 6 5.9
vertex -0.5 5.6 5.8
endloop
endfacet
facet normal -0.3 0.2 -0.9
outer loop
vertex -0.6 6 5.9
vertex -0.5 5.6 5.8
vertex -0.7 5.6 5.8
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex -0.7 5.6 5.8
vertex -0.5 5.6 5.8
vertex -0.4 5.5 6.2
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex -0.7 5.6 5.8
vertex -0.4 5.5 6.2
vertex -0.5 5.5 6.3
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex -0.5 6 5.9
vertex -0.6 6 5.9
vertex -0.5 5.9 6.4
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex -0.5 6 5.9
vertex -0.5 5.9 6.4
vertex -0.3 5.9 6.3
endloop
endfacet
facet normal -1 0 0.3
outer loop
vertex -0.6 6 5.9
vertex -0.7 5.6 5.8
vertex -0.5 5.5 6.3
endloop
endfacet
facet normal -1 0 0.3
outer loop
vertex -0.6 6 5.9
vertex -0.5 5.5 6.3
vertex -0.5 5.9 6.4
endloop
endfacet
facet normal 1 0 -0.3
outer loop
vertex -0.5 5.6 5.8
vertex -0.5 6 5.9
vertex -0.3 5.9 6.3
endloop
endfacet
facet normal 1 0 -0.3
outer loop
vertex -0.5 5.6 5.8
vertex -0.3 5.9 6.3
vertex -0.4 5.5 6.2
endloop
endfacet
facet normal 0.3 -0.2 0.9
outer loop
vertex 0.2 5.5 6.1
vertex 0.4 5.5 6
vertex 0.4 5.9 6.1
endloop
endfacet
facet normal 0.3 -0.2 0.9
outer loop
vertex 0.2 5.5 6.1
vertex 0.4 5.9 6.1
vertex 0.3 5.9 6.2
endloop
endfacet
facet normal -0.3 0.2 -0.9
outer loop
vertex 0.1 6 5.7
vertex 0.3 6 5.7
vertex 0.3 5.6 5.6
endloop
endfacet
facet normal -0.3 0.2 -0.9
outer loop
vertex 0.1 6 5.7
vertex 0.3 5.6 5.6
vertex 0.1 5.6 5.6
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex 0.1 5.6 5.6
vertex 0.3 5.6 5.6
vertex 0.4 5.5 6
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex 0.1 5.6 5.6
vertex 0.4 5.5 6
vertex 0.2 5.5 6.1
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex 0.3 6 5.7
vertex 0.1 6 5.7
vertex 0.3 5.9 6.2
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex 0.3 6 5.7
vertex 0.3 5.9 6.2
vertex 0.4 5.9 6.1
endloop
endfacet
facet normal -1 0 0.3
outer loop
vertex 0.1 6 5.7
vertex 0.1 5.6 5.6
vertex 0.2 5.5 6.1
endloop
endfacet
facet normal -1 0 0.3
outer loop
vertex 0.1 6 5.7
vertex 0.2 5.5 6.1
vertex 0.3 5.9 6.2
endloop
endfacet
facet normal 1 0 -0.3
outer loop
vertex 0.3 5.6 5.6
vertex 0.3 6 5.7
vertex 0.4 5.9 6.1
endloop
endfacet
facet normal 1 0 -0.3
outer loop
vertex 0.3 5.6 5.6
vertex 0.4 5.9 6.1
vertex 0.4 5.5 6
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.4 5.6 6.9
vertex 0.6 5.6 6.6
vertex 0.6 5.7 6.7
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.4 5.6 6.9
vertex 0.6 5.7 6.7
vertex -0.4 5.7 6.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.5 5.8 6.5
vertex 0.5 5.8 6.2
vertex 0.4 5.7 6.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.5 5.8 6.5
vertex 0.4 5.7 6.2
vertex -0.5 5.7 6.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.5 5.7 6.4
vertex 0.4 5.7 6.2
vertex 0.6 5.6 6.6
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.5 5.7 6.4
vertex 0.6 5.6 6.6
vertex -0.4 5.6 6.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.5 5.8 6.2
vertex -0.5 5.8 6.5
vertex -0.4 5.7 6.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.5 5.8 6.2
vertex -0.4 5.7 6.9
vertex 0.6 5.7 6.7
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.5 5.8 6.5
vertex -0.5 5.7 6.4
vertex -0.4 5.6 6.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.5 5.8 6.5
vertex -0.4 5.6 6.9
vertex -0.4 5.7 6.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.4 5.7 6.2
vertex 0.5 5.8 6.2
vertex 0.6 5.7 6.7
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.4 5.7 6.2
vertex 0.6 5.7 6.7
vertex 0.6 5.6 6.6
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.4 5.7 6.3
vertex 0.3 5.7 6.1
vertex 0.3 5.8 6.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.4 5.7 6.3
vertex 0.3 5.8 6.2
vertex -0.4 5.8 6.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.5 5.9 5.9
vertex 0.2 5.9 5.7
vertex 0.2 5.8 5.7
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.5 5.9 5.9
vertex 0.2 5.8 5.7
vertex -0.5 5.8 5.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.5 5.8 5.9
vertex 0.2 5.8 5.7
vertex 0.3 5.7 6.1
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.5 5.8 5.9
vertex 0.3 5.7 6.1
vertex -0.4 5.7 6.3
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.2 5.9 5.7
vertex -0.5 5.9 5.9
vertex -0.4 5.8 6.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.2 5.9 5.7
vertex -0.4 5.8 6.4
vertex 0.3 5.8 6.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.5 5.9 5.9
vertex -0.5 5.8 5.9
vertex -0.4 5.7 6.3
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.5 5.9 5.9
vertex -0.4 5.7 6.3
vertex -0.4 5.8 6.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.2 5.8 5.7
vertex 0.2 5.9 5.7
vertex 0.3 5.8 6.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.2 5.8 5.7
vertex 0.3 5.8 6.2
vertex 0.3 5.7 6.1
endloop
endfacet
facet normal 0.3 -0.2 0.9
outer loop
vertex -0.3 5.5 6.6
vertex -0.2 5.5 6.6
vertex -0.2 5.6 6.6
endloop
endfacet
facet normal 0.3 -0.2 0.9
outer loop
vertex -0.3 5.5 6.6
vertex -0.2 5.6 6.6
vertex -0.3 5.6 6.7
endloop
endfacet
facet normal -0.3 0.2 -0.9
outer loop
vertex -0.3 5.6 6.6
vertex -0.2 5.6 6.5
vertex -0.2 5.5 6.5
endloop
endfacet
facet normal -0.3 0.2 -0.9
outer loop
vertex -0.3 5.6 6.6
vertex -0.2 5.5 6.5
vertex -0.3 5.5 6.5
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex -0.3 5.5 6.5
vertex -0.2 5.5 6.5
vertex -0.2 5.5 6.6
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex -0.3 5.5 6.5
vertex -0.2 5.5 6.6
vertex -0.3 5.5 6.6
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex -0.2 5.6 6.5
vertex -0.3 5.6 6.6
vertex -0.3 5.6 6.7
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex -0.2 5.6 6.5
vertex -0.3 5.6 6.7
vertex -0.2 5.6 6.6
endloop
endfacet
facet normal -1 0 0.3
outer loop
vertex -0.3 5.6 6.6
vertex -0.3 5.5 6.5
vertex -0.3 5.5 6.6
endloop
endfacet
facet normal -1 0 0.3
outer loop
vertex -0.3 5.6 6.6
vertex -0.3 5.5 6.6
vertex -0.3 5.6 6.7
endloop
endfacet
facet normal 1 0 -0.3
outer loop
vertex -0.2 5.5 6.5
vertex -0.2 5.6 6.5
vertex -0.2 5.6 6.6
endloop
endfacet
facet normal 1 0 -0.3
outer loop
vertex -0.2 5.5 6.5
vertex -0.2 5.6 6.6
vertex -0.2 5.5 6.6
endloop
endfacet
facet normal 0.3 -0.2 0.9
outer loop
vertex 0.3 5.5 6.5
vertex 0.4 5.5 6.4
vertex 0.4 5.6 6.5
endloop
endfacet
facet normal 0.3 -0.2 0.9
outer loop
vertex 0.3 5.5 6.5
vertex 0.4 5.6 6.5
vertex 0.3 5.6 6.5
endloop
endfacet
facet normal -0.3 0.2 -0.9
outer loop
vertex 0.2 5.6 6.4
vertex 0.4 5.6 6.4
vertex 0.3 5.5 6.3
endloop
endfacet
facet normal -0.3 0.2 -0.9
outer loop
vertex 0.2 5.6 6.4
vertex 0.3 5.5 6.3
vertex 0.2 5.5 6.4
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex 0.2 5.5 6.4
vertex 0.3 5.5 6.3
vertex 0.4 5.5 6.4
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex 0.2 5.5 6.4
vertex 0.4 5.5 6.4
vertex 0.3 5.5 6.5
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex 0.4 5.6 6.4
vertex 0.2 5.6 6.4
vertex 0.3 5.6 6.5
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex 0.4 5.6 6.4
vertex 0.3 5.6 6.5
vertex 0.4 5.6 6.5
endloop
endfacet
facet normal -1 0 0.3
outer loop
vertex 0.2 5.6 6.4
vertex 0.2 5.5 6.4
vertex 0.3 5.5 6.5
endloop
endfacet
facet normal -1 0 0.3
outer loop
vertex 0.2 5.6 6.4
vertex 0.3 5.5 6.5
vertex 0.3 5.6 6.5
endloop
endfacet
facet normal 1 0 -0.3
outer loop
vertex 0.3 5.5 6.3
vertex 0.4 5.6 6.4
vertex 0.4 5.6 6.5
endloop
endfacet
facet normal 1 0 -0.3
outer loop
vertex 0.3 5.5 6.3
vertex 0.4 5.6 6.5
vertex 0.4 5.5 6.4
endloop
endfacet
facet normal 0.3 -0.2 0.9
outer loop
vertex -0.4 5.3 6.2
vertex -0.3 5.3 6.2
vertex -0.3 5.4 6.2
endloop
endfacet
facet normal 0.3 -0.2 0.9
outer loop
vertex -0.4 5.3 6.2
vertex -0.3 5.4 6.2
vertex -0.4 5.4 6.2
endloop
endfacet
facet normal -0.3 0.2 -0.9
outer loop
vertex -0.4 5.5 6.1
vertex -0.4 5.5 6
vertex -0.4 5.4 6
endloop
endfacet
facet normal -0.3 0.2 -0.9
outer loop
vertex -0.4 5.5 6.1
vertex -0.4 5.4 6
vertex -0.4 5.4 6
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex -0.4 5.4 6
vertex -0.4 5.4 6
vertex -0.3 5.3 6.2
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex -0.4 5.4 6
vertex -0.3 5.3 6.2
vertex -0.4 5.3 6.2
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex -0.4 5.5 6
vertex -0.4 5.5 6.1
vertex -0.4 5.4 6.2
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex -0.4 5.5 6
vertex -0.4 5.4 6.2
vertex -0.3 5.4 6.2
endloop
endfacet
facet normal -1 0 0.3
outer loop
vertex -0.4 5.5 6.1
vertex -0.4 5.4 6
vertex -0.4 5.3 6.2
endloop
endfacet
facet normal -1 0 0.3
outer loop
vertex -0.4 5.5 6.1
vertex -0.4 5.3 6.2
vertex -0.4 5.4 6.2
endloop
endfacet
facet normal 1 0 -0.3
outer loop
vertex -0.4 5.4 6
vertex -0.4 5.5 6
vertex -0.3 5.4 6.2
endloop
endfacet
facet normal 1 0 -0.3
outer loop
vertex -0.4 5.4 6
vertex -0.3 5.4 6.2
vertex -0.3 5.3 6.2
endloop
endfacet
facet normal 0.3 -0.2 0.9
outer loop
vertex -0.4 5.4 5.9
vertex -0.3 5.4 5.9
vertex -0.3 5.5 6
endloop
endfacet
facet normal 0.3 -0.2 0.9
outer loop
vertex -0.4 5.4 5.9
vertex -0.3 5.5 6
vertex -0.4 5.5 6
endloop
endfacet
facet normal -0.3 0.2 -0.9
outer loop
vertex -0.5 5.5 5.8
vertex -0.4 5.5 5.8
vertex -0.4 5.4 5.8
endloop
endfacet
facet normal -0.3 0.2 -0.9
outer loop
vertex -0.5 5.5 5.8
vertex -0.4 5.4 5.8
vertex -0.5 5.4 5.8
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex -0.5 5.4 5.8
vertex -0.4 5.4 5.8
vertex -0.3 5.4 5.9
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex -0.5 5.4 5.8
vertex -0.3 5.4 5.9
vertex -0.4 5.4 5.9
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex -0.4 5.5 5.8
vertex -0.5 5.5 5.8
vertex -0.4 5.5 6
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex -0.4 5.5 5.8
vertex -0.4 5.5 6
vertex -0.3 5.5 6
endloop
endfacet
facet normal -1 0 0.3
outer loop
vertex -0.5 5.5 5.8
vertex -0.5 5.4 5.8
vertex -0.4 5.4 5.9
endloop
endfacet
facet normal -1 0 0.3
outer loop
vertex -0.5 5.5 5.8
vertex -0.4 5.4 5.9
vertex -0.4 5.5 6
endloop
endfacet
facet normal 1 0 -0.3
outer loop
vertex -0.4 5.4 5.8
vertex -0.4 5.5 5.8
vertex -0.3 5.5 6
endloop
endfacet
facet normal 1 0 -0.3
outer loop
vertex -0.4 5.4 5.8
vertex -0.3 5.5 6
vertex -0.3 5.4 5.9
endloop
endfacet
facet normal 0.3 -0.2 0.9
outer loop
vertex -0.1 5.3 6.1
vertex 0 5.3 6.1
vertex 0 5.4 6.1
endloop
endfacet
facet normal 0.3 -0.2 0.9
outer loop
vertex -0.1 5.3 6.1
vertex 0 5.4 6.1
vertex -0.1 5.4 6.1
endloop
endfacet
facet normal -0.3 0.2 -0.9
outer loop
vertex -0.2 5.5 6
vertex -0.1 5.5 6
vertex -0.1 5.4 5.9
endloop
endfacet
facet normal -0.3 0.2 -0.9
outer loop
vertex -0.2 5.5 6
vertex -0.1 5.4 5.9
vertex -0.2 5.4 6
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex -0.2 5.4 6
vertex -0.1 5.4 5.9
vertex 0 5.3 6.1
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex -0.2 5.4 6
vertex 0 5.3 6.1
vertex -0.1 5.3 6.1
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex -0.1 5.5 6
vertex -0.2 5.5 6
vertex -0.1 5.4 6.1
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex -0.1 5.5 6
vertex -0.1 5.4 6.1
vertex 0 5.4 6.1
endloop
endfacet
facet normal -1 0 0.3
outer loop
vertex -0.2 5.5 6
vertex -0.2 5.4 6
vertex -0.1 5.3 6.1
endloop
endfacet
facet normal -1 0 0.3
outer loop
vertex -0.2 5.5 6
vertex -0.1 5.3 6.1
vertex -0.1 5.4 6.1
endloop
endfacet
facet normal 1 0 -0.3
outer loop
vertex -0.1 5.4 5.9
vertex -0.1 5.5 6
vertex 0 5.4 6.1
endloop
endfacet
facet normal 1 0 -0.3
outer loop
vertex -0.1 5.4 5.9
vertex 0 5.4 6.1
vertex 0 5.3 6.1
endloop
endfacet
facet normal 0.3 -0.2 0.9
outer loop
vertex -0.1 5.4 5.9
vertex -0.1 5.4 5.8
vertex -0.1 5.5 5.9
endloop
endfacet
facet normal 0.3 -0.2 0.9
outer loop
vertex -0.1 5.4 5.9
vertex -0.1 5.5 5.9
vertex -0.1 5.5 5.9
endloop
endfacet
facet normal -0.3 0.2 -0.9
outer loop
vertex -0.2 5.5 5.8
vertex -0.1 5.5 5.7
vertex -0.1 5.4 5.7
endloop
endfacet
facet normal -0.3 0.2 -0.9
outer loop
vertex -0.2 5.5 5.8
vertex -0.1 5.4 5.7
vertex -0.2 5.4 5.7
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex -0.2 5.4 5.7
vertex -0.1 5.4 5.7
vertex -0.1 5.4 5.8
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex -0.2 5.4 5.7
vertex -0.1 5.4 5.8
vertex -0.1 5.4 5.9
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex -0.1 5.5 5.7
vertex -0.2 5.5 5.8
vertex -0.1 5.5 5.9
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex -0.1 5.5 5.7
vertex -0.1 5.5 5.9
vertex -0.1 5.5 5.9
endloop
endfacet
facet normal -1 0 0.3
outer loop
vertex -0.2 5.5 5.8
vertex -0.2 5.4 5.7
vertex -0.1 5.4 5.9
endloop
endfacet
facet normal -1 0 0.3
outer loop
vertex -0.2 5.5 5.8
vertex -0.1 5.4 5.9
vertex -0.1 5.5 5.9
endloop
endfacet
facet normal 1 0 -0.3
outer loop
vertex -0.1 5.4 5.7
vertex -0.1 5.5 5.7
vertex -0.1 5.5 5.9
endloop
endfacet
facet normal 1 0 -0.3
outer loop
vertex -0.1 5.4 5.7
vertex -0.1 5.5 5.9
vertex -0.1 5.4 5.8
endloop
endfacet
facet normal 0.3 -0.2 0.9
outer loop
vertex 0.2 5.3 6
vertex 0.2 5.3 6
vertex 0.2 5.4 6
endloop
endfacet
facet normal 0.3 -0.2 0.9
outer loop
vertex 0.2 5.3 6
vertex 0.2 5.4 6
vertex 0.2 5.4 6.1
endloop
endfacet
facet normal -0.3 0.2 -0.9
outer loop
vertex 0.1 5.5 5.9
vertex 0.2 5.5 5.9
vertex 0.2 5.4 5.9
endloop
endfacet
facet normal -0.3 0.2 -0.9
outer loop
vertex 0.1 5.5 5.9
vertex 0.2 5.4 5.9
vertex 0.1 5.4 5.9
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex 0.1 5.4 5.9
vertex 0.2 5.4 5.9
vertex 0.2 5.3 6
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex 0.1 5.4 5.9
vertex 0.2 5.3 6
vertex 0.2 5.3 6
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex 0.2 5.5 5.9
vertex 0.1 5.5 5.9
vertex 0.2 5.4 6.1
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex 0.2 5.5 5.9
vertex 0.2 5.4 6.1
vertex 0.2 5.4 6
endloop
endfacet
facet normal -1 0 0.3
outer loop
vertex 0.1 5.5 5.9
vertex 0.1 5.4 5.9
vertex 0.2 5.3 6
endloop
endfacet
facet normal -1 0 0.3
outer loop
vertex 0.1 5.5 5.9
vertex 0.2 5.3 6
vertex 0.2 5.4 6.1
endloop
endfacet
facet normal 1 0 -0.3
outer loop
vertex 0.2 5.4 5.9
vertex 0.2 5.5 5.9
vertex 0.2 5.4 6
endloop
endfacet
facet normal 1 0 -0.3
outer loop
vertex 0.2 5.4 5.9
vertex 0.2 5.4 6
vertex 0.2 5.3 6
endloop
endfacet
facet normal 0.3 -0.2 0.9
outer loop
vertex 0.1 5.4 5.8
vertex 0.2 5.4 5.8
vertex 0.2 5.5 5.8
endloop
endfacet
facet normal 0.3 -0.2 0.9
outer loop
vertex 0.1 5.4 5.8
vertex 0.2 5.5 5.8
vertex 0.1 5.5 5.8
endloop
endfacet
facet normal -0.3 0.2 -0.9
outer loop
vertex 0.1 5.5 5.7
vertex 0.2 5.5 5.6
vertex 0.2 5.4 5.6
endloop
endfacet
facet normal -0.3 0.2 -0.9
outer loop
vertex 0.1 5.5 5.7
vertex 0.2 5.4 5.6
vertex 0.1 5.4 5.6
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex 0.1 5.4 5.6
vertex 0.2 5.4 5.6
vertex 0.2 5.4 5.8
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex 0.1 5.4 5.6
vertex 0.2 5.4 5.8
vertex 0.1 5.4 5.8
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex 0.2 5.5 5.6
vertex 0.1 5.5 5.7
vertex 0.1 5.5 5.8
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex 0.2 5.5 5.6
vertex 0.1 5.5 5.8
vertex 0.2 5.5 5.8
endloop
endfacet
facet normal -1 0 0.3
outer loop
vertex 0.1 5.5 5.7
vertex 0.1 5.4 5.6
vertex 0.1 5.4 5.8
endloop
endfacet
facet normal -1 0 0.3
outer loop
vertex 0.1 5.5 5.7
vertex 0.1 5.4 5.8
vertex 0.1 5.5 5.8
endloop
endfacet
facet normal 1 0 -0.3
outer loop
vertex 0.2 5.4 5.6
vertex 0.2 5.5 5.6
vertex 0.2 5.5 5.8
endloop
endfacet
facet normal 1 0 -0.3
outer loop
vertex 0.2 5.4 5.6
vertex 0.2 5.5 5.8
vertex 0.2 5.4 5.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6.4 0.3 -0.2
vertex -6.1 0.3 -0.4
vertex -6.1 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6.4 0.3 -0.2
vertex -6.1 -0.8 -0.4
vertex -6.4 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6.1 0.3 -0.4
vertex -6.1 0.3 0
vertex -6.1 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6.1 0.3 -0.4
vertex -6.1 -0.8 0
vertex -6.1 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6.1 0.3 0
vertex -6.4 0.3 -0.2
vertex -6.4 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6.1 0.3 0
vertex -6.4 -0.8 -0.2
vertex -6.1 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6.4 0.3 -0.2
vertex -6.1 0.3 0
vertex -6.1 0.3 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6.4 -0.8 -0.2
vertex -6.1 -0.8 -0.4
vertex -6.1 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6.2 0.1 -0.2
vertex -6.2 0.4 -0.4
vertex -5.4 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6.2 0.1 -0.2
vertex -5.4 0.4 -0.4
vertex -5.4 0.1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6.2 0.4 -0.4
vertex -6.2 0.4 0
vertex -5.4 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6.2 0.4 -0.4
vertex -5.4 0.4 0
vertex -5.4 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6.2 0.4 0
vertex -6.2 0.1 -0.2
vertex -5.4 0.1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6.2 0.4 0
vertex -5.4 0.1 -0.2
vertex -5.4 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6.2 0.1 -0.2
vertex -6.2 0.4 0
vertex -6.2 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5.4 0.1 -0.2
vertex -5.4 0.4 -0.4
vertex -5.4 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5.3 0.3 -0.2
vertex -4.9 0.3 -0.4
vertex -4.9 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5.3 0.3 -0.2
vertex -4.9 -0.8 -0.4
vertex -5.3 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.9 0.3 -0.4
vertex -4.9 0.3 0
vertex -4.9 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.9 0.3 -0.4
vertex -4.9 -0.8 0
vertex -4.9 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.9 0.3 0
vertex -5.3 0.3 -0.2
vertex -5.3 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.9 0.3 0
vertex -5.3 -0.8 -0.2
vertex -4.9 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5.3 0.3 -0.2
vertex -4.9 0.3 0
vertex -4.9 0.3 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5.3 -0.8 -0.2
vertex -4.9 -0.8 -0.4
vertex -4.9 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.5 0.3 -0.2
vertex -4.1 0.3 -0.4
vertex -4.1 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.5 0.3 -0.2
vertex -4.1 -0.8 -0.4
vertex -4.5 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.1 0.3 -0.4
vertex -4.1 0.3 0
vertex -4.1 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.1 0.3 -0.4
vertex -4.1 -0.8 0
vertex -4.1 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.1 0.3 0
vertex -4.5 0.3 -0.2
vertex -4.5 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.1 0.3 0
vertex -4.5 -0.8 -0.2
vertex -4.1 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.5 0.3 -0.2
vertex -4.1 0.3 0
vertex -4.1 0.3 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.5 -0.8 -0.2
vertex -4.1 -0.8 -0.4
vertex -4.1 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5 -1 -0.2
vertex -5 -0.7 -0.4
vertex -4.3 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5 -1 -0.2
vertex -4.3 -0.7 -0.4
vertex -4.3 -1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5 -0.7 -0.4
vertex -5 -0.7 0
vertex -4.3 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5 -0.7 -0.4
vertex -4.3 -0.7 0
vertex -4.3 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5 -0.7 0
vertex -5 -1 -0.2
vertex -4.3 -1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5 -0.7 0
vertex -4.3 -1 -0.2
vertex -4.3 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5 -1 -0.2
vertex -5 -0.7 0
vertex -5 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.3 -1 -0.2
vertex -4.3 -0.7 -0.4
vertex -4.3 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5 0.1 -0.2
vertex -5 0.4 -0.4
vertex -4.3 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5 0.1 -0.2
vertex -4.3 0.4 -0.4
vertex -4.3 0.1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5 0.4 -0.4
vertex -5 0.4 0
vertex -4.3 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5 0.4 -0.4
vertex -4.3 0.4 0
vertex -4.3 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5 0.4 0
vertex -5 0.1 -0.2
vertex -4.3 0.1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5 0.4 0
vertex -4.3 0.1 -0.2
vertex -4.3 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5 0.1 -0.2
vertex -5 0.4 0
vertex -5 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.3 0.1 -0.2
vertex -4.3 0.4 -0.4
vertex -4.3 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.1 0.3 -0.2
vertex -3.8 0.3 -0.4
vertex -3.8 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.1 0.3 -0.2
vertex -3.8 -0.8 -0.4
vertex -4.1 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.8 0.3 -0.4
vertex -3.8 0.3 0
vertex -3.8 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.8 0.3 -0.4
vertex -3.8 -0.8 0
vertex -3.8 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.8 0.3 0
vertex -4.1 0.3 -0.2
vertex -4.1 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.8 0.3 0
vertex -4.1 -0.8 -0.2
vertex -3.8 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.1 0.3 -0.2
vertex -3.8 0.3 0
vertex -3.8 0.3 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.1 -0.8 -0.2
vertex -3.8 -0.8 -0.4
vertex -3.8 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.3 0.3 -0.2
vertex -3 0.3 -0.4
vertex -3 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.3 0.3 -0.2
vertex -3 -0.8 -0.4
vertex -3.3 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3 0.3 -0.4
vertex -3 0.3 0
vertex -3 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3 0.3 -0.4
vertex -3 -0.8 0
vertex -3 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3 0.3 0
vertex -3.3 0.3 -0.2
vertex -3.3 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3 0.3 0
vertex -3.3 -0.8 -0.2
vertex -3 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.3 0.3 -0.2
vertex -3 0.3 0
vertex -3 0.3 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.3 -0.8 -0.2
vertex -3 -0.8 -0.4
vertex -3 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.9 -1 -0.2
vertex -3.9 -0.7 -0.4
vertex -3.1 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.9 -1 -0.2
vertex -3.1 -0.7 -0.4
vertex -3.1 -1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.9 -0.7 -0.4
vertex -3.9 -0.7 0
vertex -3.1 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.9 -0.7 -0.4
vertex -3.1 -0.7 0
vertex -3.1 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.9 -0.7 0
vertex -3.9 -1 -0.2
vertex -3.1 -1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.9 -0.7 0
vertex -3.1 -1 -0.2
vertex -3.1 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.9 -1 -0.2
vertex -3.9 -0.7 0
vertex -3.9 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.1 -1 -0.2
vertex -3.1 -0.7 -0.4
vertex -3.1 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.9 0.1 -0.2
vertex -3.9 0.4 -0.4
vertex -3.1 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.9 0.1 -0.2
vertex -3.1 0.4 -0.4
vertex -3.1 0.1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.9 0.4 -0.4
vertex -3.9 0.4 0
vertex -3.1 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.9 0.4 -0.4
vertex -3.1 0.4 0
vertex -3.1 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.9 0.4 0
vertex -3.9 0.1 -0.2
vertex -3.1 0.1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.9 0.4 0
vertex -3.1 0.1 -0.2
vertex -3.1 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.9 0.1 -0.2
vertex -3.9 0.4 0
vertex -3.9 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.1 0.1 -0.2
vertex -3.1 0.4 -0.4
vertex -3.1 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3 0.3 -0.2
vertex -2.6 0.3 -0.4
vertex -2.6 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3 0.3 -0.2
vertex -2.6 -0.8 -0.4
vertex -3 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.6 0.3 -0.4
vertex -2.6 0.3 0
vertex -2.6 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.6 0.3 -0.4
vertex -2.6 -0.8 0
vertex -2.6 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.6 0.3 0
vertex -3 0.3 -0.2
vertex -3 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.6 0.3 0
vertex -3 -0.8 -0.2
vertex -2.6 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3 0.3 -0.2
vertex -2.6 0.3 0
vertex -2.6 0.3 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3 -0.8 -0.2
vertex -2.6 -0.8 -0.4
vertex -2.6 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.9 -0.4 -0.2
vertex -2.7 -0.2 -0.4
vertex -1.9 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.9 -0.4 -0.2
vertex -1.9 -0.7 -0.4
vertex -2.1 -1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.7 -0.2 -0.4
vertex -2.7 -0.2 0
vertex -1.9 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.7 -0.2 -0.4
vertex -1.9 -0.7 0
vertex -1.9 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.7 -0.2 0
vertex -2.9 -0.4 -0.2
vertex -2.1 -1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.7 -0.2 0
vertex -2.1 -1 -0.2
vertex -1.9 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.9 -0.4 -0.2
vertex -2.7 -0.2 0
vertex -2.7 -0.2 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.1 -1 -0.2
vertex -1.9 -0.7 -0.4
vertex -1.9 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.6 -0.4 -0.2
vertex -2.8 -0.2 -0.4
vertex -2 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.6 -0.4 -0.2
vertex -2 0.4 -0.4
vertex -1.8 0.1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.8 -0.2 -0.4
vertex -2.8 -0.2 0
vertex -2 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.8 -0.2 -0.4
vertex -2 0.4 0
vertex -2 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.8 -0.2 0
vertex -2.6 -0.4 -0.2
vertex -1.8 0.1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.8 -0.2 0
vertex -1.8 0.1 -0.2
vertex -2 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.6 -0.4 -0.2
vertex -2.8 -0.2 0
vertex -2.8 -0.2 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.8 0.1 -0.2
vertex -2 0.4 -0.4
vertex -2 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 0.3 -0.2
vertex 0.1 0.3 -0.4
vertex 0.1 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 0.3 -0.2
vertex 0.1 -0.8 -0.4
vertex -0.3 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.1 0.3 -0.4
vertex 0.1 0.3 0
vertex 0.1 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.1 0.3 -0.4
vertex 0.1 -0.8 0
vertex 0.1 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.1 0.3 0
vertex -0.3 0.3 -0.2
vertex -0.3 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.1 0.3 0
vertex -0.3 -0.8 -0.2
vertex 0.1 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 0.3 -0.2
vertex 0.1 0.3 0
vertex 0.1 0.3 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 -0.8 -0.2
vertex 0.1 -0.8 -0.4
vertex 0.1 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 -1 -0.2
vertex -0.3 -0.7 -0.4
vertex 0.3 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 -1 -0.2
vertex 0.3 -0.7 -0.4
vertex 0.3 -1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 -0.7 -0.4
vertex -0.3 -0.7 0
vertex 0.3 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 -0.7 -0.4
vertex 0.3 -0.7 0
vertex 0.3 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 -0.7 0
vertex -0.3 -1 -0.2
vertex 0.3 -1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 -0.7 0
vertex 0.3 -1 -0.2
vertex 0.3 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 -1 -0.2
vertex -0.3 -0.7 0
vertex -0.3 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.3 -1 -0.2
vertex 0.3 -0.7 -0.4
vertex 0.3 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 0.1 -0.2
vertex -0.3 0.4 -0.4
vertex 0.3 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 0.1 -0.2
vertex 0.3 0.4 -0.4
vertex 0.3 0.1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 0.4 -0.4
vertex -0.3 0.4 0
vertex 0.3 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 0.4 -0.4
vertex 0.3 0.4 0
vertex 0.3 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 0.4 0
vertex -0.3 0.1 -0.2
vertex 0.3 0.1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 0.4 0
vertex 0.3 0.1 -0.2
vertex 0.3 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 0.1 -0.2
vertex -0.3 0.4 0
vertex -0.3 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.3 0.1 -0.2
vertex 0.3 0.4 -0.4
vertex 0.3 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.5 0.3 -0.2
vertex 0.8 0.3 -0.4
vertex 0.8 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.5 0.3 -0.2
vertex 0.8 -0.8 -0.4
vertex 0.5 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.8 0.3 -0.4
vertex 0.8 0.3 0
vertex 0.8 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.8 0.3 -0.4
vertex 0.8 -0.8 0
vertex 0.8 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.8 0.3 0
vertex 0.5 0.3 -0.2
vertex 0.5 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.8 0.3 0
vertex 0.5 -0.8 -0.2
vertex 0.8 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.5 0.3 -0.2
vertex 0.8 0.3 0
vertex 0.8 0.3 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.5 -0.8 -0.2
vertex 0.8 -0.8 -0.4
vertex 0.8 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.9 -0.9 -0.2
vertex 0.6 -0.7 -0.4
vertex 1.4 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.9 -0.9 -0.2
vertex 1.4 0.4 -0.4
vertex 1.7 0.2 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.6 -0.7 -0.4
vertex 0.6 -0.7 0
vertex 1.4 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.6 -0.7 -0.4
vertex 1.4 0.4 0
vertex 1.4 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.6 -0.7 0
vertex 0.9 -0.9 -0.2
vertex 1.7 0.2 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.6 -0.7 0
vertex 1.7 0.2 -0.2
vertex 1.4 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.9 -0.9 -0.2
vertex 0.6 -0.7 0
vertex 0.6 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.7 0.2 -0.2
vertex 1.4 0.4 -0.4
vertex 1.4 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.3 0.3 -0.2
vertex 1.6 0.3 -0.4
vertex 1.6 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.3 0.3 -0.2
vertex 1.6 -0.8 -0.4
vertex 1.3 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.6 0.3 -0.4
vertex 1.6 0.3 0
vertex 1.6 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.6 0.3 -0.4
vertex 1.6 -0.8 0
vertex 1.6 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.6 0.3 0
vertex 1.3 0.3 -0.2
vertex 1.3 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.6 0.3 0
vertex 1.3 -0.8 -0.2
vertex 1.6 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.3 0.3 -0.2
vertex 1.6 0.3 0
vertex 1.6 0.3 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.3 -0.8 -0.2
vertex 1.6 -0.8 -0.4
vertex 1.6 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 -1 -0.2
vertex 1.9 -0.7 -0.4
vertex 2.7 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 -1 -0.2
vertex 2.7 -0.7 -0.4
vertex 2.7 -1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 -0.7 -0.4
vertex 1.9 -0.7 0
vertex 2.7 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 -0.7 -0.4
vertex 2.7 -0.7 0
vertex 2.7 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 -0.7 0
vertex 1.9 -1 -0.2
vertex 2.7 -1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 -0.7 0
vertex 2.7 -1 -0.2
vertex 2.7 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 -1 -0.2
vertex 1.9 -0.7 0
vertex 1.9 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.7 -1 -0.2
vertex 2.7 -0.7 -0.4
vertex 2.7 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.1 -0.8 -0.2
vertex 1.8 -0.8 -0.4
vertex 1.8 -0.2 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.1 -0.8 -0.2
vertex 1.8 -0.2 -0.4
vertex 2.1 -0.2 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.8 -0.8 -0.4
vertex 1.8 -0.8 0
vertex 1.8 -0.2 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.8 -0.8 -0.4
vertex 1.8 -0.2 0
vertex 1.8 -0.2 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.8 -0.8 0
vertex 2.1 -0.8 -0.2
vertex 2.1 -0.2 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.8 -0.8 0
vertex 2.1 -0.2 -0.2
vertex 1.8 -0.2 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.1 -0.8 -0.2
vertex 1.8 -0.8 0
vertex 1.8 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.1 -0.2 -0.2
vertex 1.8 -0.2 -0.4
vertex 1.8 -0.2 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 -0.5 -0.2
vertex 1.9 -0.1 -0.4
vertex 2.7 -0.1 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 -0.5 -0.2
vertex 2.7 -0.1 -0.4
vertex 2.7 -0.5 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 -0.1 -0.4
vertex 1.9 -0.1 0
vertex 2.7 -0.1 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 -0.1 -0.4
vertex 2.7 -0.1 0
vertex 2.7 -0.1 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 -0.1 0
vertex 1.9 -0.5 -0.2
vertex 2.7 -0.5 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 -0.1 0
vertex 2.7 -0.5 -0.2
vertex 2.7 -0.1 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 -0.5 -0.2
vertex 1.9 -0.1 0
vertex 1.9 -0.1 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.7 -0.5 -0.2
vertex 2.7 -0.1 -0.4
vertex 2.7 -0.1 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.9 -0.2 -0.2
vertex 2.6 -0.2 -0.4
vertex 2.6 0.3 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.9 -0.2 -0.2
vertex 2.6 0.3 -0.4
vertex 2.9 0.3 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.6 -0.2 -0.4
vertex 2.6 -0.2 0
vertex 2.6 0.3 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.6 -0.2 -0.4
vertex 2.6 0.3 0
vertex 2.6 0.3 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.6 -0.2 0
vertex 2.9 -0.2 -0.2
vertex 2.9 0.3 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.6 -0.2 0
vertex 2.9 0.3 -0.2
vertex 2.6 0.3 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.9 -0.2 -0.2
vertex 2.6 -0.2 0
vertex 2.6 -0.2 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.9 0.3 -0.2
vertex 2.6 0.3 -0.4
vertex 2.6 0.3 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 0.1 -0.2
vertex 1.9 0.4 -0.4
vertex 2.7 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 0.1 -0.2
vertex 2.7 0.4 -0.4
vertex 2.7 0.1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 0.4 -0.4
vertex 1.9 0.4 0
vertex 2.7 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 0.4 -0.4
vertex 2.7 0.4 0
vertex 2.7 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 0.4 0
vertex 1.9 0.1 -0.2
vertex 2.7 0.1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 0.4 0
vertex 2.7 0.1 -0.2
vertex 2.7 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 0.1 -0.2
vertex 1.9 0.4 0
vertex 1.9 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.7 0.1 -0.2
vertex 2.7 0.4 -0.4
vertex 2.7 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.2 0.3 -0.2
vertex 3.5 0.3 -0.4
vertex 3.5 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.2 0.3 -0.2
vertex 3.5 -0.8 -0.4
vertex 3.2 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.5 0.3 -0.4
vertex 3.5 0.3 0
vertex 3.5 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.5 0.3 -0.4
vertex 3.5 -0.8 0
vertex 3.5 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.5 0.3 0
vertex 3.2 0.3 -0.2
vertex 3.2 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.5 0.3 0
vertex 3.2 -0.8 -0.2
vertex 3.5 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.2 0.3 -0.2
vertex 3.5 0.3 0
vertex 3.5 0.3 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.2 -0.8 -0.2
vertex 3.5 -0.8 -0.4
vertex 3.5 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.1 -1 -0.2
vertex 3.1 -0.7 -0.4
vertex 3.8 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.1 -1 -0.2
vertex 3.8 -0.7 -0.4
vertex 3.8 -1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.1 -0.7 -0.4
vertex 3.1 -0.7 0
vertex 3.8 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.1 -0.7 -0.4
vertex 3.8 -0.7 0
vertex 3.8 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.1 -0.7 0
vertex 3.1 -1 -0.2
vertex 3.8 -1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.1 -0.7 0
vertex 3.8 -1 -0.2
vertex 3.8 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.1 -1 -0.2
vertex 3.1 -0.7 0
vertex 3.1 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.8 -1 -0.2
vertex 3.8 -0.7 -0.4
vertex 3.8 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.1 0.1 -0.2
vertex 3.1 0.4 -0.4
vertex 3.8 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.1 0.1 -0.2
vertex 3.8 0.4 -0.4
vertex 3.8 0.1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.1 0.4 -0.4
vertex 3.1 0.4 0
vertex 3.8 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.1 0.4 -0.4
vertex 3.8 0.4 0
vertex 3.8 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.1 0.4 0
vertex 3.1 0.1 -0.2
vertex 3.8 0.1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.1 0.4 0
vertex 3.8 0.1 -0.2
vertex 3.8 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.1 0.1 -0.2
vertex 3.1 0.4 0
vertex 3.1 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.8 0.1 -0.2
vertex 3.8 0.4 -0.4
vertex 3.8 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4 0.3 -0.2
vertex 4.3 0.3 -0.4
vertex 4.3 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4 0.3 -0.2
vertex 4.3 -0.8 -0.4
vertex 4 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.3 0.3 -0.4
vertex 4.3 0.3 0
vertex 4.3 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.3 0.3 -0.4
vertex 4.3 -0.8 0
vertex 4.3 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.3 0.3 0
vertex 4 0.3 -0.2
vertex 4 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.3 0.3 0
vertex 4 -0.8 -0.2
vertex 4.3 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4 0.3 -0.2
vertex 4.3 0.3 0
vertex 4.3 0.3 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4 -0.8 -0.2
vertex 4.3 -0.8 -0.4
vertex 4.3 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.2 -1 -0.2
vertex 4.2 -0.7 -0.4
vertex 4.8 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.2 -1 -0.2
vertex 4.8 -0.7 -0.4
vertex 4.8 -1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.2 -0.7 -0.4
vertex 4.2 -0.7 0
vertex 4.8 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.2 -0.7 -0.4
vertex 4.8 -0.7 0
vertex 4.8 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.2 -0.7 0
vertex 4.2 -1 -0.2
vertex 4.8 -1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.2 -0.7 0
vertex 4.8 -1 -0.2
vertex 4.8 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.2 -1 -0.2
vertex 4.2 -0.7 0
vertex 4.2 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.8 -1 -0.2
vertex 4.8 -0.7 -0.4
vertex 4.8 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.2 0.1 -0.2
vertex 4.2 0.4 -0.4
vertex 4.8 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.2 0.1 -0.2
vertex 4.8 0.4 -0.4
vertex 4.8 0.1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.2 0.4 -0.4
vertex 4.2 0.4 0
vertex 4.8 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.2 0.4 -0.4
vertex 4.8 0.4 0
vertex 4.8 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.2 0.4 0
vertex 4.2 0.1 -0.2
vertex 4.8 0.1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.2 0.4 0
vertex 4.8 0.1 -0.2
vertex 4.8 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.2 0.1 -0.2
vertex 4.2 0.4 0
vertex 4.2 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.8 0.1 -0.2
vertex 4.8 0.4 -0.4
vertex 4.8 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.6 0.2 -0.2
vertex 4.9 0.3 -0.4
vertex 5.1 -0.2 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.6 0.2 -0.2
vertex 5.1 -0.2 -0.4
vertex 4.8 -0.3 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.9 0.3 -0.4
vertex 4.9 0.3 0
vertex 5.1 -0.2 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.9 0.3 -0.4
vertex 5.1 -0.2 0
vertex 5.1 -0.2 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.9 0.3 0
vertex 4.6 0.2 -0.2
vertex 4.8 -0.3 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.9 0.3 0
vertex 4.8 -0.3 -0.2
vertex 5.1 -0.2 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.6 0.2 -0.2
vertex 4.9 0.3 0
vertex 4.9 0.3 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.8 -0.3 -0.2
vertex 5.1 -0.2 -0.4
vertex 5.1 -0.2 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5 -0.9 -0.2
vertex 4.7 -0.8 -0.4
vertex 4.9 -0.2 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5 -0.9 -0.2
vertex 4.9 -0.2 -0.4
vertex 5.2 -0.3 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.7 -0.8 -0.4
vertex 4.7 -0.8 0
vertex 4.9 -0.2 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.7 -0.8 -0.4
vertex 4.9 -0.2 0
vertex 4.9 -0.2 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.7 -0.8 0
vertex 5 -0.9 -0.2
vertex 5.2 -0.3 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.7 -0.8 0
vertex 5.2 -0.3 -0.2
vertex 4.9 -0.2 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5 -0.9 -0.2
vertex 4.7 -0.8 0
vertex 4.7 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.2 -0.3 -0.2
vertex 4.9 -0.2 -0.4
vertex 4.9 -0.2 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.1 0.3 -0.2
vertex 5.5 0.3 -0.4
vertex 5.5 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.1 0.3 -0.2
vertex 5.5 -0.8 -0.4
vertex 5.1 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.5 0.3 -0.4
vertex 5.5 0.3 0
vertex 5.5 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.5 0.3 -0.4
vertex 5.5 -0.8 0
vertex 5.5 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.5 0.3 0
vertex 5.1 0.3 -0.2
vertex 5.1 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.5 0.3 0
vertex 5.1 -0.8 -0.2
vertex 5.5 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.1 0.3 -0.2
vertex 5.5 0.3 0
vertex 5.5 0.3 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.1 -0.8 -0.2
vertex 5.5 -0.8 -0.4
vertex 5.5 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.4 -1 -0.2
vertex 5.4 -0.7 -0.4
vertex 6.1 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.4 -1 -0.2
vertex 6.1 -0.7 -0.4
vertex 6.1 -1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.4 -0.7 -0.4
vertex 5.4 -0.7 0
vertex 6.1 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.4 -0.7 -0.4
vertex 6.1 -0.7 0
vertex 6.1 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.4 -0.7 0
vertex 5.4 -1 -0.2
vertex 6.1 -1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.4 -0.7 0
vertex 6.1 -1 -0.2
vertex 6.1 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.4 -1 -0.2
vertex 5.4 -0.7 0
vertex 5.4 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 6.1 -1 -0.2
vertex 6.1 -0.7 -0.4
vertex 6.1 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.4 -0.5 -0.2
vertex 5.4 -0.1 -0.4
vertex 6 -0.1 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.4 -0.5 -0.2
vertex 6 -0.1 -0.4
vertex 6 -0.5 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.4 -0.1 -0.4
vertex 5.4 -0.1 0
vertex 6 -0.1 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.4 -0.1 -0.4
vertex 6 -0.1 0
vertex 6 -0.1 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.4 -0.1 0
vertex 5.4 -0.5 -0.2
vertex 6 -0.5 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.4 -0.1 0
vertex 6 -0.5 -0.2
vertex 6 -0.1 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.4 -0.5 -0.2
vertex 5.4 -0.1 0
vertex 5.4 -0.1 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 6 -0.5 -0.2
vertex 6 -0.1 -0.4
vertex 6 -0.1 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.4 0.1 -0.2
vertex 5.4 0.4 -0.4
vertex 6.1 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.4 0.1 -0.2
vertex 6.1 0.4 -0.4
vertex 6.1 0.1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.4 0.4 -0.4
vertex 5.4 0.4 0
vertex 6.1 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.4 0.4 -0.4
vertex 6.1 0.4 0
vertex 6.1 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.4 0.4 0
vertex 5.4 0.1 -0.2
vertex 6.1 0.1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.4 0.4 0
vertex 6.1 0.1 -0.2
vertex 6.1 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.4 0.1 -0.2
vertex 5.4 0.4 0
vertex 5.4 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 6.1 0.1 -0.2
vertex 6.1 0.4 -0.4
vertex 6.1 0.4 0
endloop
endfacet
endsolid room01
```

</details>

<details name="corridor">
<summary><b>ROOM 02 // STEP CLOSER — Something climbed out of the monitor...</b></summary>

```stl
solid room02
facet normal 0 0 1
outer loop
vertex -7 -6.5 0.5
vertex 7 -6.5 0.5
vertex 7 6.5 0.5
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -7 -6.5 0.5
vertex 7 6.5 0.5
vertex -7 6.5 0.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -7 6.5 0
vertex 7 6.5 0
vertex 7 -6.5 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -7 6.5 0
vertex 7 -6.5 0
vertex -7 -6.5 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -7 -6.5 0
vertex 7 -6.5 0
vertex 7 -6.5 0.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -7 -6.5 0
vertex 7 -6.5 0.5
vertex -7 -6.5 0.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7 6.5 0
vertex -7 6.5 0
vertex -7 6.5 0.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7 6.5 0
vertex -7 6.5 0.5
vertex 7 6.5 0.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -7 6.5 0
vertex -7 -6.5 0
vertex -7 -6.5 0.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -7 6.5 0
vertex -7 -6.5 0.5
vertex -7 6.5 0.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 7 -6.5 0
vertex 7 6.5 0
vertex 7 6.5 0.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 7 -6.5 0
vertex 7 6.5 0.5
vertex 7 -6.5 0.5
endloop
endfacet
facet normal 0.6 -0.4 0.6
outer loop
vertex -5.9 -0.2 2.1
vertex -2.2 2.3 0.3
vertex -2.7 4.4 2.1
endloop
endfacet
facet normal 0.6 -0.4 0.6
outer loop
vertex -5.9 -0.2 2.1
vertex -2.7 4.4 2.1
vertex -6.3 1.9 4
endloop
endfacet
facet normal -0.6 0.4 -0.6
outer loop
vertex -6.6 2.1 3.7
vertex -2.9 4.6 1.9
vertex -2.5 2.5 0
endloop
endfacet
facet normal -0.6 0.4 -0.6
outer loop
vertex -6.6 2.1 3.7
vertex -2.5 2.5 0
vertex -6.1 0 1.9
endloop
endfacet
facet normal 0.2 -0.7 -0.7
outer loop
vertex -6.1 0 1.9
vertex -2.5 2.5 0
vertex -2.2 2.3 0.3
endloop
endfacet
facet normal 0.2 -0.7 -0.7
outer loop
vertex -6.1 0 1.9
vertex -2.2 2.3 0.3
vertex -5.9 -0.2 2.1
endloop
endfacet
facet normal -0.2 0.7 0.7
outer loop
vertex -2.9 4.6 1.9
vertex -6.6 2.1 3.7
vertex -6.3 1.9 4
endloop
endfacet
facet normal -0.2 0.7 0.7
outer loop
vertex -2.9 4.6 1.9
vertex -6.3 1.9 4
vertex -2.7 4.4 2.1
endloop
endfacet
facet normal -0.8 -0.5 0.4
outer loop
vertex -6.6 2.1 3.7
vertex -6.1 0 1.9
vertex -5.9 -0.2 2.1
endloop
endfacet
facet normal -0.8 -0.5 0.4
outer loop
vertex -6.6 2.1 3.7
vertex -5.9 -0.2 2.1
vertex -6.3 1.9 4
endloop
endfacet
facet normal 0.8 0.5 -0.4
outer loop
vertex -2.5 2.5 0
vertex -2.9 4.6 1.9
vertex -2.7 4.4 2.1
endloop
endfacet
facet normal 0.8 0.5 -0.4
outer loop
vertex -2.5 2.5 0
vertex -2.7 4.4 2.1
vertex -2.2 2.3 0.3
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.6 1.8 0.6
vertex -1.9 1.3 0.5
vertex -1.5 0.7 4.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.6 1.8 0.6
vertex -1.5 0.7 4.2
vertex -1.3 1 4.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.9 1.3 0.5
vertex -1.3 1.3 0.4
vertex -1.1 0.7 4.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.9 1.3 0.5
vertex -1.1 0.7 4.2
vertex -1.5 0.7 4.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.3 1.3 0.4
vertex -1.6 1.8 0.6
vertex -1.3 1 4.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.3 1.3 0.4
vertex -1.3 1 4.2
vertex -1.1 0.7 4.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.6 1.8 0.6
vertex -1.3 1.3 0.4
vertex -1.9 1.3 0.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.3 1 4.2
vertex -1.5 0.7 4.2
vertex -1.1 0.7 4.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.3 1.1 4.2
vertex -1.5 0.7 4.2
vertex -1.2 0.8 7.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.3 1.1 4.2
vertex -1.2 0.8 7.4
vertex -0.9 1.3 7.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.5 0.7 4.2
vertex -1.1 0.7 4.2
vertex -0.6 0.8 7.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.5 0.7 4.2
vertex -0.6 0.8 7.4
vertex -1.2 0.8 7.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.1 0.7 4.2
vertex -1.3 1.1 4.2
vertex -0.9 1.3 7.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.1 0.7 4.2
vertex -0.9 1.3 7.4
vertex -0.6 0.8 7.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.3 1.1 4.2
vertex -1.1 0.7 4.2
vertex -1.5 0.7 4.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.9 1.3 7.4
vertex -1.2 0.8 7.4
vertex -0.6 0.8 7.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.6 2.1 0.6
vertex 1.3 1.6 0.5
vertex 1.2 0.9 4.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.6 2.1 0.6
vertex 1.2 0.9 4.2
vertex 1.4 1.2 4.3
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.3 1.6 0.5
vertex 1.9 1.6 0.5
vertex 1.6 0.9 4.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.3 1.6 0.5
vertex 1.6 0.9 4.2
vertex 1.2 0.9 4.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 1.6 0.5
vertex 1.6 2.1 0.6
vertex 1.4 1.2 4.3
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 1.6 0.5
vertex 1.4 1.2 4.3
vertex 1.6 0.9 4.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.6 2.1 0.6
vertex 1.9 1.6 0.5
vertex 1.3 1.6 0.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.4 1.2 4.3
vertex 1.2 0.9 4.2
vertex 1.6 0.9 4.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.4 1.3 4.2
vertex 1.2 0.9 4.2
vertex 0.6 0.8 7.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.4 1.3 4.2
vertex 0.6 0.8 7.4
vertex 0.9 1.3 7.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.2 0.9 4.2
vertex 1.6 0.9 4.2
vertex 1.2 0.8 7.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.2 0.9 4.2
vertex 1.2 0.8 7.4
vertex 0.6 0.8 7.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.6 0.9 4.2
vertex 1.4 1.3 4.2
vertex 0.9 1.3 7.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.6 0.9 4.2
vertex 0.9 1.3 7.4
vertex 1.2 0.8 7.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.4 1.3 4.2
vertex 1.6 0.9 4.2
vertex 1.2 0.9 4.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.9 1.3 7.4
vertex 0.6 0.8 7.4
vertex 1.2 0.8 7.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.1 0.2 10.3
vertex 1.1 0.2 10.3
vertex 1.1 1.2 10.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.1 0.2 10.3
vertex 1.1 1.2 10.5
vertex -1.1 1.2 10.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.1 1.8 7.5
vertex 1.1 1.8 7.5
vertex 1.1 0.8 7.3
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.1 1.8 7.5
vertex 1.1 0.8 7.3
vertex -1.1 0.8 7.3
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.1 0.8 7.3
vertex 1.1 0.8 7.3
vertex 1.1 0.2 10.3
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.1 0.8 7.3
vertex 1.1 0.2 10.3
vertex -1.1 0.2 10.3
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.1 1.8 7.5
vertex -1.1 1.8 7.5
vertex -1.1 1.2 10.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.1 1.8 7.5
vertex -1.1 1.2 10.5
vertex 1.1 1.2 10.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.1 1.8 7.5
vertex -1.1 0.8 7.3
vertex -1.1 0.2 10.3
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.1 1.8 7.5
vertex -1.1 0.2 10.3
vertex -1.1 1.2 10.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.1 0.8 7.3
vertex 1.1 1.8 7.5
vertex 1.1 1.2 10.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.1 0.8 7.3
vertex 1.1 1.2 10.5
vertex 1.1 0.2 10.3
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.3 1 9.8
vertex -0.9 0.9 9.6
vertex -2.4 -1.6 8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.3 1 9.8
vertex -2.4 -1.6 8
vertex -2.7 -1.5 8.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.9 0.9 9.6
vertex -1 0.7 10
vertex -2.4 -1.7 8.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.9 0.9 9.6
vertex -2.4 -1.7 8.4
vertex -2.4 -1.6 8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1 0.7 10
vertex -1.3 1 9.8
vertex -2.7 -1.5 8.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1 0.7 10
vertex -2.7 -1.5 8.2
vertex -2.4 -1.7 8.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.3 1 9.8
vertex -1 0.7 10
vertex -0.9 0.9 9.6
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.7 -1.5 8.2
vertex -2.4 -1.6 8
vertex -2.4 -1.7 8.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.7 -1.6 8.2
vertex -2.4 -1.5 8
vertex -2.1 -5 7.1
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.7 -1.6 8.2
vertex -2.1 -5 7.1
vertex -2.4 -5 7.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.4 -1.5 8
vertex -2.4 -1.6 8.4
vertex -2.1 -5 7.3
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.4 -1.5 8
vertex -2.1 -5 7.3
vertex -2.1 -5 7.1
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.4 -1.6 8.4
vertex -2.7 -1.6 8.2
vertex -2.4 -5 7.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.4 -1.6 8.4
vertex -2.4 -5 7.2
vertex -2.1 -5 7.3
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.7 -1.6 8.2
vertex -2.4 -1.6 8.4
vertex -2.4 -1.5 8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.4 -5 7.2
vertex -2.1 -5 7.1
vertex -2.1 -5 7.3
endloop
endfacet
facet normal -0.1 1 0.2
outer loop
vertex -2.8 -4.9 7.5
vertex -1.8 -4.7 7.5
vertex -1.8 -4.6 7.2
endloop
endfacet
facet normal -0.1 1 0.2
outer loop
vertex -2.8 -4.9 7.5
vertex -1.8 -4.6 7.2
vertex -2.8 -4.8 7.2
endloop
endfacet
facet normal 0.1 -1 -0.2
outer loop
vertex -2.6 -5.9 6.9
vertex -1.6 -5.7 6.9
vertex -1.6 -5.8 7.2
endloop
endfacet
facet normal 0.1 -1 -0.2
outer loop
vertex -2.6 -5.9 6.9
vertex -1.6 -5.8 7.2
vertex -2.6 -6 7.2
endloop
endfacet
facet normal 0 -0.2 1
outer loop
vertex -2.6 -6 7.2
vertex -1.6 -5.8 7.2
vertex -1.8 -4.7 7.5
endloop
endfacet
facet normal 0 -0.2 1
outer loop
vertex -2.6 -6 7.2
vertex -1.8 -4.7 7.5
vertex -2.8 -4.9 7.5
endloop
endfacet
facet normal 0 0.2 -1
outer loop
vertex -1.6 -5.7 6.9
vertex -2.6 -5.9 6.9
vertex -2.8 -4.8 7.2
endloop
endfacet
facet normal 0 0.2 -1
outer loop
vertex -1.6 -5.7 6.9
vertex -2.8 -4.8 7.2
vertex -1.8 -4.6 7.2
endloop
endfacet
facet normal -1 -0.1 0
outer loop
vertex -2.6 -5.9 6.9
vertex -2.6 -6 7.2
vertex -2.8 -4.9 7.5
endloop
endfacet
facet normal -1 -0.1 0
outer loop
vertex -2.6 -5.9 6.9
vertex -2.8 -4.9 7.5
vertex -2.8 -4.8 7.2
endloop
endfacet
facet normal 1 0.1 0
outer loop
vertex -1.6 -5.8 7.2
vertex -1.6 -5.7 6.9
vertex -1.8 -4.6 7.2
endloop
endfacet
facet normal 1 0.1 0
outer loop
vertex -1.6 -5.8 7.2
vertex -1.8 -4.6 7.2
vertex -1.8 -4.7 7.5
endloop
endfacet
facet normal 0 0.8 -0.6
outer loop
vertex -2.6 -4.9 7.3
vertex -2.8 -5 7.2
vertex -3.2 -4.4 7.9
endloop
endfacet
facet normal 0 0.8 -0.6
outer loop
vertex -2.6 -4.9 7.3
vertex -3.2 -4.4 7.9
vertex -3.1 -4.4 7.9
endloop
endfacet
facet normal -0.8 -0.6 0
outer loop
vertex -2.8 -5 7.2
vertex -2.7 -5.1 7.4
vertex -3.2 -4.5 7.9
endloop
endfacet
facet normal -0.8 -0.6 0
outer loop
vertex -2.8 -5 7.2
vertex -3.2 -4.5 7.9
vertex -3.2 -4.4 7.9
endloop
endfacet
facet normal 0.7 -0.1 0.7
outer loop
vertex -2.7 -5.1 7.4
vertex -2.6 -4.9 7.3
vertex -3.1 -4.4 7.9
endloop
endfacet
facet normal 0.7 -0.1 0.7
outer loop
vertex -2.7 -5.1 7.4
vertex -3.1 -4.4 7.9
vertex -3.2 -4.5 7.9
endloop
endfacet
facet normal 0.5 -0.6 -0.7
outer loop
vertex -2.6 -4.9 7.3
vertex -2.7 -5.1 7.4
vertex -2.8 -5 7.2
endloop
endfacet
facet normal -0.5 0.6 0.7
outer loop
vertex -3.1 -4.4 7.9
vertex -3.2 -4.4 7.9
vertex -3.2 -4.5 7.9
endloop
endfacet
facet normal 0.3 0.7 -0.7
outer loop
vertex -2.4 -4.8 7.3
vertex -2.6 -4.8 7.2
vertex -2.8 -3.7 8.2
endloop
endfacet
facet normal 0.3 0.7 -0.7
outer loop
vertex -2.4 -4.8 7.3
vertex -2.8 -3.7 8.2
vertex -2.8 -3.7 8.2
endloop
endfacet
facet normal -1 -0.2 0
outer loop
vertex -2.6 -4.8 7.2
vertex -2.6 -4.9 7.4
vertex -2.8 -3.7 8.3
endloop
endfacet
facet normal -1 -0.2 0
outer loop
vertex -2.6 -4.8 7.2
vertex -2.8 -3.7 8.3
vertex -2.8 -3.7 8.2
endloop
endfacet
facet normal 0.6 -0.4 0.7
outer loop
vertex -2.6 -4.9 7.4
vertex -2.4 -4.8 7.3
vertex -2.8 -3.7 8.2
endloop
endfacet
facet normal 0.6 -0.4 0.7
outer loop
vertex -2.6 -4.9 7.4
vertex -2.8 -3.7 8.2
vertex -2.8 -3.7 8.3
endloop
endfacet
facet normal 0.2 -0.8 -0.6
outer loop
vertex -2.4 -4.8 7.3
vertex -2.6 -4.9 7.4
vertex -2.6 -4.8 7.2
endloop
endfacet
facet normal -0.2 0.8 0.6
outer loop
vertex -2.8 -3.7 8.2
vertex -2.8 -3.7 8.2
vertex -2.8 -3.7 8.3
endloop
endfacet
facet normal 0.4 0.6 -0.7
outer loop
vertex -2.1 -4.7 7.3
vertex -2.4 -4.7 7.2
vertex -2.5 -3.5 8.3
endloop
endfacet
facet normal 0.4 0.6 -0.7
outer loop
vertex -2.1 -4.7 7.3
vertex -2.5 -3.5 8.3
vertex -2.4 -3.5 8.3
endloop
endfacet
facet normal -1 -0.1 0
outer loop
vertex -2.4 -4.7 7.2
vertex -2.3 -4.8 7.4
vertex -2.5 -3.5 8.4
endloop
endfacet
facet normal -1 -0.1 0
outer loop
vertex -2.4 -4.7 7.2
vertex -2.5 -3.5 8.4
vertex -2.5 -3.5 8.3
endloop
endfacet
facet normal 0.6 -0.4 0.7
outer loop
vertex -2.3 -4.8 7.4
vertex -2.1 -4.7 7.3
vertex -2.4 -3.5 8.3
endloop
endfacet
facet normal 0.6 -0.4 0.7
outer loop
vertex -2.3 -4.8 7.4
vertex -2.4 -3.5 8.3
vertex -2.5 -3.5 8.4
endloop
endfacet
facet normal 0.1 -0.8 -0.6
outer loop
vertex -2.1 -4.7 7.3
vertex -2.3 -4.8 7.4
vertex -2.4 -4.7 7.2
endloop
endfacet
facet normal -0.1 0.8 0.6
outer loop
vertex -2.4 -3.5 8.3
vertex -2.5 -3.5 8.3
vertex -2.5 -3.5 8.4
endloop
endfacet
facet normal 0.5 0.6 -0.7
outer loop
vertex -1.9 -4.7 7.3
vertex -2.1 -4.7 7.2
vertex -2.1 -3.6 8.2
endloop
endfacet
facet normal 0.5 0.6 -0.7
outer loop
vertex -1.9 -4.7 7.3
vertex -2.1 -3.6 8.2
vertex -2 -3.6 8.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.1 -4.7 7.2
vertex -2.1 -4.8 7.4
vertex -2.1 -3.6 8.3
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.1 -4.7 7.2
vertex -2.1 -3.6 8.3
vertex -2.1 -3.6 8.2
endloop
endfacet
facet normal 0.5 -0.5 0.7
outer loop
vertex -2.1 -4.8 7.4
vertex -1.9 -4.7 7.3
vertex -2 -3.6 8.2
endloop
endfacet
facet normal 0.5 -0.5 0.7
outer loop
vertex -2.1 -4.8 7.4
vertex -2 -3.6 8.2
vertex -2.1 -3.6 8.3
endloop
endfacet
facet normal 0 -0.8 -0.6
outer loop
vertex -1.9 -4.7 7.3
vertex -2.1 -4.8 7.4
vertex -2.1 -4.7 7.2
endloop
endfacet
facet normal 0 0.8 0.6
outer loop
vertex -2 -3.6 8.2
vertex -2.1 -3.6 8.2
vertex -2.1 -3.6 8.3
endloop
endfacet
facet normal 0.6 0.4 -0.7
outer loop
vertex -1.6 -4.9 7.3
vertex -1.8 -4.8 7.2
vertex -1.6 -3.9 7.9
endloop
endfacet
facet normal 0.6 0.4 -0.7
outer loop
vertex -1.6 -4.9 7.3
vertex -1.6 -3.9 7.9
vertex -1.6 -3.9 7.9
endloop
endfacet
facet normal -1 0.2 0
outer loop
vertex -1.8 -4.8 7.2
vertex -1.9 -4.9 7.4
vertex -1.6 -3.9 7.9
endloop
endfacet
facet normal -1 0.2 0
outer loop
vertex -1.8 -4.8 7.2
vertex -1.6 -3.9 7.9
vertex -1.6 -3.9 7.9
endloop
endfacet
facet normal 0.4 -0.5 0.8
outer loop
vertex -1.9 -4.9 7.4
vertex -1.6 -4.9 7.3
vertex -1.6 -3.9 7.9
endloop
endfacet
facet normal 0.4 -0.5 0.8
outer loop
vertex -1.9 -4.9 7.4
vertex -1.6 -3.9 7.9
vertex -1.6 -3.9 7.9
endloop
endfacet
facet normal -0.1 -0.8 -0.5
outer loop
vertex -1.6 -4.9 7.3
vertex -1.9 -4.9 7.4
vertex -1.8 -4.8 7.2
endloop
endfacet
facet normal 0.1 0.8 0.5
outer loop
vertex -1.6 -3.9 7.9
vertex -1.6 -3.9 7.9
vertex -1.6 -3.9 7.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.9 0.8 9.8
vertex 1.2 1.1 9.6
vertex 2.6 -1.5 8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.9 0.8 9.8
vertex 2.6 -1.5 8
vertex 2.3 -1.7 8.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.2 1.1 9.6
vertex 1.3 0.9 10
vertex 2.6 -1.6 8.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.2 1.1 9.6
vertex 2.6 -1.6 8.4
vertex 2.6 -1.5 8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.3 0.9 10
vertex 0.9 0.8 9.8
vertex 2.3 -1.7 8.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.3 0.9 10
vertex 2.3 -1.7 8.2
vertex 2.6 -1.6 8.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.9 0.8 9.8
vertex 1.3 0.9 10
vertex 1.2 1.1 9.6
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.3 -1.7 8.2
vertex 2.6 -1.5 8
vertex 2.6 -1.6 8.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.3 -1.6 8.2
vertex 2.6 -1.6 8
vertex 2.3 -5 7.1
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.3 -1.6 8.2
vertex 2.3 -5 7.1
vertex 2 -5 7.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.6 -1.6 8
vertex 2.6 -1.7 8.4
vertex 2.3 -5 7.3
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.6 -1.6 8
vertex 2.3 -5 7.3
vertex 2.3 -5 7.1
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.6 -1.7 8.4
vertex 2.3 -1.6 8.2
vertex 2 -5 7.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.6 -1.7 8.4
vertex 2 -5 7.2
vertex 2.3 -5 7.3
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.3 -1.6 8.2
vertex 2.6 -1.7 8.4
vertex 2.6 -1.6 8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2 -5 7.2
vertex 2.3 -5 7.1
vertex 2.3 -5 7.3
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex 1.8 -4.7 7.5
vertex 2.8 -4.9 7.5
vertex 2.8 -4.8 7.2
endloop
endfacet
facet normal 0.1 1 0.2
outer loop
vertex 1.8 -4.7 7.5
vertex 2.8 -4.8 7.2
vertex 1.8 -4.6 7.2
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex 1.6 -5.7 6.9
vertex 2.6 -5.9 6.9
vertex 2.6 -6 7.2
endloop
endfacet
facet normal -0.1 -1 -0.2
outer loop
vertex 1.6 -5.7 6.9
vertex 2.6 -6 7.2
vertex 1.6 -5.8 7.2
endloop
endfacet
facet normal 0 -0.2 1
outer loop
vertex 1.6 -5.8 7.2
vertex 2.6 -6 7.2
vertex 2.8 -4.9 7.5
endloop
endfacet
facet normal 0 -0.2 1
outer loop
vertex 1.6 -5.8 7.2
vertex 2.8 -4.9 7.5
vertex 1.8 -4.7 7.5
endloop
endfacet
facet normal 0 0.2 -1
outer loop
vertex 2.6 -5.9 6.9
vertex 1.6 -5.7 6.9
vertex 1.8 -4.6 7.2
endloop
endfacet
facet normal 0 0.2 -1
outer loop
vertex 2.6 -5.9 6.9
vertex 1.8 -4.6 7.2
vertex 2.8 -4.8 7.2
endloop
endfacet
facet normal -1 0.1 0
outer loop
vertex 1.6 -5.7 6.9
vertex 1.6 -5.8 7.2
vertex 1.8 -4.7 7.5
endloop
endfacet
facet normal -1 0.1 0
outer loop
vertex 1.6 -5.7 6.9
vertex 1.8 -4.7 7.5
vertex 1.8 -4.6 7.2
endloop
endfacet
facet normal 1 -0.1 0
outer loop
vertex 2.6 -6 7.2
vertex 2.6 -5.9 6.9
vertex 2.8 -4.8 7.2
endloop
endfacet
facet normal 1 -0.1 0
outer loop
vertex 2.6 -6 7.2
vertex 2.8 -4.8 7.2
vertex 2.8 -4.9 7.5
endloop
endfacet
facet normal 0.3 0.7 -0.6
outer loop
vertex 1.9 -4.8 7.3
vertex 1.7 -4.8 7.2
vertex 1.5 -4.2 7.9
endloop
endfacet
facet normal 0.3 0.7 -0.6
outer loop
vertex 1.9 -4.8 7.3
vertex 1.5 -4.2 7.9
vertex 1.6 -4.2 7.9
endloop
endfacet
facet normal -0.9 -0.3 0
outer loop
vertex 1.7 -4.8 7.2
vertex 1.7 -4.9 7.4
vertex 1.5 -4.2 7.9
endloop
endfacet
facet normal -0.9 -0.3 0
outer loop
vertex 1.7 -4.8 7.2
vertex 1.5 -4.2 7.9
vertex 1.5 -4.2 7.9
endloop
endfacet
facet normal 0.7 -0.3 0.7
outer loop
vertex 1.7 -4.9 7.4
vertex 1.9 -4.8 7.3
vertex 1.6 -4.2 7.9
endloop
endfacet
facet normal 0.7 -0.3 0.7
outer loop
vertex 1.7 -4.9 7.4
vertex 1.6 -4.2 7.9
vertex 1.5 -4.2 7.9
endloop
endfacet
facet normal 0.3 -0.7 -0.7
outer loop
vertex 1.9 -4.8 7.3
vertex 1.7 -4.9 7.4
vertex 1.7 -4.8 7.2
endloop
endfacet
facet normal -0.3 0.7 0.7
outer loop
vertex 1.6 -4.2 7.9
vertex 1.5 -4.2 7.9
vertex 1.5 -4.2 7.9
endloop
endfacet
facet normal 0.5 0.5 -0.7
outer loop
vertex 2.1 -4.7 7.3
vertex 1.9 -4.7 7.2
vertex 2.1 -3.6 8.2
endloop
endfacet
facet normal 0.5 0.5 -0.7
outer loop
vertex 2.1 -4.7 7.3
vertex 2.1 -3.6 8.2
vertex 2.1 -3.6 8.2
endloop
endfacet
facet normal -1 0.1 0
outer loop
vertex 1.9 -4.7 7.2
vertex 1.9 -4.8 7.4
vertex 2.1 -3.6 8.3
endloop
endfacet
facet normal -1 0.1 0
outer loop
vertex 1.9 -4.7 7.2
vertex 2.1 -3.6 8.3
vertex 2.1 -3.6 8.2
endloop
endfacet
facet normal 0.5 -0.5 0.7
outer loop
vertex 1.9 -4.8 7.4
vertex 2.1 -4.7 7.3
vertex 2.1 -3.6 8.2
endloop
endfacet
facet normal 0.5 -0.5 0.7
outer loop
vertex 1.9 -4.8 7.4
vertex 2.1 -3.6 8.2
vertex 2.1 -3.6 8.3
endloop
endfacet
facet normal 0 -0.8 -0.6
outer loop
vertex 2.1 -4.7 7.3
vertex 1.9 -4.8 7.4
vertex 1.9 -4.7 7.2
endloop
endfacet
facet normal 0 0.8 0.6
outer loop
vertex 2.1 -3.6 8.2
vertex 2.1 -3.6 8.2
vertex 2.1 -3.6 8.3
endloop
endfacet
facet normal 0.6 0.5 -0.7
outer loop
vertex 2.4 -4.8 7.3
vertex 2.2 -4.7 7.2
vertex 2.5 -3.4 8.3
endloop
endfacet
facet normal 0.6 0.5 -0.7
outer loop
vertex 2.4 -4.8 7.3
vertex 2.5 -3.4 8.3
vertex 2.5 -3.5 8.3
endloop
endfacet
facet normal -1 0.2 0
outer loop
vertex 2.2 -4.7 7.2
vertex 2.2 -4.8 7.4
vertex 2.5 -3.5 8.4
endloop
endfacet
facet normal -1 0.2 0
outer loop
vertex 2.2 -4.7 7.2
vertex 2.5 -3.5 8.4
vertex 2.5 -3.4 8.3
endloop
endfacet
facet normal 0.4 -0.6 0.7
outer loop
vertex 2.2 -4.8 7.4
vertex 2.4 -4.8 7.3
vertex 2.5 -3.5 8.3
endloop
endfacet
facet normal 0.4 -0.6 0.7
outer loop
vertex 2.2 -4.8 7.4
vertex 2.5 -3.5 8.3
vertex 2.5 -3.5 8.4
endloop
endfacet
facet normal -0.1 -0.8 -0.6
outer loop
vertex 2.4 -4.8 7.3
vertex 2.2 -4.8 7.4
vertex 2.2 -4.7 7.2
endloop
endfacet
facet normal 0.1 0.8 0.6
outer loop
vertex 2.5 -3.5 8.3
vertex 2.5 -3.4 8.3
vertex 2.5 -3.5 8.4
endloop
endfacet
facet normal 0.6 0.4 -0.7
outer loop
vertex 2.7 -4.9 7.3
vertex 2.5 -4.7 7.2
vertex 2.8 -3.7 8.2
endloop
endfacet
facet normal 0.6 0.4 -0.7
outer loop
vertex 2.7 -4.9 7.3
vertex 2.8 -3.7 8.2
vertex 2.9 -3.7 8.2
endloop
endfacet
facet normal -1 0.3 0
outer loop
vertex 2.5 -4.7 7.2
vertex 2.5 -4.9 7.4
vertex 2.8 -3.7 8.3
endloop
endfacet
facet normal -1 0.3 0
outer loop
vertex 2.5 -4.7 7.2
vertex 2.8 -3.7 8.3
vertex 2.8 -3.7 8.2
endloop
endfacet
facet normal 0.4 -0.6 0.7
outer loop
vertex 2.5 -4.9 7.4
vertex 2.7 -4.9 7.3
vertex 2.9 -3.7 8.2
endloop
endfacet
facet normal 0.4 -0.6 0.7
outer loop
vertex 2.5 -4.9 7.4
vertex 2.9 -3.7 8.2
vertex 2.8 -3.7 8.3
endloop
endfacet
facet normal -0.2 -0.8 -0.6
outer loop
vertex 2.7 -4.9 7.3
vertex 2.5 -4.9 7.4
vertex 2.5 -4.7 7.2
endloop
endfacet
facet normal 0.2 0.8 0.6
outer loop
vertex 2.9 -3.7 8.2
vertex 2.8 -3.7 8.2
vertex 2.8 -3.7 8.3
endloop
endfacet
facet normal 0.7 0.2 -0.7
outer loop
vertex 2.9 -5.1 7.3
vertex 2.7 -4.9 7.2
vertex 3.2 -4.1 7.9
endloop
endfacet
facet normal 0.7 0.2 -0.7
outer loop
vertex 2.9 -5.1 7.3
vertex 3.2 -4.1 7.9
vertex 3.2 -4.2 7.9
endloop
endfacet
facet normal -0.9 0.5 0
outer loop
vertex 2.7 -4.9 7.2
vertex 2.6 -5 7.4
vertex 3.1 -4.1 7.9
endloop
endfacet
facet normal -0.9 0.5 0
outer loop
vertex 2.7 -4.9 7.2
vertex 3.1 -4.1 7.9
vertex 3.2 -4.1 7.9
endloop
endfacet
facet normal 0.3 -0.6 0.8
outer loop
vertex 2.6 -5 7.4
vertex 2.9 -5.1 7.3
vertex 3.2 -4.2 7.9
endloop
endfacet
facet normal 0.3 -0.6 0.8
outer loop
vertex 2.6 -5 7.4
vertex 3.2 -4.2 7.9
vertex 3.1 -4.1 7.9
endloop
endfacet
facet normal -0.4 -0.8 -0.5
outer loop
vertex 2.9 -5.1 7.3
vertex 2.6 -5 7.4
vertex 2.7 -4.9 7.2
endloop
endfacet
facet normal 0.4 0.8 0.5
outer loop
vertex 3.2 -4.2 7.9
vertex 3.2 -4.1 7.9
vertex 3.1 -4.1 7.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 0.6 10.3
vertex 0.3 0.7 10.1
vertex 0.6 0.1 11.3
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 0.6 10.3
vertex 0.6 0.1 11.3
vertex 0.2 0.1 11.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.3 0.7 10.1
vertex 0 1.1 10.5
vertex 0.4 0.4 11.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.3 0.7 10.1
vertex 0.4 0.4 11.5
vertex 0.6 0.1 11.3
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0 1.1 10.5
vertex -0.3 0.6 10.3
vertex 0.2 0.1 11.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0 1.1 10.5
vertex 0.2 0.1 11.4
vertex 0.4 0.4 11.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 0.6 10.3
vertex 0 1.1 10.5
vertex 0.3 0.7 10.1
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.2 0.1 11.4
vertex 0.6 0.1 11.3
vertex 0.4 0.4 11.5
endloop
endfacet
facet normal -0.3 -0.3 0.9
outer loop
vertex -1 -1.3 13
vertex 1.2 -1.2 13.8
vertex 0.9 0.8 14.3
endloop
endfacet
facet normal -0.3 -0.3 0.9
outer loop
vertex -1 -1.3 13
vertex 0.9 0.8 14.3
vertex -1.3 0.7 13.5
endloop
endfacet
facet normal 0.3 0.3 -0.9
outer loop
vertex -0.9 1 12.6
vertex 1.2 1.1 13.4
vertex 1.5 -0.9 12.9
endloop
endfacet
facet normal 0.3 0.3 -0.9
outer loop
vertex -0.9 1 12.6
vertex 1.5 -0.9 12.9
vertex -0.6 -1 12.1
endloop
endfacet
facet normal 0.1 -1 -0.3
outer loop
vertex -0.6 -1 12.1
vertex 1.5 -0.9 12.9
vertex 1.2 -1.2 13.8
endloop
endfacet
facet normal 0.1 -1 -0.3
outer loop
vertex -0.6 -1 12.1
vertex 1.2 -1.2 13.8
vertex -1 -1.3 13
endloop
endfacet
facet normal -0.1 1 0.3
outer loop
vertex 1.2 1.1 13.4
vertex -0.9 1 12.6
vertex -1.3 0.7 13.5
endloop
endfacet
facet normal -0.1 1 0.3
outer loop
vertex 1.2 1.1 13.4
vertex -1.3 0.7 13.5
vertex 0.9 0.8 14.3
endloop
endfacet
facet normal -0.9 0 -0.3
outer loop
vertex -0.9 1 12.6
vertex -0.6 -1 12.1
vertex -1 -1.3 13
endloop
endfacet
facet normal -0.9 0 -0.3
outer loop
vertex -0.9 1 12.6
vertex -1 -1.3 13
vertex -1.3 0.7 13.5
endloop
endfacet
facet normal 0.9 0 0.3
outer loop
vertex 1.5 -0.9 12.9
vertex 1.2 1.1 13.4
vertex 0.9 0.8 14.3
endloop
endfacet
facet normal 0.9 0 0.3
outer loop
vertex 1.5 -0.9 12.9
vertex 0.9 0.8 14.3
vertex 1.2 -1.2 13.8
endloop
endfacet
facet normal -0.3 -0.3 0.9
outer loop
vertex -0.8 -0.2 12.7
vertex 1.2 -0.1 13.5
vertex 1 0.9 13.7
endloop
endfacet
facet normal -0.3 -0.3 0.9
outer loop
vertex -0.8 -0.2 12.7
vertex 1 0.9 13.7
vertex -1 0.8 13
endloop
endfacet
facet normal 0.3 0.3 -0.9
outer loop
vertex -0.4 1.4 11.2
vertex 1.7 1.5 11.9
vertex 1.8 0.5 11.6
endloop
endfacet
facet normal 0.3 0.3 -0.9
outer loop
vertex -0.4 1.4 11.2
vertex 1.8 0.5 11.6
vertex -0.2 0.4 10.9
endloop
endfacet
facet normal 0.1 -1 -0.3
outer loop
vertex -0.2 0.4 10.9
vertex 1.8 0.5 11.6
vertex 1.2 -0.1 13.5
endloop
endfacet
facet normal 0.1 -1 -0.3
outer loop
vertex -0.2 0.4 10.9
vertex 1.2 -0.1 13.5
vertex -0.8 -0.2 12.7
endloop
endfacet
facet normal -0.1 1 0.3
outer loop
vertex 1.7 1.5 11.9
vertex -0.4 1.4 11.2
vertex -1 0.8 13
endloop
endfacet
facet normal -0.1 1 0.3
outer loop
vertex 1.7 1.5 11.9
vertex -1 0.8 13
vertex 1 0.9 13.7
endloop
endfacet
facet normal -0.9 0 -0.3
outer loop
vertex -0.4 1.4 11.2
vertex -0.2 0.4 10.9
vertex -0.8 -0.2 12.7
endloop
endfacet
facet normal -0.9 0 -0.3
outer loop
vertex -0.4 1.4 11.2
vertex -0.8 -0.2 12.7
vertex -1 0.8 13
endloop
endfacet
facet normal 0.9 0 0.3
outer loop
vertex 1.8 0.5 11.6
vertex 1.7 1.5 11.9
vertex 1 0.9 13.7
endloop
endfacet
facet normal 0.9 0 0.3
outer loop
vertex 1.8 0.5 11.6
vertex 1 0.9 13.7
vertex 1.2 -0.1 13.5
endloop
endfacet
facet normal -0.3 -0.3 0.9
outer loop
vertex -0.8 -1.1 12.4
vertex -0.4 -1.1 12.5
vertex -0.6 0.3 12.9
endloop
endfacet
facet normal -0.3 -0.3 0.9
outer loop
vertex -0.8 -1.1 12.4
vertex -0.6 0.3 12.9
vertex -1 0.3 12.7
endloop
endfacet
facet normal 0.3 0.3 -0.9
outer loop
vertex -0.5 0.7 11.3
vertex -0.1 0.7 11.5
vertex 0.1 -0.6 11.1
endloop
endfacet
facet normal 0.3 0.3 -0.9
outer loop
vertex -0.5 0.7 11.3
vertex 0.1 -0.6 11.1
vertex -0.3 -0.6 11
endloop
endfacet
facet normal 0.1 -1 -0.3
outer loop
vertex -0.3 -0.6 11
vertex 0.1 -0.6 11.1
vertex -0.4 -1.1 12.5
endloop
endfacet
facet normal 0.1 -1 -0.3
outer loop
vertex -0.3 -0.6 11
vertex -0.4 -1.1 12.5
vertex -0.8 -1.1 12.4
endloop
endfacet
facet normal -0.1 1 0.3
outer loop
vertex -0.1 0.7 11.5
vertex -0.5 0.7 11.3
vertex -1 0.3 12.7
endloop
endfacet
facet normal -0.1 1 0.3
outer loop
vertex -0.1 0.7 11.5
vertex -1 0.3 12.7
vertex -0.6 0.3 12.9
endloop
endfacet
facet normal -0.9 0 -0.3
outer loop
vertex -0.5 0.7 11.3
vertex -0.3 -0.6 11
vertex -0.8 -1.1 12.4
endloop
endfacet
facet normal -0.9 0 -0.3
outer loop
vertex -0.5 0.7 11.3
vertex -0.8 -1.1 12.4
vertex -1 0.3 12.7
endloop
endfacet
facet normal 0.9 0 0.3
outer loop
vertex 0.1 -0.6 11.1
vertex -0.1 0.7 11.5
vertex -0.6 0.3 12.9
endloop
endfacet
facet normal 0.9 0 0.3
outer loop
vertex 0.1 -0.6 11.1
vertex -0.6 0.3 12.9
vertex -0.4 -1.1 12.5
endloop
endfacet
facet normal -0.3 -0.3 0.9
outer loop
vertex 1 -1 13
vertex 1.4 -1 13.2
vertex 1.2 0.4 13.6
endloop
endfacet
facet normal -0.3 -0.3 0.9
outer loop
vertex 1 -1 13
vertex 1.2 0.4 13.6
vertex 0.8 0.4 13.4
endloop
endfacet
facet normal 0.3 0.3 -0.9
outer loop
vertex 1.3 0.8 12
vertex 1.7 0.8 12.2
vertex 1.9 -0.5 11.8
endloop
endfacet
facet normal 0.3 0.3 -0.9
outer loop
vertex 1.3 0.8 12
vertex 1.9 -0.5 11.8
vertex 1.5 -0.5 11.6
endloop
endfacet
facet normal 0.1 -1 -0.3
outer loop
vertex 1.5 -0.5 11.6
vertex 1.9 -0.5 11.8
vertex 1.4 -1 13.2
endloop
endfacet
facet normal 0.1 -1 -0.3
outer loop
vertex 1.5 -0.5 11.6
vertex 1.4 -1 13.2
vertex 1 -1 13
endloop
endfacet
facet normal -0.1 1 0.3
outer loop
vertex 1.7 0.8 12.2
vertex 1.3 0.8 12
vertex 0.8 0.4 13.4
endloop
endfacet
facet normal -0.1 1 0.3
outer loop
vertex 1.7 0.8 12.2
vertex 0.8 0.4 13.4
vertex 1.2 0.4 13.6
endloop
endfacet
facet normal -0.9 0 -0.3
outer loop
vertex 1.3 0.8 12
vertex 1.5 -0.5 11.6
vertex 1 -1 13
endloop
endfacet
facet normal -0.9 0 -0.3
outer loop
vertex 1.3 0.8 12
vertex 1 -1 13
vertex 0.8 0.4 13.4
endloop
endfacet
facet normal 0.9 0 0.3
outer loop
vertex 1.9 -0.5 11.8
vertex 1.7 0.8 12.2
vertex 1.2 0.4 13.6
endloop
endfacet
facet normal 0.9 0 0.3
outer loop
vertex 1.9 -0.5 11.8
vertex 1.2 0.4 13.6
vertex 1.4 -1 13.2
endloop
endfacet
facet normal -0.3 -0.3 0.9
outer loop
vertex 0.2 -1.1 12.6
vertex 0.6 -1.1 12.7
vertex 0.4 0 13
endloop
endfacet
facet normal -0.3 -0.3 0.9
outer loop
vertex 0.2 -1.1 12.6
vertex 0.4 0 13
vertex 0.1 0 12.9
endloop
endfacet
facet normal 0.3 0.3 -0.9
outer loop
vertex 0.4 0.3 12
vertex 0.7 0.3 12.1
vertex 0.9 -0.8 11.8
endloop
endfacet
facet normal 0.3 0.3 -0.9
outer loop
vertex 0.4 0.3 12
vertex 0.9 -0.8 11.8
vertex 0.5 -0.9 11.7
endloop
endfacet
facet normal 0.1 -1 -0.3
outer loop
vertex 0.5 -0.9 11.7
vertex 0.9 -0.8 11.8
vertex 0.6 -1.1 12.7
endloop
endfacet
facet normal 0.1 -1 -0.3
outer loop
vertex 0.5 -0.9 11.7
vertex 0.6 -1.1 12.7
vertex 0.2 -1.1 12.6
endloop
endfacet
facet normal -0.1 1 0.3
outer loop
vertex 0.7 0.3 12.1
vertex 0.4 0.3 12
vertex 0.1 0 12.9
endloop
endfacet
facet normal -0.1 1 0.3
outer loop
vertex 0.7 0.3 12.1
vertex 0.1 0 12.9
vertex 0.4 0 13
endloop
endfacet
facet normal -0.9 0 -0.3
outer loop
vertex 0.4 0.3 12
vertex 0.5 -0.9 11.7
vertex 0.2 -1.1 12.6
endloop
endfacet
facet normal -0.9 0 -0.3
outer loop
vertex 0.4 0.3 12
vertex 0.2 -1.1 12.6
vertex 0.1 0 12.9
endloop
endfacet
facet normal 0.9 0 0.3
outer loop
vertex 0.9 -0.8 11.8
vertex 0.7 0.3 12.1
vertex 0.4 0 13
endloop
endfacet
facet normal 0.9 0 0.3
outer loop
vertex 0.9 -0.8 11.8
vertex 0.4 0 13
vertex 0.6 -1.1 12.7
endloop
endfacet
facet normal -0.3 -0.3 0.9
outer loop
vertex -0.4 -0.8 11.5
vertex 0.4 -0.8 11.8
vertex 0.3 -0.1 12
endloop
endfacet
facet normal -0.3 -0.3 0.9
outer loop
vertex -0.4 -0.8 11.5
vertex 0.3 -0.1 12
vertex -0.5 -0.1 11.7
endloop
endfacet
facet normal 0.3 0.3 -0.9
outer loop
vertex -0.3 0 11.3
vertex 0.5 0 11.6
vertex 0.6 -0.7 11.5
endloop
endfacet
facet normal 0.3 0.3 -0.9
outer loop
vertex -0.3 0 11.3
vertex 0.6 -0.7 11.5
vertex -0.2 -0.7 11.2
endloop
endfacet
facet normal 0.1 -1 -0.3
outer loop
vertex -0.2 -0.7 11.2
vertex 0.6 -0.7 11.5
vertex 0.4 -0.8 11.8
endloop
endfacet
facet normal 0.1 -1 -0.3
outer loop
vertex -0.2 -0.7 11.2
vertex 0.4 -0.8 11.8
vertex -0.4 -0.8 11.5
endloop
endfacet
facet normal -0.1 1 0.3
outer loop
vertex 0.5 0 11.6
vertex -0.3 0 11.3
vertex -0.5 -0.1 11.7
endloop
endfacet
facet normal -0.1 1 0.3
outer loop
vertex 0.5 0 11.6
vertex -0.5 -0.1 11.7
vertex 0.3 -0.1 12
endloop
endfacet
facet normal -0.9 0 -0.3
outer loop
vertex -0.3 0 11.3
vertex -0.2 -0.7 11.2
vertex -0.4 -0.8 11.5
endloop
endfacet
facet normal -0.9 0 -0.3
outer loop
vertex -0.3 0 11.3
vertex -0.4 -0.8 11.5
vertex -0.5 -0.1 11.7
endloop
endfacet
facet normal 0.9 0 0.3
outer loop
vertex 0.6 -0.7 11.5
vertex 0.5 0 11.6
vertex 0.3 -0.1 12
endloop
endfacet
facet normal 0.9 0 0.3
outer loop
vertex 0.6 -0.7 11.5
vertex 0.3 -0.1 12
vertex 0.4 -0.8 11.8
endloop
endfacet
facet normal -0.3 -0.3 0.9
outer loop
vertex 0.9 -0.7 11.9
vertex 1.7 -0.7 12.2
vertex 1.6 0 12.4
endloop
endfacet
facet normal -0.3 -0.3 0.9
outer loop
vertex 0.9 -0.7 11.9
vertex 1.6 0 12.4
vertex 0.8 -0.1 12.1
endloop
endfacet
facet normal 0.3 0.3 -0.9
outer loop
vertex 0.9 0 11.8
vertex 1.7 0.1 12.1
vertex 1.8 -0.6 11.9
endloop
endfacet
facet normal 0.3 0.3 -0.9
outer loop
vertex 0.9 0 11.8
vertex 1.8 -0.6 11.9
vertex 1 -0.6 11.6
endloop
endfacet
facet normal 0.1 -1 -0.3
outer loop
vertex 1 -0.6 11.6
vertex 1.8 -0.6 11.9
vertex 1.7 -0.7 12.2
endloop
endfacet
facet normal 0.1 -1 -0.3
outer loop
vertex 1 -0.6 11.6
vertex 1.7 -0.7 12.2
vertex 0.9 -0.7 11.9
endloop
endfacet
facet normal -0.1 1 0.3
outer loop
vertex 1.7 0.1 12.1
vertex 0.9 0 11.8
vertex 0.8 -0.1 12.1
endloop
endfacet
facet normal -0.1 1 0.3
outer loop
vertex 1.7 0.1 12.1
vertex 0.8 -0.1 12.1
vertex 1.6 0 12.4
endloop
endfacet
facet normal -0.9 0 -0.3
outer loop
vertex 0.9 0 11.8
vertex 1 -0.6 11.6
vertex 0.9 -0.7 11.9
endloop
endfacet
facet normal -0.9 0 -0.3
outer loop
vertex 0.9 0 11.8
vertex 0.9 -0.7 11.9
vertex 0.8 -0.1 12.1
endloop
endfacet
facet normal 0.9 0 0.3
outer loop
vertex 1.8 -0.6 11.9
vertex 1.7 0.1 12.1
vertex 1.6 0 12.4
endloop
endfacet
facet normal 0.9 0 0.3
outer loop
vertex 1.8 -0.6 11.9
vertex 1.6 0 12.4
vertex 1.7 -0.7 12.2
endloop
endfacet
facet normal -0.3 -0.3 0.9
outer loop
vertex 0.2 -0.7 10.7
vertex 1.7 -0.6 11.3
vertex 1.5 0.7 11.6
endloop
endfacet
facet normal -0.3 -0.3 0.9
outer loop
vertex 0.2 -0.7 10.7
vertex 1.5 0.7 11.6
vertex 0 0.6 11.1
endloop
endfacet
facet normal 0.3 0.3 -0.9
outer loop
vertex 0.1 0.7 10.7
vertex 1.7 0.8 11.3
vertex 1.9 -0.5 10.9
endloop
endfacet
facet normal 0.3 0.3 -0.9
outer loop
vertex 0.1 0.7 10.7
vertex 1.9 -0.5 10.9
vertex 0.3 -0.6 10.4
endloop
endfacet
facet normal 0.1 -1 -0.3
outer loop
vertex 0.3 -0.6 10.4
vertex 1.9 -0.5 10.9
vertex 1.7 -0.6 11.3
endloop
endfacet
facet normal 0.1 -1 -0.3
outer loop
vertex 0.3 -0.6 10.4
vertex 1.7 -0.6 11.3
vertex 0.2 -0.7 10.7
endloop
endfacet
facet normal -0.1 1 0.3
outer loop
vertex 1.7 0.8 11.3
vertex 0.1 0.7 10.7
vertex 0 0.6 11.1
endloop
endfacet
facet normal -0.1 1 0.3
outer loop
vertex 1.7 0.8 11.3
vertex 0 0.6 11.1
vertex 1.5 0.7 11.6
endloop
endfacet
facet normal -0.9 0 -0.3
outer loop
vertex 0.1 0.7 10.7
vertex 0.3 -0.6 10.4
vertex 0.2 -0.7 10.7
endloop
endfacet
facet normal -0.9 0 -0.3
outer loop
vertex 0.1 0.7 10.7
vertex 0.2 -0.7 10.7
vertex 0 0.6 11.1
endloop
endfacet
facet normal 0.9 0 0.3
outer loop
vertex 1.9 -0.5 10.9
vertex 1.7 0.8 11.3
vertex 1.5 0.7 11.6
endloop
endfacet
facet normal 0.9 0 0.3
outer loop
vertex 1.9 -0.5 10.9
vertex 1.5 0.7 11.6
vertex 1.7 -0.6 11.3
endloop
endfacet
facet normal -0.3 -0.3 0.9
outer loop
vertex -0.1 -0.3 11.4
vertex 0.2 -0.3 11.5
vertex 0 0.5 11.8
endloop
endfacet
facet normal -0.3 -0.3 0.9
outer loop
vertex -0.1 -0.3 11.4
vertex 0 0.5 11.8
vertex -0.3 0.5 11.6
endloop
endfacet
facet normal 0.3 0.3 -0.9
outer loop
vertex 0 0.7 10.9
vertex 0.3 0.7 11
vertex 0.4 -0.1 10.8
endloop
endfacet
facet normal 0.3 0.3 -0.9
outer loop
vertex 0 0.7 10.9
vertex 0.4 -0.1 10.8
vertex 0.1 -0.1 10.7
endloop
endfacet
facet normal 0.1 -1 -0.3
outer loop
vertex 0.1 -0.1 10.7
vertex 0.4 -0.1 10.8
vertex 0.2 -0.3 11.5
endloop
endfacet
facet normal 0.1 -1 -0.3
outer loop
vertex 0.1 -0.1 10.7
vertex 0.2 -0.3 11.5
vertex -0.1 -0.3 11.4
endloop
endfacet
facet normal -0.1 1 0.3
outer loop
vertex 0.3 0.7 11
vertex 0 0.7 10.9
vertex -0.3 0.5 11.6
endloop
endfacet
facet normal -0.1 1 0.3
outer loop
vertex 0.3 0.7 11
vertex -0.3 0.5 11.6
vertex 0 0.5 11.8
endloop
endfacet
facet normal -0.9 0 -0.3
outer loop
vertex 0 0.7 10.9
vertex 0.1 -0.1 10.7
vertex -0.1 -0.3 11.4
endloop
endfacet
facet normal -0.9 0 -0.3
outer loop
vertex 0 0.7 10.9
vertex -0.1 -0.3 11.4
vertex -0.3 0.5 11.6
endloop
endfacet
facet normal 0.9 0 0.3
outer loop
vertex 0.4 -0.1 10.8
vertex 0.3 0.7 11
vertex 0 0.5 11.8
endloop
endfacet
facet normal 0.9 0 0.3
outer loop
vertex 0.4 -0.1 10.8
vertex 0 0.5 11.8
vertex 0.2 -0.3 11.5
endloop
endfacet
facet normal -0.3 -0.3 0.9
outer loop
vertex 1.2 -0.3 11.9
vertex 1.5 -0.3 12
vertex 1.4 0.5 12.2
endloop
endfacet
facet normal -0.3 -0.3 0.9
outer loop
vertex 1.2 -0.3 11.9
vertex 1.4 0.5 12.2
vertex 1.1 0.5 12.1
endloop
endfacet
facet normal 0.3 0.3 -0.9
outer loop
vertex 1.4 0.8 11.4
vertex 1.6 0.8 11.5
vertex 1.8 0 11.3
endloop
endfacet
facet normal 0.3 0.3 -0.9
outer loop
vertex 1.4 0.8 11.4
vertex 1.8 0 11.3
vertex 1.5 0 11.1
endloop
endfacet
facet normal 0.1 -1 -0.3
outer loop
vertex 1.5 0 11.1
vertex 1.8 0 11.3
vertex 1.5 -0.3 12
endloop
endfacet
facet normal 0.1 -1 -0.3
outer loop
vertex 1.5 0 11.1
vertex 1.5 -0.3 12
vertex 1.2 -0.3 11.9
endloop
endfacet
facet normal -0.1 1 0.3
outer loop
vertex 1.6 0.8 11.5
vertex 1.4 0.8 11.4
vertex 1.1 0.5 12.1
endloop
endfacet
facet normal -0.1 1 0.3
outer loop
vertex 1.6 0.8 11.5
vertex 1.1 0.5 12.1
vertex 1.4 0.5 12.2
endloop
endfacet
facet normal -0.9 0 -0.3
outer loop
vertex 1.4 0.8 11.4
vertex 1.5 0 11.1
vertex 1.2 -0.3 11.9
endloop
endfacet
facet normal -0.9 0 -0.3
outer loop
vertex 1.4 0.8 11.4
vertex 1.2 -0.3 11.9
vertex 1.1 0.5 12.1
endloop
endfacet
facet normal 0.9 0 0.3
outer loop
vertex 1.8 0 11.3
vertex 1.6 0.8 11.5
vertex 1.4 0.5 12.2
endloop
endfacet
facet normal 0.9 0 0.3
outer loop
vertex 1.8 0 11.3
vertex 1.4 0.5 12.2
vertex 1.5 -0.3 12
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.6 -0.2 12.6
vertex 1.1 -0.2 13.2
vertex 1.1 0.1 13.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.6 -0.2 12.6
vertex 1.1 0.1 13.2
vertex -0.6 0 12.6
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 0.3 11.8
vertex 1.4 0.4 12.4
vertex 1.4 0.1 12.3
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 0.3 11.8
vertex 1.4 0.1 12.3
vertex -0.3 0 11.7
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 0 11.7
vertex 1.4 0.1 12.3
vertex 1.1 -0.2 13.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 0 11.7
vertex 1.1 -0.2 13.2
vertex -0.6 -0.2 12.6
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.4 0.4 12.4
vertex -0.3 0.3 11.8
vertex -0.6 0 12.6
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.4 0.4 12.4
vertex -0.6 0 12.6
vertex 1.1 0.1 13.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 0.3 11.8
vertex -0.3 0 11.7
vertex -0.6 -0.2 12.6
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 0.3 11.8
vertex -0.6 -0.2 12.6
vertex -0.6 0 12.6
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.4 0.1 12.3
vertex 1.4 0.4 12.4
vertex 1.1 0.1 13.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.4 0.1 12.3
vertex 1.1 0.1 13.2
vertex 1.1 -0.2 13.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0 0 11.6
vertex 1.2 0.1 12.1
vertex 1.2 0.4 12.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0 0 11.6
vertex 1.2 0.4 12.2
vertex 0 0.3 11.7
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.2 0.6 11
vertex 1.5 0.6 11.4
vertex 1.5 0.3 11.3
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.2 0.6 11
vertex 1.5 0.3 11.3
vertex 0.3 0.3 10.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.3 0.3 10.9
vertex 1.5 0.3 11.3
vertex 1.2 0.1 12.1
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.3 0.3 10.9
vertex 1.2 0.1 12.1
vertex 0 0 11.6
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.5 0.6 11.4
vertex 0.2 0.6 11
vertex 0 0.3 11.7
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.5 0.6 11.4
vertex 0 0.3 11.7
vertex 1.2 0.4 12.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.2 0.6 11
vertex 0.3 0.3 10.9
vertex 0 0 11.6
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.2 0.6 11
vertex 0 0 11.6
vertex 0 0.3 11.7
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.5 0.3 11.3
vertex 1.5 0.6 11.4
vertex 1.2 0.4 12.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.5 0.3 11.3
vertex 1.2 0.4 12.2
vertex 1.2 0.1 12.1
endloop
endfacet
facet normal -0.3 -0.3 0.9
outer loop
vertex -0.2 -0.4 12.2
vertex 0 -0.4 12.3
vertex 0 -0.2 12.4
endloop
endfacet
facet normal -0.3 -0.3 0.9
outer loop
vertex -0.2 -0.4 12.2
vertex 0 -0.2 12.4
vertex -0.2 -0.2 12.3
endloop
endfacet
facet normal 0.3 0.3 -0.9
outer loop
vertex -0.1 -0.1 12.1
vertex 0.1 -0.1 12.2
vertex 0.1 -0.3 12.1
endloop
endfacet
facet normal 0.3 0.3 -0.9
outer loop
vertex -0.1 -0.1 12.1
vertex 0.1 -0.3 12.1
vertex -0.1 -0.3 12
endloop
endfacet
facet normal 0.1 -1 -0.3
outer loop
vertex -0.1 -0.3 12
vertex 0.1 -0.3 12.1
vertex 0 -0.4 12.3
endloop
endfacet
facet normal 0.1 -1 -0.3
outer loop
vertex -0.1 -0.3 12
vertex 0 -0.4 12.3
vertex -0.2 -0.4 12.2
endloop
endfacet
facet normal -0.1 1 0.3
outer loop
vertex 0.1 -0.1 12.2
vertex -0.1 -0.1 12.1
vertex -0.2 -0.2 12.3
endloop
endfacet
facet normal -0.1 1 0.3
outer loop
vertex 0.1 -0.1 12.2
vertex -0.2 -0.2 12.3
vertex 0 -0.2 12.4
endloop
endfacet
facet normal -0.9 0 -0.3
outer loop
vertex -0.1 -0.1 12.1
vertex -0.1 -0.3 12
vertex -0.2 -0.4 12.2
endloop
endfacet
facet normal -0.9 0 -0.3
outer loop
vertex -0.1 -0.1 12.1
vertex -0.2 -0.4 12.2
vertex -0.2 -0.2 12.3
endloop
endfacet
facet normal 0.9 0 0.3
outer loop
vertex 0.1 -0.3 12.1
vertex 0.1 -0.1 12.2
vertex 0 -0.2 12.4
endloop
endfacet
facet normal 0.9 0 0.3
outer loop
vertex 0.1 -0.3 12.1
vertex 0 -0.2 12.4
vertex 0 -0.4 12.3
endloop
endfacet
facet normal -0.3 -0.3 0.9
outer loop
vertex 0.8 -0.3 12.6
vertex 1 -0.3 12.7
vertex 1 -0.1 12.7
endloop
endfacet
facet normal -0.3 -0.3 0.9
outer loop
vertex 0.8 -0.3 12.6
vertex 1 -0.1 12.7
vertex 0.8 -0.1 12.6
endloop
endfacet
facet normal 0.3 0.3 -0.9
outer loop
vertex 0.9 -0.1 12.5
vertex 1.1 -0.1 12.5
vertex 1.1 -0.3 12.5
endloop
endfacet
facet normal 0.3 0.3 -0.9
outer loop
vertex 0.9 -0.1 12.5
vertex 1.1 -0.3 12.5
vertex 0.9 -0.3 12.4
endloop
endfacet
facet normal 0.1 -1 -0.3
outer loop
vertex 0.9 -0.3 12.4
vertex 1.1 -0.3 12.5
vertex 1 -0.3 12.7
endloop
endfacet
facet normal 0.1 -1 -0.3
outer loop
vertex 0.9 -0.3 12.4
vertex 1 -0.3 12.7
vertex 0.8 -0.3 12.6
endloop
endfacet
facet normal -0.1 1 0.3
outer loop
vertex 1.1 -0.1 12.5
vertex 0.9 -0.1 12.5
vertex 0.8 -0.1 12.6
endloop
endfacet
facet normal -0.1 1 0.3
outer loop
vertex 1.1 -0.1 12.5
vertex 0.8 -0.1 12.6
vertex 1 -0.1 12.7
endloop
endfacet
facet normal -0.9 0 -0.3
outer loop
vertex 0.9 -0.1 12.5
vertex 0.9 -0.3 12.4
vertex 0.8 -0.3 12.6
endloop
endfacet
facet normal -0.9 0 -0.3
outer loop
vertex 0.9 -0.1 12.5
vertex 0.8 -0.3 12.6
vertex 0.8 -0.1 12.6
endloop
endfacet
facet normal 0.9 0 0.3
outer loop
vertex 1.1 -0.3 12.5
vertex 1.1 -0.1 12.5
vertex 1 -0.1 12.7
endloop
endfacet
facet normal 0.9 0 0.3
outer loop
vertex 1.1 -0.3 12.5
vertex 1 -0.1 12.7
vertex 1 -0.3 12.7
endloop
endfacet
facet normal -0.3 -0.3 0.9
outer loop
vertex 0.1 -0.6 11.5
vertex 0.3 -0.6 11.5
vertex 0.3 -0.4 11.6
endloop
endfacet
facet normal -0.3 -0.3 0.9
outer loop
vertex 0.1 -0.6 11.5
vertex 0.3 -0.4 11.6
vertex 0.1 -0.4 11.5
endloop
endfacet
facet normal 0.3 0.3 -0.9
outer loop
vertex 0.2 -0.3 11.2
vertex 0.4 -0.3 11.3
vertex 0.4 -0.5 11.2
endloop
endfacet
facet normal 0.3 0.3 -0.9
outer loop
vertex 0.2 -0.3 11.2
vertex 0.4 -0.5 11.2
vertex 0.2 -0.5 11.2
endloop
endfacet
facet normal 0.1 -1 -0.3
outer loop
vertex 0.2 -0.5 11.2
vertex 0.4 -0.5 11.2
vertex 0.3 -0.6 11.5
endloop
endfacet
facet normal 0.1 -1 -0.3
outer loop
vertex 0.2 -0.5 11.2
vertex 0.3 -0.6 11.5
vertex 0.1 -0.6 11.5
endloop
endfacet
facet normal -0.1 1 0.3
outer loop
vertex 0.4 -0.3 11.3
vertex 0.2 -0.3 11.2
vertex 0.1 -0.4 11.5
endloop
endfacet
facet normal -0.1 1 0.3
outer loop
vertex 0.4 -0.3 11.3
vertex 0.1 -0.4 11.5
vertex 0.3 -0.4 11.6
endloop
endfacet
facet normal -0.9 0 -0.3
outer loop
vertex 0.2 -0.3 11.2
vertex 0.2 -0.5 11.2
vertex 0.1 -0.6 11.5
endloop
endfacet
facet normal -0.9 0 -0.3
outer loop
vertex 0.2 -0.3 11.2
vertex 0.1 -0.6 11.5
vertex 0.1 -0.4 11.5
endloop
endfacet
facet normal 0.9 0 0.3
outer loop
vertex 0.4 -0.5 11.2
vertex 0.4 -0.3 11.3
vertex 0.3 -0.4 11.6
endloop
endfacet
facet normal 0.9 0 0.3
outer loop
vertex 0.4 -0.5 11.2
vertex 0.3 -0.4 11.6
vertex 0.3 -0.6 11.5
endloop
endfacet
facet normal -0.3 -0.3 0.9
outer loop
vertex 0.4 -0.4 11.1
vertex 0.5 -0.4 11.1
vertex 0.5 -0.2 11.2
endloop
endfacet
facet normal -0.3 -0.3 0.9
outer loop
vertex 0.4 -0.4 11.1
vertex 0.5 -0.2 11.2
vertex 0.4 -0.3 11.1
endloop
endfacet
facet normal 0.3 0.3 -0.9
outer loop
vertex 0.4 -0.2 10.9
vertex 0.6 -0.2 10.9
vertex 0.6 -0.3 10.9
endloop
endfacet
facet normal 0.3 0.3 -0.9
outer loop
vertex 0.4 -0.2 10.9
vertex 0.6 -0.3 10.9
vertex 0.5 -0.3 10.8
endloop
endfacet
facet normal 0.1 -1 -0.3
outer loop
vertex 0.5 -0.3 10.8
vertex 0.6 -0.3 10.9
vertex 0.5 -0.4 11.1
endloop
endfacet
facet normal 0.1 -1 -0.3
outer loop
vertex 0.5 -0.3 10.8
vertex 0.5 -0.4 11.1
vertex 0.4 -0.4 11.1
endloop
endfacet
facet normal -0.1 1 0.3
outer loop
vertex 0.6 -0.2 10.9
vertex 0.4 -0.2 10.9
vertex 0.4 -0.3 11.1
endloop
endfacet
facet normal -0.1 1 0.3
outer loop
vertex 0.6 -0.2 10.9
vertex 0.4 -0.3 11.1
vertex 0.5 -0.2 11.2
endloop
endfacet
facet normal -0.9 0 -0.3
outer loop
vertex 0.4 -0.2 10.9
vertex 0.5 -0.3 10.8
vertex 0.4 -0.4 11.1
endloop
endfacet
facet normal -0.9 0 -0.3
outer loop
vertex 0.4 -0.2 10.9
vertex 0.4 -0.4 11.1
vertex 0.4 -0.3 11.1
endloop
endfacet
facet normal 0.9 0 0.3
outer loop
vertex 0.6 -0.3 10.9
vertex 0.6 -0.2 10.9
vertex 0.5 -0.2 11.2
endloop
endfacet
facet normal 0.9 0 0.3
outer loop
vertex 0.6 -0.3 10.9
vertex 0.5 -0.2 11.2
vertex 0.5 -0.4 11.1
endloop
endfacet
facet normal -0.3 -0.3 0.9
outer loop
vertex 0.6 -0.6 11.6
vertex 0.8 -0.6 11.7
vertex 0.8 -0.4 11.8
endloop
endfacet
facet normal -0.3 -0.3 0.9
outer loop
vertex 0.6 -0.6 11.6
vertex 0.8 -0.4 11.8
vertex 0.6 -0.4 11.7
endloop
endfacet
facet normal 0.3 0.3 -0.9
outer loop
vertex 0.7 -0.3 11.4
vertex 0.9 -0.3 11.5
vertex 0.9 -0.5 11.4
endloop
endfacet
facet normal 0.3 0.3 -0.9
outer loop
vertex 0.7 -0.3 11.4
vertex 0.9 -0.5 11.4
vertex 0.7 -0.5 11.4
endloop
endfacet
facet normal 0.1 -1 -0.3
outer loop
vertex 0.7 -0.5 11.4
vertex 0.9 -0.5 11.4
vertex 0.8 -0.6 11.7
endloop
endfacet
facet normal 0.1 -1 -0.3
outer loop
vertex 0.7 -0.5 11.4
vertex 0.8 -0.6 11.7
vertex 0.6 -0.6 11.6
endloop
endfacet
facet normal -0.1 1 0.3
outer loop
vertex 0.9 -0.3 11.5
vertex 0.7 -0.3 11.4
vertex 0.6 -0.4 11.7
endloop
endfacet
facet normal -0.1 1 0.3
outer loop
vertex 0.9 -0.3 11.5
vertex 0.6 -0.4 11.7
vertex 0.8 -0.4 11.8
endloop
endfacet
facet normal -0.9 0 -0.3
outer loop
vertex 0.7 -0.3 11.4
vertex 0.7 -0.5 11.4
vertex 0.6 -0.6 11.6
endloop
endfacet
facet normal -0.9 0 -0.3
outer loop
vertex 0.7 -0.3 11.4
vertex 0.6 -0.6 11.6
vertex 0.6 -0.4 11.7
endloop
endfacet
facet normal 0.9 0 0.3
outer loop
vertex 0.9 -0.5 11.4
vertex 0.9 -0.3 11.5
vertex 0.8 -0.4 11.8
endloop
endfacet
facet normal 0.9 0 0.3
outer loop
vertex 0.9 -0.5 11.4
vertex 0.8 -0.4 11.8
vertex 0.8 -0.6 11.7
endloop
endfacet
facet normal -0.3 -0.3 0.9
outer loop
vertex 0.9 -0.4 11.3
vertex 1 -0.4 11.3
vertex 1 -0.2 11.4
endloop
endfacet
facet normal -0.3 -0.3 0.9
outer loop
vertex 0.9 -0.4 11.3
vertex 1 -0.2 11.4
vertex 0.9 -0.2 11.3
endloop
endfacet
facet normal 0.3 0.3 -0.9
outer loop
vertex 0.9 -0.1 11.1
vertex 1.1 -0.1 11.1
vertex 1.1 -0.3 11.1
endloop
endfacet
facet normal 0.3 0.3 -0.9
outer loop
vertex 0.9 -0.1 11.1
vertex 1.1 -0.3 11.1
vertex 1 -0.3 11
endloop
endfacet
facet normal 0.1 -1 -0.3
outer loop
vertex 1 -0.3 11
vertex 1.1 -0.3 11.1
vertex 1 -0.4 11.3
endloop
endfacet
facet normal 0.1 -1 -0.3
outer loop
vertex 1 -0.3 11
vertex 1 -0.4 11.3
vertex 0.9 -0.4 11.3
endloop
endfacet
facet normal -0.1 1 0.3
outer loop
vertex 1.1 -0.1 11.1
vertex 0.9 -0.1 11.1
vertex 0.9 -0.2 11.3
endloop
endfacet
facet normal -0.1 1 0.3
outer loop
vertex 1.1 -0.1 11.1
vertex 0.9 -0.2 11.3
vertex 1 -0.2 11.4
endloop
endfacet
facet normal -0.9 0 -0.3
outer loop
vertex 0.9 -0.1 11.1
vertex 1 -0.3 11
vertex 0.9 -0.4 11.3
endloop
endfacet
facet normal -0.9 0 -0.3
outer loop
vertex 0.9 -0.1 11.1
vertex 0.9 -0.4 11.3
vertex 0.9 -0.2 11.3
endloop
endfacet
facet normal 0.9 0 0.3
outer loop
vertex 1.1 -0.3 11.1
vertex 1.1 -0.1 11.1
vertex 1 -0.2 11.4
endloop
endfacet
facet normal 0.9 0 0.3
outer loop
vertex 1.1 -0.3 11.1
vertex 1 -0.2 11.4
vertex 1 -0.4 11.3
endloop
endfacet
facet normal -0.3 -0.3 0.9
outer loop
vertex 1.1 -0.6 11.8
vertex 1.3 -0.5 11.9
vertex 1.3 -0.4 11.9
endloop
endfacet
facet normal -0.3 -0.3 0.9
outer loop
vertex 1.1 -0.6 11.8
vertex 1.3 -0.4 11.9
vertex 1.1 -0.4 11.9
endloop
endfacet
facet normal 0.3 0.3 -0.9
outer loop
vertex 1.2 -0.3 11.6
vertex 1.4 -0.3 11.7
vertex 1.4 -0.5 11.6
endloop
endfacet
facet normal 0.3 0.3 -0.9
outer loop
vertex 1.2 -0.3 11.6
vertex 1.4 -0.5 11.6
vertex 1.2 -0.5 11.5
endloop
endfacet
facet normal 0.1 -1 -0.3
outer loop
vertex 1.2 -0.5 11.5
vertex 1.4 -0.5 11.6
vertex 1.3 -0.5 11.9
endloop
endfacet
facet normal 0.1 -1 -0.3
outer loop
vertex 1.2 -0.5 11.5
vertex 1.3 -0.5 11.9
vertex 1.1 -0.6 11.8
endloop
endfacet
facet normal -0.1 1 0.3
outer loop
vertex 1.4 -0.3 11.7
vertex 1.2 -0.3 11.6
vertex 1.1 -0.4 11.9
endloop
endfacet
facet normal -0.1 1 0.3
outer loop
vertex 1.4 -0.3 11.7
vertex 1.1 -0.4 11.9
vertex 1.3 -0.4 11.9
endloop
endfacet
facet normal -0.9 0 -0.3
outer loop
vertex 1.2 -0.3 11.6
vertex 1.2 -0.5 11.5
vertex 1.1 -0.6 11.8
endloop
endfacet
facet normal -0.9 0 -0.3
outer loop
vertex 1.2 -0.3 11.6
vertex 1.1 -0.6 11.8
vertex 1.1 -0.4 11.9
endloop
endfacet
facet normal 0.9 0 0.3
outer loop
vertex 1.4 -0.5 11.6
vertex 1.4 -0.3 11.7
vertex 1.3 -0.4 11.9
endloop
endfacet
facet normal 0.9 0 0.3
outer loop
vertex 1.4 -0.5 11.6
vertex 1.3 -0.4 11.9
vertex 1.3 -0.5 11.9
endloop
endfacet
facet normal -0.3 -0.3 0.9
outer loop
vertex 1.4 -0.4 11.4
vertex 1.5 -0.4 11.5
vertex 1.5 -0.2 11.5
endloop
endfacet
facet normal -0.3 -0.3 0.9
outer loop
vertex 1.4 -0.4 11.4
vertex 1.5 -0.2 11.5
vertex 1.3 -0.2 11.5
endloop
endfacet
facet normal 0.3 0.3 -0.9
outer loop
vertex 1.4 -0.1 11.2
vertex 1.6 -0.1 11.3
vertex 1.6 -0.3 11.2
endloop
endfacet
facet normal 0.3 0.3 -0.9
outer loop
vertex 1.4 -0.1 11.2
vertex 1.6 -0.3 11.2
vertex 1.5 -0.3 11.2
endloop
endfacet
facet normal 0.1 -1 -0.3
outer loop
vertex 1.5 -0.3 11.2
vertex 1.6 -0.3 11.2
vertex 1.5 -0.4 11.5
endloop
endfacet
facet normal 0.1 -1 -0.3
outer loop
vertex 1.5 -0.3 11.2
vertex 1.5 -0.4 11.5
vertex 1.4 -0.4 11.4
endloop
endfacet
facet normal -0.1 1 0.3
outer loop
vertex 1.6 -0.1 11.3
vertex 1.4 -0.1 11.2
vertex 1.3 -0.2 11.5
endloop
endfacet
facet normal -0.1 1 0.3
outer loop
vertex 1.6 -0.1 11.3
vertex 1.3 -0.2 11.5
vertex 1.5 -0.2 11.5
endloop
endfacet
facet normal -0.9 0 -0.3
outer loop
vertex 1.4 -0.1 11.2
vertex 1.5 -0.3 11.2
vertex 1.4 -0.4 11.4
endloop
endfacet
facet normal -0.9 0 -0.3
outer loop
vertex 1.4 -0.1 11.2
vertex 1.4 -0.4 11.4
vertex 1.3 -0.2 11.5
endloop
endfacet
facet normal 0.9 0 0.3
outer loop
vertex 1.6 -0.3 11.2
vertex 1.6 -0.1 11.3
vertex 1.5 -0.2 11.5
endloop
endfacet
facet normal 0.9 0 0.3
outer loop
vertex 1.6 -0.3 11.2
vertex 1.5 -0.2 11.5
vertex 1.5 -0.4 11.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6 0.3 -0.2
vertex -5.7 0.3 -0.4
vertex -5.7 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6 0.3 -0.2
vertex -5.7 -0.8 -0.4
vertex -6 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5.7 0.3 -0.4
vertex -5.7 0.3 0
vertex -5.7 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5.7 0.3 -0.4
vertex -5.7 -0.8 0
vertex -5.7 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5.7 0.3 0
vertex -6 0.3 -0.2
vertex -6 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5.7 0.3 0
vertex -6 -0.8 -0.2
vertex -5.7 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6 0.3 -0.2
vertex -5.7 0.3 0
vertex -5.7 0.3 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6 -0.8 -0.2
vertex -5.7 -0.8 -0.4
vertex -5.7 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6.2 -1 -0.2
vertex -6.2 -0.7 -0.4
vertex -5.4 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6.2 -1 -0.2
vertex -5.4 -0.7 -0.4
vertex -5.4 -1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6.2 -0.7 -0.4
vertex -6.2 -0.7 0
vertex -5.4 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6.2 -0.7 -0.4
vertex -5.4 -0.7 0
vertex -5.4 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6.2 -0.7 0
vertex -6.2 -1 -0.2
vertex -5.4 -1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6.2 -0.7 0
vertex -5.4 -1 -0.2
vertex -5.4 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6.2 -1 -0.2
vertex -6.2 -0.7 0
vertex -6.2 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5.4 -1 -0.2
vertex -5.4 -0.7 -0.4
vertex -5.4 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5.3 0.3 -0.2
vertex -4.9 0.3 -0.4
vertex -4.9 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5.3 0.3 -0.2
vertex -4.9 -0.8 -0.4
vertex -5.3 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.9 0.3 -0.4
vertex -4.9 0.3 0
vertex -4.9 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.9 0.3 -0.4
vertex -4.9 -0.8 0
vertex -4.9 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.9 0.3 0
vertex -5.3 0.3 -0.2
vertex -5.3 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.9 0.3 0
vertex -5.3 -0.8 -0.2
vertex -4.9 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5.3 0.3 -0.2
vertex -4.9 0.3 0
vertex -4.9 0.3 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5.3 -0.8 -0.2
vertex -4.9 -0.8 -0.4
vertex -4.9 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.5 0.3 -0.2
vertex -4.1 0.3 -0.4
vertex -4.1 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.5 0.3 -0.2
vertex -4.1 -0.8 -0.4
vertex -4.5 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.1 0.3 -0.4
vertex -4.1 0.3 0
vertex -4.1 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.1 0.3 -0.4
vertex -4.1 -0.8 0
vertex -4.1 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.1 0.3 0
vertex -4.5 0.3 -0.2
vertex -4.5 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.1 0.3 0
vertex -4.5 -0.8 -0.2
vertex -4.1 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.5 0.3 -0.2
vertex -4.1 0.3 0
vertex -4.1 0.3 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.5 -0.8 -0.2
vertex -4.1 -0.8 -0.4
vertex -4.1 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5 0.1 -0.2
vertex -5 0.4 -0.4
vertex -4.3 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5 0.1 -0.2
vertex -4.3 0.4 -0.4
vertex -4.3 0.1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5 0.4 -0.4
vertex -5 0.4 0
vertex -4.3 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5 0.4 -0.4
vertex -4.3 0.4 0
vertex -4.3 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5 0.4 0
vertex -5 0.1 -0.2
vertex -4.3 0.1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5 0.4 0
vertex -4.3 0.1 -0.2
vertex -4.3 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5 0.1 -0.2
vertex -5 0.4 0
vertex -5 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.3 0.1 -0.2
vertex -4.3 0.4 -0.4
vertex -4.3 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.1 0.3 -0.2
vertex -3.8 0.3 -0.4
vertex -3.8 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.1 0.3 -0.2
vertex -3.8 -0.8 -0.4
vertex -4.1 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.8 0.3 -0.4
vertex -3.8 0.3 0
vertex -3.8 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.8 0.3 -0.4
vertex -3.8 -0.8 0
vertex -3.8 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.8 0.3 0
vertex -4.1 0.3 -0.2
vertex -4.1 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.8 0.3 0
vertex -4.1 -0.8 -0.2
vertex -3.8 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.1 0.3 -0.2
vertex -3.8 0.3 0
vertex -3.8 0.3 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.1 -0.8 -0.2
vertex -3.8 -0.8 -0.4
vertex -3.8 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.9 -1 -0.2
vertex -3.9 -0.7 -0.4
vertex -3.1 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.9 -1 -0.2
vertex -3.1 -0.7 -0.4
vertex -3.1 -1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.9 -0.7 -0.4
vertex -3.9 -0.7 0
vertex -3.1 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.9 -0.7 -0.4
vertex -3.1 -0.7 0
vertex -3.1 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.9 -0.7 0
vertex -3.9 -1 -0.2
vertex -3.1 -1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.9 -0.7 0
vertex -3.1 -1 -0.2
vertex -3.1 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.9 -1 -0.2
vertex -3.9 -0.7 0
vertex -3.9 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.1 -1 -0.2
vertex -3.1 -0.7 -0.4
vertex -3.1 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.9 -0.8 -0.2
vertex -3.2 -0.8 -0.4
vertex -3.2 -0.2 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.9 -0.8 -0.2
vertex -3.2 -0.2 -0.4
vertex -2.9 -0.2 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.2 -0.8 -0.4
vertex -3.2 -0.8 0
vertex -3.2 -0.2 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.2 -0.8 -0.4
vertex -3.2 -0.2 0
vertex -3.2 -0.2 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.2 -0.8 0
vertex -2.9 -0.8 -0.2
vertex -2.9 -0.2 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.2 -0.8 0
vertex -2.9 -0.2 -0.2
vertex -3.2 -0.2 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.9 -0.8 -0.2
vertex -3.2 -0.8 0
vertex -3.2 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.9 -0.2 -0.2
vertex -3.2 -0.2 -0.4
vertex -3.2 -0.2 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.9 -0.5 -0.2
vertex -3.9 -0.1 -0.4
vertex -3.1 -0.1 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.9 -0.5 -0.2
vertex -3.1 -0.1 -0.4
vertex -3.1 -0.5 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.9 -0.1 -0.4
vertex -3.9 -0.1 0
vertex -3.1 -0.1 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.9 -0.1 -0.4
vertex -3.1 -0.1 0
vertex -3.1 -0.1 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.9 -0.1 0
vertex -3.9 -0.5 -0.2
vertex -3.1 -0.5 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.9 -0.1 0
vertex -3.1 -0.5 -0.2
vertex -3.1 -0.1 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.9 -0.5 -0.2
vertex -3.9 -0.1 0
vertex -3.9 -0.1 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.1 -0.5 -0.2
vertex -3.1 -0.1 -0.4
vertex -3.1 -0.1 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.5 -0.4 -0.2
vertex -3.7 -0.2 -0.4
vertex -3.2 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.5 -0.4 -0.2
vertex -3.2 0.4 -0.4
vertex -2.9 0.1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.7 -0.2 -0.4
vertex -3.7 -0.2 0
vertex -3.2 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.7 -0.2 -0.4
vertex -3.2 0.4 0
vertex -3.2 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.7 -0.2 0
vertex -3.5 -0.4 -0.2
vertex -2.9 0.1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.7 -0.2 0
vertex -2.9 0.1 -0.2
vertex -3.2 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.5 -0.4 -0.2
vertex -3.7 -0.2 0
vertex -3.7 -0.2 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.9 0.1 -0.2
vertex -3.2 0.4 -0.4
vertex -3.2 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3 0.3 -0.2
vertex -2.6 0.3 -0.4
vertex -2.6 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3 0.3 -0.2
vertex -2.6 -0.8 -0.4
vertex -3 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.6 0.3 -0.4
vertex -2.6 0.3 0
vertex -2.6 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.6 0.3 -0.4
vertex -2.6 -0.8 0
vertex -2.6 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.6 0.3 0
vertex -3 0.3 -0.2
vertex -3 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.6 0.3 0
vertex -3 -0.8 -0.2
vertex -2.6 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3 0.3 -0.2
vertex -2.6 0.3 0
vertex -2.6 0.3 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3 -0.8 -0.2
vertex -2.6 -0.8 -0.4
vertex -2.6 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.6 -0.9 -0.2
vertex -2.8 -0.7 -0.4
vertex -2 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.6 -0.9 -0.2
vertex -2 0.4 -0.4
vertex -1.8 0.2 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.8 -0.7 -0.4
vertex -2.8 -0.7 0
vertex -2 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.8 -0.7 -0.4
vertex -2 0.4 0
vertex -2 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.8 -0.7 0
vertex -2.6 -0.9 -0.2
vertex -1.8 0.2 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.8 -0.7 0
vertex -1.8 0.2 -0.2
vertex -2 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.6 -0.9 -0.2
vertex -2.8 -0.7 0
vertex -2.8 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.8 0.2 -0.2
vertex -2 0.4 -0.4
vertex -2 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.2 0.3 -0.2
vertex -1.8 0.3 -0.4
vertex -1.8 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.2 0.3 -0.2
vertex -1.8 -0.8 -0.4
vertex -2.2 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.8 0.3 -0.4
vertex -1.8 0.3 0
vertex -1.8 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.8 0.3 -0.4
vertex -1.8 -0.8 0
vertex -1.8 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.8 0.3 0
vertex -2.2 0.3 -0.2
vertex -2.2 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.8 0.3 0
vertex -2.2 -0.8 -0.2
vertex -1.8 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.2 0.3 -0.2
vertex -1.8 0.3 0
vertex -1.8 0.3 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.2 -0.8 -0.2
vertex -1.8 -0.8 -0.4
vertex -1.8 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.6 0.3 -0.2
vertex -0.3 0.3 -0.4
vertex -0.3 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.6 0.3 -0.2
vertex -0.3 -0.8 -0.4
vertex -0.6 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 0.3 -0.4
vertex -0.3 0.3 0
vertex -0.3 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 0.3 -0.4
vertex -0.3 -0.8 0
vertex -0.3 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 0.3 0
vertex -0.6 0.3 -0.2
vertex -0.6 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 0.3 0
vertex -0.6 -0.8 -0.2
vertex -0.3 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.6 0.3 -0.2
vertex -0.3 0.3 0
vertex -0.3 0.3 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.6 -0.8 -0.2
vertex -0.3 -0.8 -0.4
vertex -0.3 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.1 0.3 -0.2
vertex 0.5 0.3 -0.4
vertex 0.5 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.1 0.3 -0.2
vertex 0.5 -0.8 -0.4
vertex 0.1 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.5 0.3 -0.4
vertex 0.5 0.3 0
vertex 0.5 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.5 0.3 -0.4
vertex 0.5 -0.8 0
vertex 0.5 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.5 0.3 0
vertex 0.1 0.3 -0.2
vertex 0.1 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.5 0.3 0
vertex 0.1 -0.8 -0.2
vertex 0.5 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.1 0.3 -0.2
vertex 0.5 0.3 0
vertex 0.5 0.3 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.1 -0.8 -0.2
vertex 0.5 -0.8 -0.4
vertex 0.5 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.4 -1 -0.2
vertex -0.4 -0.7 -0.4
vertex 0.4 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.4 -1 -0.2
vertex 0.4 -0.7 -0.4
vertex 0.4 -1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.4 -0.7 -0.4
vertex -0.4 -0.7 0
vertex 0.4 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.4 -0.7 -0.4
vertex 0.4 -0.7 0
vertex 0.4 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.4 -0.7 0
vertex -0.4 -1 -0.2
vertex 0.4 -1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.4 -0.7 0
vertex 0.4 -1 -0.2
vertex 0.4 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.4 -1 -0.2
vertex -0.4 -0.7 0
vertex -0.4 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.4 -1 -0.2
vertex 0.4 -0.7 -0.4
vertex 0.4 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.4 -0.5 -0.2
vertex -0.4 -0.1 -0.4
vertex 0.4 -0.1 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.4 -0.5 -0.2
vertex 0.4 -0.1 -0.4
vertex 0.4 -0.5 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.4 -0.1 -0.4
vertex -0.4 -0.1 0
vertex 0.4 -0.1 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.4 -0.1 -0.4
vertex 0.4 -0.1 0
vertex 0.4 -0.1 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.4 -0.1 0
vertex -0.4 -0.5 -0.2
vertex 0.4 -0.5 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.4 -0.1 0
vertex 0.4 -0.5 -0.2
vertex 0.4 -0.1 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.4 -0.5 -0.2
vertex -0.4 -0.1 0
vertex -0.4 -0.1 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.4 -0.5 -0.2
vertex 0.4 -0.1 -0.4
vertex 0.4 -0.1 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.5 0.3 -0.2
vertex 0.8 0.3 -0.4
vertex 0.8 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.5 0.3 -0.2
vertex 0.8 -0.8 -0.4
vertex 0.5 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.8 0.3 -0.4
vertex 0.8 0.3 0
vertex 0.8 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.8 0.3 -0.4
vertex 0.8 -0.8 0
vertex 0.8 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.8 0.3 0
vertex 0.5 0.3 -0.2
vertex 0.5 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.8 0.3 0
vertex 0.5 -0.8 -0.2
vertex 0.8 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.5 0.3 -0.2
vertex 0.8 0.3 0
vertex 0.8 0.3 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.5 -0.8 -0.2
vertex 0.8 -0.8 -0.4
vertex 0.8 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.7 -1 -0.2
vertex 0.7 -0.7 -0.4
vertex 1.5 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.7 -1 -0.2
vertex 1.5 -0.7 -0.4
vertex 1.5 -1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.7 -0.7 -0.4
vertex 0.7 -0.7 0
vertex 1.5 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.7 -0.7 -0.4
vertex 1.5 -0.7 0
vertex 1.5 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.7 -0.7 0
vertex 0.7 -1 -0.2
vertex 1.5 -1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.7 -0.7 0
vertex 1.5 -1 -0.2
vertex 1.5 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.7 -1 -0.2
vertex 0.7 -0.7 0
vertex 0.7 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.5 -1 -0.2
vertex 1.5 -0.7 -0.4
vertex 1.5 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.7 -0.8 -0.2
vertex 1.4 -0.8 -0.4
vertex 1.4 -0.2 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.7 -0.8 -0.2
vertex 1.4 -0.2 -0.4
vertex 1.7 -0.2 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.4 -0.8 -0.4
vertex 1.4 -0.8 0
vertex 1.4 -0.2 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.4 -0.8 -0.4
vertex 1.4 -0.2 0
vertex 1.4 -0.2 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.4 -0.8 0
vertex 1.7 -0.8 -0.2
vertex 1.7 -0.2 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.4 -0.8 0
vertex 1.7 -0.2 -0.2
vertex 1.4 -0.2 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.7 -0.8 -0.2
vertex 1.4 -0.8 0
vertex 1.4 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.7 -0.2 -0.2
vertex 1.4 -0.2 -0.4
vertex 1.4 -0.2 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.7 -0.5 -0.2
vertex 0.7 -0.1 -0.4
vertex 1.5 -0.1 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.7 -0.5 -0.2
vertex 1.5 -0.1 -0.4
vertex 1.5 -0.5 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.7 -0.1 -0.4
vertex 0.7 -0.1 0
vertex 1.5 -0.1 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.7 -0.1 -0.4
vertex 1.5 -0.1 0
vertex 1.5 -0.1 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.7 -0.1 0
vertex 0.7 -0.5 -0.2
vertex 1.5 -0.5 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.7 -0.1 0
vertex 1.5 -0.5 -0.2
vertex 1.5 -0.1 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.7 -0.5 -0.2
vertex 0.7 -0.1 0
vertex 0.7 -0.1 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.5 -0.5 -0.2
vertex 1.5 -0.1 -0.4
vertex 1.5 -0.1 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.1 -0.4 -0.2
vertex 0.9 -0.2 -0.4
vertex 1.4 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.1 -0.4 -0.2
vertex 1.4 0.4 -0.4
vertex 1.7 0.1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.9 -0.2 -0.4
vertex 0.9 -0.2 0
vertex 1.4 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.9 -0.2 -0.4
vertex 1.4 0.4 0
vertex 1.4 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.9 -0.2 0
vertex 1.1 -0.4 -0.2
vertex 1.7 0.1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.9 -0.2 0
vertex 1.7 0.1 -0.2
vertex 1.4 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.1 -0.4 -0.2
vertex 0.9 -0.2 0
vertex 0.9 -0.2 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.7 0.1 -0.2
vertex 1.4 0.4 -0.4
vertex 1.4 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.7 0.3 -0.2
vertex 2 0.3 -0.4
vertex 2 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.7 0.3 -0.2
vertex 2 -0.8 -0.4
vertex 1.7 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2 0.3 -0.4
vertex 2 0.3 0
vertex 2 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2 0.3 -0.4
vertex 2 -0.8 0
vertex 2 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2 0.3 0
vertex 1.7 0.3 -0.2
vertex 1.7 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2 0.3 0
vertex 1.7 -0.8 -0.2
vertex 2 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.7 0.3 -0.2
vertex 2 0.3 0
vertex 2 0.3 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.7 -0.8 -0.2
vertex 2 -0.8 -0.4
vertex 2 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.5 0.3 -0.2
vertex 2.8 0.3 -0.4
vertex 2.8 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.5 0.3 -0.2
vertex 2.8 -0.8 -0.4
vertex 2.5 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.8 0.3 -0.4
vertex 2.8 0.3 0
vertex 2.8 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.8 0.3 -0.4
vertex 2.8 -0.8 0
vertex 2.8 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.8 0.3 0
vertex 2.5 0.3 -0.2
vertex 2.5 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.8 0.3 0
vertex 2.5 -0.8 -0.2
vertex 2.8 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.5 0.3 -0.2
vertex 2.8 0.3 0
vertex 2.8 0.3 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.5 -0.8 -0.2
vertex 2.8 -0.8 -0.4
vertex 2.8 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 -1 -0.2
vertex 1.9 -0.7 -0.4
vertex 2.7 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 -1 -0.2
vertex 2.7 -0.7 -0.4
vertex 2.7 -1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 -0.7 -0.4
vertex 1.9 -0.7 0
vertex 2.7 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 -0.7 -0.4
vertex 2.7 -0.7 0
vertex 2.7 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 -0.7 0
vertex 1.9 -1 -0.2
vertex 2.7 -1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 -0.7 0
vertex 2.7 -1 -0.2
vertex 2.7 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 -1 -0.2
vertex 1.9 -0.7 0
vertex 1.9 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.7 -1 -0.2
vertex 2.7 -0.7 -0.4
vertex 2.7 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 0.1 -0.2
vertex 1.9 0.4 -0.4
vertex 2.7 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 0.1 -0.2
vertex 2.7 0.4 -0.4
vertex 2.7 0.1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 0.4 -0.4
vertex 1.9 0.4 0
vertex 2.7 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 0.4 -0.4
vertex 2.7 0.4 0
vertex 2.7 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 0.4 0
vertex 1.9 0.1 -0.2
vertex 2.7 0.1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 0.4 0
vertex 2.7 0.1 -0.2
vertex 2.7 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 0.1 -0.2
vertex 1.9 0.4 0
vertex 1.9 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.7 0.1 -0.2
vertex 2.7 0.4 -0.4
vertex 2.7 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.8 0.3 -0.2
vertex 3.2 0.3 -0.4
vertex 3.2 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.8 0.3 -0.2
vertex 3.2 -0.8 -0.4
vertex 2.8 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.2 0.3 -0.4
vertex 3.2 0.3 0
vertex 3.2 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.2 0.3 -0.4
vertex 3.2 -0.8 0
vertex 3.2 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.2 0.3 0
vertex 2.8 0.3 -0.2
vertex 2.8 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.2 0.3 0
vertex 2.8 -0.8 -0.2
vertex 3.2 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.8 0.3 -0.2
vertex 3.2 0.3 0
vertex 3.2 0.3 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.8 -0.8 -0.2
vertex 3.2 -0.8 -0.4
vertex 3.2 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.6 0.3 -0.2
vertex 3.9 0.3 -0.4
vertex 3.9 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.6 0.3 -0.2
vertex 3.9 -0.8 -0.4
vertex 3.6 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.9 0.3 -0.4
vertex 3.9 0.3 0
vertex 3.9 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.9 0.3 -0.4
vertex 3.9 -0.8 0
vertex 3.9 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.9 0.3 0
vertex 3.6 0.3 -0.2
vertex 3.6 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.9 0.3 0
vertex 3.6 -0.8 -0.2
vertex 3.9 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.6 0.3 -0.2
vertex 3.9 0.3 0
vertex 3.9 0.3 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.6 -0.8 -0.2
vertex 3.9 -0.8 -0.4
vertex 3.9 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3 0.1 -0.2
vertex 3 0.4 -0.4
vertex 3.8 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3 0.1 -0.2
vertex 3.8 0.4 -0.4
vertex 3.8 0.1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3 0.4 -0.4
vertex 3 0.4 0
vertex 3.8 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3 0.4 -0.4
vertex 3.8 0.4 0
vertex 3.8 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3 0.4 0
vertex 3 0.1 -0.2
vertex 3.8 0.1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3 0.4 0
vertex 3.8 0.1 -0.2
vertex 3.8 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3 0.1 -0.2
vertex 3 0.4 0
vertex 3 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3.8 0.1 -0.2
vertex 3.8 0.4 -0.4
vertex 3.8 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4 0.3 -0.2
vertex 4.3 0.3 -0.4
vertex 4.3 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4 0.3 -0.2
vertex 4.3 -0.8 -0.4
vertex 4 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.3 0.3 -0.4
vertex 4.3 0.3 0
vertex 4.3 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.3 0.3 -0.4
vertex 4.3 -0.8 0
vertex 4.3 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.3 0.3 0
vertex 4 0.3 -0.2
vertex 4 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.3 0.3 0
vertex 4 -0.8 -0.2
vertex 4.3 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4 0.3 -0.2
vertex 4.3 0.3 0
vertex 4.3 0.3 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4 -0.8 -0.2
vertex 4.3 -0.8 -0.4
vertex 4.3 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.4 -0.9 -0.2
vertex 4.1 -0.7 -0.4
vertex 4.9 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.4 -0.9 -0.2
vertex 4.9 0.4 -0.4
vertex 5.2 0.2 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.1 -0.7 -0.4
vertex 4.1 -0.7 0
vertex 4.9 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.1 -0.7 -0.4
vertex 4.9 0.4 0
vertex 4.9 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.1 -0.7 0
vertex 4.4 -0.9 -0.2
vertex 5.2 0.2 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.1 -0.7 0
vertex 5.2 0.2 -0.2
vertex 4.9 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.4 -0.9 -0.2
vertex 4.1 -0.7 0
vertex 4.1 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.2 0.2 -0.2
vertex 4.9 0.4 -0.4
vertex 4.9 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.8 0.3 -0.2
vertex 5.1 0.3 -0.4
vertex 5.1 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.8 0.3 -0.2
vertex 5.1 -0.8 -0.4
vertex 4.8 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.1 0.3 -0.4
vertex 5.1 0.3 0
vertex 5.1 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.1 0.3 -0.4
vertex 5.1 -0.8 0
vertex 5.1 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.1 0.3 0
vertex 4.8 0.3 -0.2
vertex 4.8 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.1 0.3 0
vertex 4.8 -0.8 -0.2
vertex 5.1 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.8 0.3 -0.2
vertex 5.1 0.3 0
vertex 5.1 0.3 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.8 -0.8 -0.2
vertex 5.1 -0.8 -0.4
vertex 5.1 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.1 0.3 -0.2
vertex 5.5 0.3 -0.4
vertex 5.5 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.1 0.3 -0.2
vertex 5.5 -0.8 -0.4
vertex 5.1 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.5 0.3 -0.4
vertex 5.5 0.3 0
vertex 5.5 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.5 0.3 -0.4
vertex 5.5 -0.8 0
vertex 5.5 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.5 0.3 0
vertex 5.1 0.3 -0.2
vertex 5.1 -0.8 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.5 0.3 0
vertex 5.1 -0.8 -0.2
vertex 5.5 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.1 0.3 -0.2
vertex 5.5 0.3 0
vertex 5.5 0.3 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.1 -0.8 -0.2
vertex 5.5 -0.8 -0.4
vertex 5.5 -0.8 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.4 -1 -0.2
vertex 5.4 -0.7 -0.4
vertex 6 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.4 -1 -0.2
vertex 6 -0.7 -0.4
vertex 6 -1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.4 -0.7 -0.4
vertex 5.4 -0.7 0
vertex 6 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.4 -0.7 -0.4
vertex 6 -0.7 0
vertex 6 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.4 -0.7 0
vertex 5.4 -1 -0.2
vertex 6 -1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.4 -0.7 0
vertex 6 -1 -0.2
vertex 6 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.4 -1 -0.2
vertex 5.4 -0.7 0
vertex 5.4 -0.7 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 6 -1 -0.2
vertex 6 -0.7 -0.4
vertex 6 -0.7 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.4 0.1 -0.2
vertex 5.4 0.4 -0.4
vertex 6 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.4 0.1 -0.2
vertex 6 0.4 -0.4
vertex 6 0.1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.4 0.4 -0.4
vertex 5.4 0.4 0
vertex 6 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.4 0.4 -0.4
vertex 6 0.4 0
vertex 6 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.4 0.4 0
vertex 5.4 0.1 -0.2
vertex 6 0.1 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.4 0.4 0
vertex 6 0.1 -0.2
vertex 6 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.4 0.1 -0.2
vertex 5.4 0.4 0
vertex 5.4 0.4 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 6 0.1 -0.2
vertex 6 0.4 -0.4
vertex 6 0.4 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.8 0.2 -0.2
vertex 6.1 0.3 -0.4
vertex 6.3 -0.2 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.8 0.2 -0.2
vertex 6.3 -0.2 -0.4
vertex 5.9 -0.3 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 6.1 0.3 -0.4
vertex 6.1 0.3 0
vertex 6.3 -0.2 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 6.1 0.3 -0.4
vertex 6.3 -0.2 0
vertex 6.3 -0.2 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 6.1 0.3 0
vertex 5.8 0.2 -0.2
vertex 5.9 -0.3 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 6.1 0.3 0
vertex 5.9 -0.3 -0.2
vertex 6.3 -0.2 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.8 0.2 -0.2
vertex 6.1 0.3 0
vertex 6.1 0.3 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.9 -0.3 -0.2
vertex 6.3 -0.2 -0.4
vertex 6.3 -0.2 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 6.2 -0.9 -0.2
vertex 5.9 -0.8 -0.4
vertex 6 -0.2 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 6.2 -0.9 -0.2
vertex 6 -0.2 -0.4
vertex 6.4 -0.3 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.9 -0.8 -0.4
vertex 5.9 -0.8 0
vertex 6 -0.2 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.9 -0.8 -0.4
vertex 6 -0.2 0
vertex 6 -0.2 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.9 -0.8 0
vertex 6.2 -0.9 -0.2
vertex 6.4 -0.3 -0.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.9 -0.8 0
vertex 6.4 -0.3 -0.2
vertex 6 -0.2 0
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 6.2 -0.9 -0.2
vertex 5.9 -0.8 0
vertex 5.9 -0.8 -0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 6.4 -0.3 -0.2
vertex 6 -0.2 -0.4
vertex 6 -0.2 0
endloop
endfacet
endsolid room02
```

</details>

<details name="corridor">
<summary><b>ROOM 03 // TURN AROUND — (Do not open this room)</b></summary>

```stl
solid room03
facet normal -0.1 -0.1 1
outer loop
vertex -2.9 -1.9 6
vertex 2.2 -1.9 6.6
vertex 2.1 2.6 7.1
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -2.9 -1.9 6
vertex 2.1 2.6 7.1
vertex -3 2.6 6.5
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -2.7 2.8 4.3
vertex 2.4 2.8 4.9
vertex 2.4 -1.7 4.4
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -2.7 2.8 4.3
vertex 2.4 -1.7 4.4
vertex -2.6 -1.7 3.8
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -2.6 -1.7 3.8
vertex 2.4 -1.7 4.4
vertex 2.2 -1.9 6.6
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -2.6 -1.7 3.8
vertex 2.2 -1.9 6.6
vertex -2.9 -1.9 6
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 2.4 2.8 4.9
vertex -2.7 2.8 4.3
vertex -3 2.6 6.5
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 2.4 2.8 4.9
vertex -3 2.6 6.5
vertex 2.1 2.6 7.1
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -2.7 2.8 4.3
vertex -2.6 -1.7 3.8
vertex -2.9 -1.9 6
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -2.7 2.8 4.3
vertex -2.9 -1.9 6
vertex -3 2.6 6.5
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 2.4 -1.7 4.4
vertex 2.4 2.8 4.9
vertex 2.1 2.6 7.1
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 2.4 -1.7 4.4
vertex 2.1 2.6 7.1
vertex 2.2 -1.9 6.6
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -2.6 0.2 5
vertex 2.1 0.2 5.5
vertex 2.1 2.6 5.8
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -2.6 0.2 5
vertex 2.1 2.6 5.8
vertex -2.6 2.6 5.2
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -2.1 3 0.8
vertex 2.6 3 1.4
vertex 2.6 0.7 1.2
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -2.1 3 0.8
vertex 2.6 0.7 1.2
vertex -2.1 0.7 0.6
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -2.1 0.7 0.6
vertex 2.6 0.7 1.2
vertex 2.1 0.2 5.5
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -2.1 0.7 0.6
vertex 2.1 0.2 5.5
vertex -2.6 0.2 5
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 2.6 3 1.4
vertex -2.1 3 0.8
vertex -2.6 2.6 5.2
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 2.6 3 1.4
vertex -2.6 2.6 5.2
vertex 2.1 2.6 5.8
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -2.1 3 0.8
vertex -2.1 0.7 0.6
vertex -2.6 0.2 5
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -2.1 3 0.8
vertex -2.6 0.2 5
vertex -2.6 2.6 5.2
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 2.6 0.7 1.2
vertex 2.6 3 1.4
vertex 2.1 2.6 5.8
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 2.6 0.7 1.2
vertex 2.1 2.6 5.8
vertex 2.1 0.2 5.5
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -2.8 -1.7 4.6
vertex -1.8 -1.7 4.7
vertex -1.9 1.3 5
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -2.8 -1.7 4.6
vertex -1.9 1.3 5
vertex -2.8 1.3 4.9
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -2.4 1.7 1.5
vertex -1.5 1.7 1.6
vertex -1.4 -1.4 1.3
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -2.4 1.7 1.5
vertex -1.4 -1.4 1.3
vertex -2.4 -1.4 1.2
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -2.4 -1.4 1.2
vertex -1.4 -1.4 1.3
vertex -1.8 -1.7 4.7
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -2.4 -1.4 1.2
vertex -1.8 -1.7 4.7
vertex -2.8 -1.7 4.6
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex -1.5 1.7 1.6
vertex -2.4 1.7 1.5
vertex -2.8 1.3 4.9
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex -1.5 1.7 1.6
vertex -2.8 1.3 4.9
vertex -1.9 1.3 5
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -2.4 1.7 1.5
vertex -2.4 -1.4 1.2
vertex -2.8 -1.7 4.6
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -2.4 1.7 1.5
vertex -2.8 -1.7 4.6
vertex -2.8 1.3 4.9
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex -1.4 -1.4 1.3
vertex -1.5 1.7 1.6
vertex -1.9 1.3 5
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex -1.4 -1.4 1.3
vertex -1.9 1.3 5
vertex -1.8 -1.7 4.7
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex 1.4 -1.7 5.1
vertex 2.4 -1.7 5.2
vertex 2.3 1.3 5.5
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex 1.4 -1.7 5.1
vertex 2.3 1.3 5.5
vertex 1.4 1.3 5.4
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex 1.8 1.7 2
vertex 2.7 1.7 2.1
vertex 2.8 -1.4 1.8
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex 1.8 1.7 2
vertex 2.8 -1.4 1.8
vertex 1.8 -1.4 1.7
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex 1.8 -1.4 1.7
vertex 2.8 -1.4 1.8
vertex 2.4 -1.7 5.2
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex 1.8 -1.4 1.7
vertex 2.4 -1.7 5.2
vertex 1.4 -1.7 5.1
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 2.7 1.7 2.1
vertex 1.8 1.7 2
vertex 1.4 1.3 5.4
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 2.7 1.7 2.1
vertex 1.4 1.3 5.4
vertex 2.3 1.3 5.5
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex 1.8 1.7 2
vertex 1.8 -1.4 1.7
vertex 1.4 -1.7 5.1
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex 1.8 1.7 2
vertex 1.4 -1.7 5.1
vertex 1.4 1.3 5.4
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 2.8 -1.4 1.8
vertex 2.7 1.7 2.1
vertex 2.3 1.3 5.5
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 2.8 -1.4 1.8
vertex 2.3 1.3 5.5
vertex 2.4 -1.7 5.2
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -0.5 -2 4.6
vertex 0.2 -2 4.7
vertex 0.2 0.5 4.9
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -0.5 -2 4.6
vertex 0.2 0.5 4.9
vertex -0.6 0.5 4.8
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -0.3 0.7 2.6
vertex 0.4 0.7 2.7
vertex 0.5 -1.8 2.5
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -0.3 0.7 2.6
vertex 0.5 -1.8 2.5
vertex -0.3 -1.8 2.4
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -0.3 -1.8 2.4
vertex 0.5 -1.8 2.5
vertex 0.2 -2 4.7
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -0.3 -1.8 2.4
vertex 0.2 -2 4.7
vertex -0.5 -2 4.6
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 0.4 0.7 2.7
vertex -0.3 0.7 2.6
vertex -0.6 0.5 4.8
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 0.4 0.7 2.7
vertex -0.6 0.5 4.8
vertex 0.2 0.5 4.9
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -0.3 0.7 2.6
vertex -0.3 -1.8 2.4
vertex -0.5 -2 4.6
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -0.3 0.7 2.6
vertex -0.5 -2 4.6
vertex -0.6 0.5 4.8
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 0.5 -1.8 2.5
vertex 0.4 0.7 2.7
vertex 0.2 0.5 4.9
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 0.5 -1.8 2.5
vertex 0.2 0.5 4.9
vertex 0.2 -2 4.7
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -2.3 -1.6 2.4
vertex -0.4 -1.6 2.6
vertex -0.4 -0.1 2.8
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -2.3 -1.6 2.4
vertex -0.4 -0.1 2.8
vertex -2.3 -0.1 2.6
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -2.2 0 1.8
vertex -0.4 0 2
vertex -0.3 -1.5 1.8
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -2.2 0 1.8
vertex -0.3 -1.5 1.8
vertex -2.2 -1.5 1.6
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -2.2 -1.5 1.6
vertex -0.3 -1.5 1.8
vertex -0.4 -1.6 2.6
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -2.2 -1.5 1.6
vertex -0.4 -1.6 2.6
vertex -2.3 -1.6 2.4
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex -0.4 0 2
vertex -2.2 0 1.8
vertex -2.3 -0.1 2.6
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex -0.4 0 2
vertex -2.3 -0.1 2.6
vertex -0.4 -0.1 2.8
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -2.2 0 1.8
vertex -2.2 -1.5 1.6
vertex -2.3 -1.6 2.4
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -2.2 0 1.8
vertex -2.3 -1.6 2.4
vertex -2.3 -0.1 2.6
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex -0.3 -1.5 1.8
vertex -0.4 0 2
vertex -0.4 -0.1 2.8
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex -0.3 -1.5 1.8
vertex -0.4 -0.1 2.8
vertex -0.4 -1.6 2.6
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex 0.5 -1.6 2.8
vertex 2.4 -1.6 3
vertex 2.4 -0.1 3.1
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex 0.5 -1.6 2.8
vertex 2.4 -0.1 3.1
vertex 0.5 -0.1 2.9
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex 0.6 0 2.1
vertex 2.5 0 2.3
vertex 2.5 -1.5 2.2
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex 0.6 0 2.1
vertex 2.5 -1.5 2.2
vertex 0.6 -1.5 2
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex 0.6 -1.5 2
vertex 2.5 -1.5 2.2
vertex 2.4 -1.6 3
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex 0.6 -1.5 2
vertex 2.4 -1.6 3
vertex 0.5 -1.6 2.8
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 2.5 0 2.3
vertex 0.6 0 2.1
vertex 0.5 -0.1 2.9
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 2.5 0 2.3
vertex 0.5 -0.1 2.9
vertex 2.4 -0.1 3.1
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex 0.6 0 2.1
vertex 0.6 -1.5 2
vertex 0.5 -1.6 2.8
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex 0.6 0 2.1
vertex 0.5 -1.6 2.8
vertex 0.5 -0.1 2.9
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 2.5 -1.5 2.2
vertex 2.5 0 2.3
vertex 2.4 -0.1 3.1
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 2.5 -1.5 2.2
vertex 2.4 -0.1 3.1
vertex 2.4 -1.6 3
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -1.5 -1.7 0.5
vertex 2.1 -1.7 0.9
vertex 2 1.2 1.2
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -1.5 -1.7 0.5
vertex 2 1.2 1.2
vertex -1.5 1.2 0.8
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -1.4 1.3 -0.1
vertex 2.1 1.3 0.3
vertex 2.2 -1.6 0
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -1.4 1.3 -0.1
vertex 2.2 -1.6 0
vertex -1.4 -1.6 -0.4
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -1.4 -1.6 -0.4
vertex 2.2 -1.6 0
vertex 2.1 -1.7 0.9
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -1.4 -1.6 -0.4
vertex 2.1 -1.7 0.9
vertex -1.5 -1.7 0.5
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 2.1 1.3 0.3
vertex -1.4 1.3 -0.1
vertex -1.5 1.2 0.8
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 2.1 1.3 0.3
vertex -1.5 1.2 0.8
vertex 2 1.2 1.2
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -1.4 1.3 -0.1
vertex -1.4 -1.6 -0.4
vertex -1.5 -1.7 0.5
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -1.4 1.3 -0.1
vertex -1.5 -1.7 0.5
vertex -1.5 1.2 0.8
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 2.2 -1.6 0
vertex 2.1 1.3 0.3
vertex 2 1.2 1.2
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 2.2 -1.6 0
vertex 2 1.2 1.2
vertex 2.1 -1.7 0.9
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -1.8 -0.7 2
vertex -1.1 -0.7 2.1
vertex -1.1 1.2 2.2
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -1.8 -0.7 2
vertex -1.1 1.2 2.2
vertex -1.8 1.2 2.2
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -1.6 1.4 0.3
vertex -0.9 1.4 0.4
vertex -0.9 -0.5 0.2
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -1.6 1.4 0.3
vertex -0.9 -0.5 0.2
vertex -1.5 -0.5 0.1
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -1.5 -0.5 0.1
vertex -0.9 -0.5 0.2
vertex -1.1 -0.7 2.1
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -1.5 -0.5 0.1
vertex -1.1 -0.7 2.1
vertex -1.8 -0.7 2
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex -0.9 1.4 0.4
vertex -1.6 1.4 0.3
vertex -1.8 1.2 2.2
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex -0.9 1.4 0.4
vertex -1.8 1.2 2.2
vertex -1.1 1.2 2.2
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -1.6 1.4 0.3
vertex -1.5 -0.5 0.1
vertex -1.8 -0.7 2
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -1.6 1.4 0.3
vertex -1.8 -0.7 2
vertex -1.8 1.2 2.2
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex -0.9 -0.5 0.2
vertex -0.9 1.4 0.4
vertex -1.1 1.2 2.2
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex -0.9 -0.5 0.2
vertex -1.1 1.2 2.2
vertex -1.1 -0.7 2.1
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex 1.3 -0.7 2.3
vertex 2 -0.7 2.4
vertex 2 1.2 2.6
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex 1.3 -0.7 2.3
vertex 2 1.2 2.6
vertex 1.3 1.2 2.5
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex 1.5 1.4 0.7
vertex 2.2 1.4 0.8
vertex 2.2 -0.5 0.6
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex 1.5 1.4 0.7
vertex 2.2 -0.5 0.6
vertex 1.6 -0.5 0.5
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex 1.6 -0.5 0.5
vertex 2.2 -0.5 0.6
vertex 2 -0.7 2.4
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex 1.6 -0.5 0.5
vertex 2 -0.7 2.4
vertex 1.3 -0.7 2.3
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 2.2 1.4 0.8
vertex 1.5 1.4 0.7
vertex 1.3 1.2 2.5
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 2.2 1.4 0.8
vertex 1.3 1.2 2.5
vertex 2 1.2 2.6
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex 1.5 1.4 0.7
vertex 1.6 -0.5 0.5
vertex 1.3 -0.7 2.3
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex 1.5 1.4 0.7
vertex 1.3 -0.7 2.3
vertex 1.3 1.2 2.5
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 2.2 -0.5 0.6
vertex 2.2 1.4 0.8
vertex 2 1.2 2.6
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 2.2 -0.5 0.6
vertex 2 1.2 2.6
vertex 2 -0.7 2.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.1 0.1 4.5
vertex 1.8 0.1 5
vertex 1.7 0.7 5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.1 0.1 4.5
vertex 1.7 0.7 5
vertex -2.1 0.7 4.6
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.9 0.9 2.5
vertex 2 0.9 3
vertex 2 0.3 3
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.9 0.9 2.5
vertex 2 0.3 3
vertex -1.9 0.3 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.9 0.3 2.5
vertex 2 0.3 3
vertex 1.8 0.1 5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.9 0.3 2.5
vertex 1.8 0.1 5
vertex -2.1 0.1 4.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2 0.9 3
vertex -1.9 0.9 2.5
vertex -2.1 0.7 4.6
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2 0.9 3
vertex -2.1 0.7 4.6
vertex 1.7 0.7 5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.9 0.9 2.5
vertex -1.9 0.3 2.5
vertex -2.1 0.1 4.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.9 0.9 2.5
vertex -2.1 0.1 4.5
vertex -2.1 0.7 4.6
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2 0.3 3
vertex 2 0.9 3
vertex 1.7 0.7 5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2 0.3 3
vertex 1.7 0.7 5
vertex 1.8 0.1 5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.3 0.2 2.2
vertex 1.5 0.2 2.6
vertex 1.5 0.8 2.6
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.3 0.2 2.2
vertex 1.5 0.8 2.6
vertex -1.3 0.8 2.3
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.1 1 0.4
vertex 1.7 1 0.8
vertex 1.8 0.3 0.7
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.1 1 0.4
vertex 1.8 0.3 0.7
vertex -1.1 0.3 0.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.1 0.3 0.4
vertex 1.8 0.3 0.7
vertex 1.5 0.2 2.6
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.1 0.3 0.4
vertex 1.5 0.2 2.6
vertex -1.3 0.2 2.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.7 1 0.8
vertex -1.1 1 0.4
vertex -1.3 0.8 2.3
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.7 1 0.8
vertex -1.3 0.8 2.3
vertex 1.5 0.8 2.6
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.1 1 0.4
vertex -1.1 0.3 0.4
vertex -1.3 0.2 2.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.1 1 0.4
vertex -1.3 0.2 2.2
vertex -1.3 0.8 2.3
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.8 0.3 0.7
vertex 1.7 1 0.8
vertex 1.5 0.8 2.6
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.8 0.3 0.7
vertex 1.5 0.8 2.6
vertex 1.5 0.2 2.6
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -1.5 -0.4 3.7
vertex -1 -0.4 3.8
vertex -1 0 3.8
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -1.5 -0.4 3.7
vertex -1 0 3.8
vertex -1.5 0 3.7
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -1.4 0.1 3.3
vertex -0.9 0.1 3.3
vertex -0.9 -0.4 3.3
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -1.4 0.1 3.3
vertex -0.9 -0.4 3.3
vertex -1.4 -0.4 3.2
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -1.4 -0.4 3.2
vertex -0.9 -0.4 3.3
vertex -1 -0.4 3.8
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -1.4 -0.4 3.2
vertex -1 -0.4 3.8
vertex -1.5 -0.4 3.7
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex -0.9 0.1 3.3
vertex -1.4 0.1 3.3
vertex -1.5 0 3.7
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex -0.9 0.1 3.3
vertex -1.5 0 3.7
vertex -1 0 3.8
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -1.4 0.1 3.3
vertex -1.4 -0.4 3.2
vertex -1.5 -0.4 3.7
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -1.4 0.1 3.3
vertex -1.5 -0.4 3.7
vertex -1.5 0 3.7
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex -0.9 -0.4 3.3
vertex -0.9 0.1 3.3
vertex -1 0 3.8
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex -0.9 -0.4 3.3
vertex -1 0 3.8
vertex -1 -0.4 3.8
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex 0.8 -0.4 4
vertex 1.3 -0.4 4
vertex 1.3 0 4.1
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex 0.8 -0.4 4
vertex 1.3 0 4.1
vertex 0.8 0 4
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex 0.9 0.1 3.6
vertex 1.4 0.1 3.6
vertex 1.4 -0.4 3.6
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex 0.9 0.1 3.6
vertex 1.4 -0.4 3.6
vertex 0.9 -0.4 3.5
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex 0.9 -0.4 3.5
vertex 1.4 -0.4 3.6
vertex 1.3 -0.4 4
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex 0.9 -0.4 3.5
vertex 1.3 -0.4 4
vertex 0.8 -0.4 4
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 1.4 0.1 3.6
vertex 0.9 0.1 3.6
vertex 0.8 0 4
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 1.4 0.1 3.6
vertex 0.8 0 4
vertex 1.3 0 4.1
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex 0.9 0.1 3.6
vertex 0.9 -0.4 3.5
vertex 0.8 -0.4 4
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex 0.9 0.1 3.6
vertex 0.8 -0.4 4
vertex 0.8 0 4
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 1.4 -0.4 3.6
vertex 1.4 0.1 3.6
vertex 1.3 0 4.1
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 1.4 -0.4 3.6
vertex 1.3 0 4.1
vertex 1.3 -0.4 4
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -1.2 -1.3 2
vertex -0.9 -1.3 2.1
vertex -0.9 -0.9 2.1
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -1.2 -1.3 2
vertex -0.9 -0.9 2.1
vertex -1.2 -0.9 2.1
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -1.1 -0.8 1.4
vertex -0.8 -0.8 1.4
vertex -0.8 -1.2 1.4
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -1.1 -0.8 1.4
vertex -0.8 -1.2 1.4
vertex -1.1 -1.2 1.4
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -1.1 -1.2 1.4
vertex -0.8 -1.2 1.4
vertex -0.9 -1.3 2.1
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -1.1 -1.2 1.4
vertex -0.9 -1.3 2.1
vertex -1.2 -1.3 2
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex -0.8 -0.8 1.4
vertex -1.1 -0.8 1.4
vertex -1.2 -0.9 2.1
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex -0.8 -0.8 1.4
vertex -1.2 -0.9 2.1
vertex -0.9 -0.9 2.1
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -1.1 -0.8 1.4
vertex -1.1 -1.2 1.4
vertex -1.2 -1.3 2
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -1.1 -0.8 1.4
vertex -1.2 -1.3 2
vertex -1.2 -0.9 2.1
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex -0.8 -1.2 1.4
vertex -0.8 -0.8 1.4
vertex -0.9 -0.9 2.1
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex -0.8 -1.2 1.4
vertex -0.9 -0.9 2.1
vertex -0.9 -1.3 2.1
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -0.9 -1.1 1
vertex -0.5 -1.1 1.1
vertex -0.5 -0.7 1.1
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex -0.9 -1.1 1
vertex -0.5 -0.7 1.1
vertex -0.9 -0.7 1.1
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -0.8 -0.6 0.5
vertex -0.5 -0.6 0.5
vertex -0.5 -1 0.5
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex -0.8 -0.6 0.5
vertex -0.5 -1 0.5
vertex -0.8 -1 0.4
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -0.8 -1 0.4
vertex -0.5 -1 0.5
vertex -0.5 -1.1 1.1
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -0.8 -1 0.4
vertex -0.5 -1.1 1.1
vertex -0.9 -1.1 1
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex -0.5 -0.6 0.5
vertex -0.8 -0.6 0.5
vertex -0.9 -0.7 1.1
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex -0.5 -0.6 0.5
vertex -0.9 -0.7 1.1
vertex -0.5 -0.7 1.1
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -0.8 -0.6 0.5
vertex -0.8 -1 0.4
vertex -0.9 -1.1 1
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex -0.8 -0.6 0.5
vertex -0.9 -1.1 1
vertex -0.9 -0.7 1.1
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex -0.5 -1 0.5
vertex -0.5 -0.6 0.5
vertex -0.5 -0.7 1.1
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex -0.5 -1 0.5
vertex -0.5 -0.7 1.1
vertex -0.5 -1.1 1.1
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex 0 -1.3 2.2
vertex 0.3 -1.3 2.2
vertex 0.3 -0.9 2.3
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex 0 -1.3 2.2
vertex 0.3 -0.9 2.3
vertex -0.1 -0.9 2.2
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex 0 -0.8 1.5
vertex 0.4 -0.8 1.6
vertex 0.4 -1.2 1.5
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex 0 -0.8 1.5
vertex 0.4 -1.2 1.5
vertex 0 -1.2 1.5
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex 0 -1.2 1.5
vertex 0.4 -1.2 1.5
vertex 0.3 -1.3 2.2
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex 0 -1.2 1.5
vertex 0.3 -1.3 2.2
vertex 0 -1.3 2.2
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 0.4 -0.8 1.6
vertex 0 -0.8 1.5
vertex -0.1 -0.9 2.2
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 0.4 -0.8 1.6
vertex -0.1 -0.9 2.2
vertex 0.3 -0.9 2.3
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex 0 -0.8 1.5
vertex 0 -1.2 1.5
vertex 0 -1.3 2.2
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex 0 -0.8 1.5
vertex 0 -1.3 2.2
vertex -0.1 -0.9 2.2
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 0.4 -1.2 1.5
vertex 0.4 -0.8 1.6
vertex 0.3 -0.9 2.3
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 0.4 -1.2 1.5
vertex 0.3 -0.9 2.3
vertex 0.3 -1.3 2.2
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex 0.3 -1.1 1.2
vertex 0.6 -1.1 1.2
vertex 0.6 -0.7 1.2
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex 0.3 -1.1 1.2
vertex 0.6 -0.7 1.2
vertex 0.3 -0.7 1.2
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex 0.3 -0.6 0.6
vertex 0.7 -0.6 0.6
vertex 0.7 -1 0.6
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex 0.3 -0.6 0.6
vertex 0.7 -1 0.6
vertex 0.4 -1 0.6
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex 0.4 -1 0.6
vertex 0.7 -1 0.6
vertex 0.6 -1.1 1.2
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex 0.4 -1 0.6
vertex 0.6 -1.1 1.2
vertex 0.3 -1.1 1.2
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 0.7 -0.6 0.6
vertex 0.3 -0.6 0.6
vertex 0.3 -0.7 1.2
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 0.7 -0.6 0.6
vertex 0.3 -0.7 1.2
vertex 0.6 -0.7 1.2
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex 0.3 -0.6 0.6
vertex 0.4 -1 0.6
vertex 0.3 -1.1 1.2
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex 0.3 -0.6 0.6
vertex 0.3 -1.1 1.2
vertex 0.3 -0.7 1.2
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 0.7 -1 0.6
vertex 0.7 -0.6 0.6
vertex 0.6 -0.7 1.2
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 0.7 -1 0.6
vertex 0.6 -0.7 1.2
vertex 0.6 -1.1 1.2
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex 1.1 -1.3 2.3
vertex 1.4 -1.3 2.4
vertex 1.4 -0.9 2.4
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex 1.1 -1.3 2.3
vertex 1.4 -0.9 2.4
vertex 1.1 -0.9 2.4
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex 1.2 -0.8 1.7
vertex 1.5 -0.8 1.7
vertex 1.5 -1.2 1.7
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex 1.2 -0.8 1.7
vertex 1.5 -1.2 1.7
vertex 1.2 -1.2 1.6
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex 1.2 -1.2 1.6
vertex 1.5 -1.2 1.7
vertex 1.4 -1.3 2.4
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex 1.2 -1.2 1.6
vertex 1.4 -1.3 2.4
vertex 1.1 -1.3 2.3
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 1.5 -0.8 1.7
vertex 1.2 -0.8 1.7
vertex 1.1 -0.9 2.4
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 1.5 -0.8 1.7
vertex 1.1 -0.9 2.4
vertex 1.4 -0.9 2.4
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex 1.2 -0.8 1.7
vertex 1.2 -1.2 1.6
vertex 1.1 -1.3 2.3
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex 1.2 -0.8 1.7
vertex 1.1 -1.3 2.3
vertex 1.1 -0.9 2.4
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 1.5 -1.2 1.7
vertex 1.5 -0.8 1.7
vertex 1.4 -0.9 2.4
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 1.5 -1.2 1.7
vertex 1.4 -0.9 2.4
vertex 1.4 -1.3 2.4
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex 1.4 -1.1 1.3
vertex 1.8 -1.1 1.3
vertex 1.8 -0.7 1.4
endloop
endfacet
facet normal -0.1 -0.1 1
outer loop
vertex 1.4 -1.1 1.3
vertex 1.8 -0.7 1.4
vertex 1.4 -0.7 1.3
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex 1.5 -0.6 0.7
vertex 1.8 -0.6 0.8
vertex 1.8 -1 0.7
endloop
endfacet
facet normal 0.1 0.1 -1
outer loop
vertex 1.5 -0.6 0.7
vertex 1.8 -1 0.7
vertex 1.5 -1 0.7
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex 1.5 -1 0.7
vertex 1.8 -1 0.7
vertex 1.8 -1.1 1.3
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex 1.5 -1 0.7
vertex 1.8 -1.1 1.3
vertex 1.4 -1.1 1.3
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 1.8 -0.6 0.8
vertex 1.5 -0.6 0.7
vertex 1.4 -0.7 1.3
endloop
endfacet
facet normal 0 1 0.1
outer loop
vertex 1.8 -0.6 0.8
vertex 1.4 -0.7 1.3
vertex 1.8 -0.7 1.4
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex 1.5 -0.6 0.7
vertex 1.5 -1 0.7
vertex 1.4 -1.1 1.3
endloop
endfacet
facet normal -1 0 -0.1
outer loop
vertex 1.5 -0.6 0.7
vertex 1.4 -1.1 1.3
vertex 1.4 -0.7 1.3
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 1.8 -1 0.7
vertex 1.8 -0.6 0.8
vertex 1.8 -0.7 1.4
endloop
endfacet
facet normal 1 0 0.1
outer loop
vertex 1.8 -1 0.7
vertex 1.8 -0.7 1.4
vertex 1.8 -1.1 1.3
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6.3 -2.1 2.9
vertex -4.6 -1.4 2.9
vertex -4.7 -1.2 2.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6.3 -2.1 2.9
vertex -4.7 -1.2 2.4
vertex -6.4 -1.8 2.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5.8 -3.6 1.5
vertex -4.1 -2.9 1.5
vertex -4 -3.2 2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5.8 -3.6 1.5
vertex -4 -3.2 2
vertex -5.7 -3.8 2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5.7 -3.8 2
vertex -4 -3.2 2
vertex -4.6 -1.4 2.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5.7 -3.8 2
vertex -4.6 -1.4 2.9
vertex -6.3 -2.1 2.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.1 -2.9 1.5
vertex -5.8 -3.6 1.5
vertex -6.4 -1.8 2.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.1 -2.9 1.5
vertex -6.4 -1.8 2.4
vertex -4.7 -1.2 2.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5.8 -3.6 1.5
vertex -5.7 -3.8 2
vertex -6.3 -2.1 2.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5.8 -3.6 1.5
vertex -6.3 -2.1 2.9
vertex -6.4 -1.8 2.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4 -3.2 2
vertex -4.1 -2.9 1.5
vertex -4.7 -1.2 2.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4 -3.2 2
vertex -4.7 -1.2 2.4
vertex -4.6 -1.4 2.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6.1 -2 2.5
vertex -6.4 -2.2 2.4
vertex -7.2 -1.7 3.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6.1 -2 2.5
vertex -7.2 -1.7 3.8
vertex -7.1 -1.6 3.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6.4 -2.2 2.4
vertex -6.2 -2.4 2.7
vertex -7.1 -1.7 3.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6.4 -2.2 2.4
vertex -7.1 -1.7 3.9
vertex -7.2 -1.7 3.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6.2 -2.4 2.7
vertex -6.1 -2 2.5
vertex -7.1 -1.6 3.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6.2 -2.4 2.7
vertex -7.1 -1.6 3.9
vertex -7.1 -1.7 3.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6.1 -2 2.5
vertex -6.2 -2.4 2.7
vertex -6.4 -2.2 2.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -7.1 -1.6 3.9
vertex -7.2 -1.7 3.8
vertex -7.1 -1.7 3.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5.7 -1.8 2.6
vertex -6.1 -1.8 2.5
vertex -6.7 -0.4 4.7
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5.7 -1.8 2.6
vertex -6.7 -0.4 4.7
vertex -6.6 -0.4 4.7
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6.1 -1.8 2.5
vertex -6 -2.1 2.8
vertex -6.7 -0.5 4.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6.1 -1.8 2.5
vertex -6.7 -0.5 4.8
vertex -6.7 -0.4 4.7
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6 -2.1 2.8
vertex -5.7 -1.8 2.6
vertex -6.6 -0.4 4.7
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6 -2.1 2.8
vertex -6.6 -0.4 4.7
vertex -6.7 -0.5 4.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5.7 -1.8 2.6
vertex -6 -2.1 2.8
vertex -6.1 -1.8 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6.6 -0.4 4.7
vertex -6.7 -0.4 4.7
vertex -6.7 -0.5 4.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5.3 -1.6 2.7
vertex -5.7 -1.5 2.5
vertex -6.2 0.1 4.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5.3 -1.6 2.7
vertex -6.2 0.1 4.9
vertex -6.1 0 5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5.7 -1.5 2.5
vertex -5.6 -1.9 2.8
vertex -6.1 0 5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5.7 -1.5 2.5
vertex -6.1 0 5
vertex -6.2 0.1 4.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5.6 -1.9 2.8
vertex -5.3 -1.6 2.7
vertex -6.1 0 5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5.6 -1.9 2.8
vertex -6.1 0 5
vertex -6.1 0 5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5.3 -1.6 2.7
vertex -5.6 -1.9 2.8
vertex -5.7 -1.5 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -6.1 0 5
vertex -6.2 0.1 4.9
vertex -6.1 0 5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.8 -1.5 2.6
vertex -5.2 -1.4 2.5
vertex -5.4 0.1 4.7
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.8 -1.5 2.6
vertex -5.4 0.1 4.7
vertex -5.3 0 4.7
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5.2 -1.4 2.5
vertex -5.1 -1.7 2.8
vertex -5.4 0 4.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5.2 -1.4 2.5
vertex -5.4 0 4.8
vertex -5.4 0.1 4.7
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5.1 -1.7 2.8
vertex -4.8 -1.5 2.6
vertex -5.3 0 4.7
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5.1 -1.7 2.8
vertex -5.3 0 4.7
vertex -5.4 0 4.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.8 -1.5 2.6
vertex -5.1 -1.7 2.8
vertex -5.2 -1.4 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -5.3 0 4.7
vertex -5.4 0.1 4.7
vertex -5.4 0 4.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.4 -1.6 2.5
vertex -4.7 -1.5 2.4
vertex -4.6 -0.2 3.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.4 -1.6 2.5
vertex -4.6 -0.2 3.9
vertex -4.5 -0.2 4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.7 -1.5 2.4
vertex -4.7 -1.8 2.6
vertex -4.6 -0.3 4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.7 -1.5 2.4
vertex -4.6 -0.3 4
vertex -4.6 -0.2 3.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.7 -1.8 2.6
vertex -4.4 -1.6 2.5
vertex -4.5 -0.2 4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.7 -1.8 2.6
vertex -4.5 -0.2 4
vertex -4.6 -0.3 4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.4 -1.6 2.5
vertex -4.7 -1.8 2.6
vertex -4.7 -1.5 2.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -4.5 -0.2 4
vertex -4.6 -0.2 3.9
vertex -4.6 -0.3 4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.6 -1.4 2.9
vertex 6.3 -2.1 2.9
vertex 6.4 -1.8 2.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.6 -1.4 2.9
vertex 6.4 -1.8 2.4
vertex 4.7 -1.2 2.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.1 -2.9 1.5
vertex 5.8 -3.6 1.5
vertex 5.7 -3.8 2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.1 -2.9 1.5
vertex 5.7 -3.8 2
vertex 4 -3.2 2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4 -3.2 2
vertex 5.7 -3.8 2
vertex 6.3 -2.1 2.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4 -3.2 2
vertex 6.3 -2.1 2.9
vertex 4.6 -1.4 2.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.8 -3.6 1.5
vertex 4.1 -2.9 1.5
vertex 4.7 -1.2 2.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.8 -3.6 1.5
vertex 4.7 -1.2 2.4
vertex 6.4 -1.8 2.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.1 -2.9 1.5
vertex 4 -3.2 2
vertex 4.6 -1.4 2.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.1 -2.9 1.5
vertex 4.6 -1.4 2.9
vertex 4.7 -1.2 2.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.7 -3.8 2
vertex 5.8 -3.6 1.5
vertex 6.4 -1.8 2.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.7 -3.8 2
vertex 6.4 -1.8 2.4
vertex 6.3 -2.1 2.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.8 -1.5 2.5
vertex 4.4 -1.5 2.4
vertex 4.2 -0.6 3.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.8 -1.5 2.5
vertex 4.2 -0.6 3.8
vertex 4.4 -0.6 3.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.4 -1.5 2.4
vertex 4.5 -1.8 2.7
vertex 4.3 -0.7 3.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.4 -1.5 2.4
vertex 4.3 -0.7 3.9
vertex 4.2 -0.6 3.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.5 -1.8 2.7
vertex 4.8 -1.5 2.5
vertex 4.4 -0.6 3.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.5 -1.8 2.7
vertex 4.4 -0.6 3.9
vertex 4.3 -0.7 3.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.8 -1.5 2.5
vertex 4.5 -1.8 2.7
vertex 4.4 -1.5 2.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.4 -0.6 3.9
vertex 4.2 -0.6 3.8
vertex 4.3 -0.7 3.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.3 -1.6 2.6
vertex 5 -1.3 2.5
vertex 5.4 0.1 4.7
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.3 -1.6 2.6
vertex 5.4 0.1 4.7
vertex 5.5 0 4.7
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5 -1.3 2.5
vertex 4.9 -1.7 2.8
vertex 5.4 0 4.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5 -1.3 2.5
vertex 5.4 0 4.8
vertex 5.4 0.1 4.7
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.9 -1.7 2.8
vertex 5.3 -1.6 2.6
vertex 5.5 0 4.7
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 4.9 -1.7 2.8
vertex 5.5 0 4.7
vertex 5.4 0 4.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.3 -1.6 2.6
vertex 4.9 -1.7 2.8
vertex 5 -1.3 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.5 0 4.7
vertex 5.4 0.1 4.7
vertex 5.4 0 4.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.7 -1.7 2.7
vertex 5.5 -1.5 2.5
vertex 6.1 0.1 4.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.7 -1.7 2.7
vertex 6.1 0.1 4.9
vertex 6.2 0 5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.5 -1.5 2.5
vertex 5.3 -1.8 2.8
vertex 6.1 0 5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.5 -1.5 2.5
vertex 6.1 0 5
vertex 6.1 0.1 4.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.3 -1.8 2.8
vertex 5.7 -1.7 2.7
vertex 6.2 0 5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.3 -1.8 2.8
vertex 6.2 0 5
vertex 6.1 0 5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.7 -1.7 2.7
vertex 5.3 -1.8 2.8
vertex 5.5 -1.5 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 6.2 0 5
vertex 6.1 0.1 4.9
vertex 6.1 0 5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 6.2 -2 2.6
vertex 5.9 -1.7 2.5
vertex 6.7 -0.4 4.7
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 6.2 -2 2.6
vertex 6.7 -0.4 4.7
vertex 6.7 -0.5 4.7
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.9 -1.7 2.5
vertex 5.8 -2 2.8
vertex 6.6 -0.5 4.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.9 -1.7 2.5
vertex 6.6 -0.5 4.8
vertex 6.7 -0.4 4.7
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.8 -2 2.8
vertex 6.2 -2 2.6
vertex 6.7 -0.5 4.7
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 5.8 -2 2.8
vertex 6.7 -0.5 4.7
vertex 6.6 -0.5 4.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 6.2 -2 2.6
vertex 5.8 -2 2.8
vertex 5.9 -1.7 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 6.7 -0.5 4.7
vertex 6.7 -0.4 4.7
vertex 6.6 -0.5 4.8
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 6.4 -2.4 2.5
vertex 6.2 -2 2.4
vertex 7.2 -1.1 3.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 6.4 -2.4 2.5
vertex 7.2 -1.1 3.9
vertex 7.2 -1.2 4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 6.2 -2 2.4
vertex 6 -2.3 2.6
vertex 7.1 -1.2 4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 6.2 -2 2.4
vertex 7.1 -1.2 4
vertex 7.2 -1.1 3.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 6 -2.3 2.6
vertex 6.4 -2.4 2.5
vertex 7.2 -1.2 4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 6 -2.3 2.6
vertex 7.2 -1.2 4
vertex 7.1 -1.2 4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 6.4 -2.4 2.5
vertex 6 -2.3 2.6
vertex 6.2 -2 2.4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 7.2 -1.2 4
vertex 7.2 -1.1 3.9
vertex 7.1 -1.2 4
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.8 2.6 2.9
vertex -3.4 2.6 2.5
vertex -3.4 4.1 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.8 2.6 2.9
vertex -3.4 4.1 2.5
vertex -2.8 4.1 2.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.4 2.6 2.5
vertex -3.4 2.6 3.2
vertex -3.4 4.1 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.4 2.6 2.5
vertex -3.4 4.1 3.2
vertex -3.4 4.1 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.4 2.6 3.2
vertex -2.8 2.6 2.9
vertex -2.8 4.1 2.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.4 2.6 3.2
vertex -2.8 4.1 2.9
vertex -3.4 4.1 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.8 2.6 2.9
vertex -3.4 2.6 3.2
vertex -3.4 2.6 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.8 4.1 2.9
vertex -3.4 4.1 2.5
vertex -3.4 4.1 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.8 2.6 2.9
vertex -2.3 2.6 2.5
vertex -2.3 4.1 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.8 2.6 2.9
vertex -2.3 4.1 2.5
vertex -1.8 4.1 2.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.3 2.6 2.5
vertex -2.3 2.6 3.2
vertex -2.3 4.1 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.3 2.6 2.5
vertex -2.3 4.1 3.2
vertex -2.3 4.1 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.3 2.6 3.2
vertex -1.8 2.6 2.9
vertex -1.8 4.1 2.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.3 2.6 3.2
vertex -1.8 4.1 2.9
vertex -2.3 4.1 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.8 2.6 2.9
vertex -2.3 2.6 3.2
vertex -2.3 2.6 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.8 4.1 2.9
vertex -2.3 4.1 2.5
vertex -2.3 4.1 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.2 3 2.9
vertex -3.2 3.5 2.5
vertex -2.1 3.5 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.2 3 2.9
vertex -2.1 3.5 2.5
vertex -2.1 3 2.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.2 3.5 2.5
vertex -3.2 3.5 3.2
vertex -2.1 3.5 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.2 3.5 2.5
vertex -2.1 3.5 3.2
vertex -2.1 3.5 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.2 3.5 3.2
vertex -3.2 3 2.9
vertex -2.1 3 2.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.2 3.5 3.2
vertex -2.1 3 2.9
vertex -2.1 3.5 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -3.2 3 2.9
vertex -3.2 3.5 3.2
vertex -3.2 3.5 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -2.1 3 2.9
vertex -2.1 3.5 2.5
vertex -2.1 3.5 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.3 2.6 2.9
vertex -1.8 2.6 2.5
vertex -1.8 4.1 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.3 2.6 2.9
vertex -1.8 4.1 2.5
vertex -1.3 4.1 2.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.8 2.6 2.5
vertex -1.8 2.6 3.2
vertex -1.8 4.1 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.8 2.6 2.5
vertex -1.8 4.1 3.2
vertex -1.8 4.1 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.8 2.6 3.2
vertex -1.3 2.6 2.9
vertex -1.3 4.1 2.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.8 2.6 3.2
vertex -1.3 4.1 2.9
vertex -1.8 4.1 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.3 2.6 2.9
vertex -1.8 2.6 3.2
vertex -1.8 2.6 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.3 4.1 2.9
vertex -1.8 4.1 2.5
vertex -1.8 4.1 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.2 2.6 2.9
vertex -0.7 2.6 2.5
vertex -0.7 4.1 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.2 2.6 2.9
vertex -0.7 4.1 2.5
vertex -0.2 4.1 2.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.7 2.6 2.5
vertex -0.7 2.6 3.2
vertex -0.7 4.1 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.7 2.6 2.5
vertex -0.7 4.1 3.2
vertex -0.7 4.1 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.7 2.6 3.2
vertex -0.2 2.6 2.9
vertex -0.2 4.1 2.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.7 2.6 3.2
vertex -0.2 4.1 2.9
vertex -0.7 4.1 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.2 2.6 2.9
vertex -0.7 2.6 3.2
vertex -0.7 2.6 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.2 4.1 2.9
vertex -0.7 4.1 2.5
vertex -0.7 4.1 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.6 3.7 2.9
vertex -1.6 4.3 2.5
vertex -0.5 4.3 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.6 3.7 2.9
vertex -0.5 4.3 2.5
vertex -0.5 3.7 2.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.6 4.3 2.5
vertex -1.6 4.3 3.2
vertex -0.5 4.3 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.6 4.3 2.5
vertex -0.5 4.3 3.2
vertex -0.5 4.3 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.6 4.3 3.2
vertex -1.6 3.7 2.9
vertex -0.5 3.7 2.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.6 4.3 3.2
vertex -0.5 3.7 2.9
vertex -0.5 4.3 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.6 3.7 2.9
vertex -1.6 4.3 3.2
vertex -1.6 4.3 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.5 3.7 2.9
vertex -0.5 4.3 2.5
vertex -0.5 4.3 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.6 2.3 2.9
vertex -1.6 2.8 2.5
vertex -0.5 2.8 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.6 2.3 2.9
vertex -0.5 2.8 2.5
vertex -0.5 2.3 2.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.6 2.8 2.5
vertex -1.6 2.8 3.2
vertex -0.5 2.8 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.6 2.8 2.5
vertex -0.5 2.8 3.2
vertex -0.5 2.8 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.6 2.8 3.2
vertex -1.6 2.3 2.9
vertex -0.5 2.3 2.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.6 2.8 3.2
vertex -0.5 2.3 2.9
vertex -0.5 2.8 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -1.6 2.3 2.9
vertex -1.6 2.8 3.2
vertex -1.6 2.8 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.5 2.3 2.9
vertex -0.5 2.8 2.5
vertex -0.5 2.8 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.3 2.6 2.9
vertex -0.2 2.6 2.5
vertex -0.2 4.1 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.3 2.6 2.9
vertex -0.2 4.1 2.5
vertex 0.3 4.1 2.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.2 2.6 2.5
vertex -0.2 2.6 3.2
vertex -0.2 4.1 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.2 2.6 2.5
vertex -0.2 4.1 3.2
vertex -0.2 4.1 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.2 2.6 3.2
vertex 0.3 2.6 2.9
vertex 0.3 4.1 2.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.2 2.6 3.2
vertex 0.3 4.1 2.9
vertex -0.2 4.1 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.3 2.6 2.9
vertex -0.2 2.6 3.2
vertex -0.2 2.6 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.3 4.1 2.9
vertex -0.2 4.1 2.5
vertex -0.2 4.1 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 3.9 2.9
vertex 0.1 4.2 2.5
vertex 1.2 2.7 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 3.9 2.9
vertex 1.2 2.7 2.5
vertex 0.7 2.4 2.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.1 4.2 2.5
vertex 0.1 4.2 3.2
vertex 1.2 2.7 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.1 4.2 2.5
vertex 1.2 2.7 3.2
vertex 1.2 2.7 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.1 4.2 3.2
vertex -0.3 3.9 2.9
vertex 0.7 2.4 2.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.1 4.2 3.2
vertex 0.7 2.4 2.9
vertex 1.2 2.7 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex -0.3 3.9 2.9
vertex 0.1 4.2 3.2
vertex 0.1 4.2 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.7 2.4 2.9
vertex 1.2 2.7 2.5
vertex 1.2 2.7 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.4 2.6 2.9
vertex 0.9 2.6 2.5
vertex 0.9 4.1 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.4 2.6 2.9
vertex 0.9 4.1 2.5
vertex 1.4 4.1 2.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.9 2.6 2.5
vertex 0.9 2.6 3.2
vertex 0.9 4.1 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.9 2.6 2.5
vertex 0.9 4.1 3.2
vertex 0.9 4.1 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.9 2.6 3.2
vertex 1.4 2.6 2.9
vertex 1.4 4.1 2.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 0.9 2.6 3.2
vertex 1.4 4.1 2.9
vertex 0.9 4.1 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.4 2.6 2.9
vertex 0.9 2.6 3.2
vertex 0.9 2.6 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.4 4.1 2.9
vertex 0.9 4.1 2.5
vertex 0.9 4.1 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 2.6 2.9
vertex 1.4 2.6 2.5
vertex 1.4 4.1 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 2.6 2.9
vertex 1.4 4.1 2.5
vertex 1.9 4.1 2.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.4 2.6 2.5
vertex 1.4 2.6 3.2
vertex 1.4 4.1 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.4 2.6 2.5
vertex 1.4 4.1 3.2
vertex 1.4 4.1 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.4 2.6 3.2
vertex 1.9 2.6 2.9
vertex 1.9 4.1 2.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.4 2.6 3.2
vertex 1.9 4.1 2.9
vertex 1.4 4.1 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 2.6 2.9
vertex 1.4 2.6 3.2
vertex 1.4 2.6 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.9 4.1 2.9
vertex 1.4 4.1 2.5
vertex 1.4 4.1 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3 2.6 2.9
vertex 2.4 2.6 2.5
vertex 2.4 4.1 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3 2.6 2.9
vertex 2.4 4.1 2.5
vertex 3 4.1 2.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.4 2.6 2.5
vertex 2.4 2.6 3.2
vertex 2.4 4.1 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.4 2.6 2.5
vertex 2.4 4.1 3.2
vertex 2.4 4.1 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.4 2.6 3.2
vertex 3 2.6 2.9
vertex 3 4.1 2.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.4 2.6 3.2
vertex 3 4.1 2.9
vertex 2.4 4.1 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3 2.6 2.9
vertex 2.4 2.6 3.2
vertex 2.4 2.6 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 3 4.1 2.9
vertex 2.4 4.1 2.5
vertex 2.4 4.1 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.5 3.7 2.9
vertex 1.5 4.3 2.5
vertex 2.6 4.3 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.5 3.7 2.9
vertex 2.6 4.3 2.5
vertex 2.6 3.7 2.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.5 4.3 2.5
vertex 1.5 4.3 3.2
vertex 2.6 4.3 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.5 4.3 2.5
vertex 2.6 4.3 3.2
vertex 2.6 4.3 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.5 4.3 3.2
vertex 1.5 3.7 2.9
vertex 2.6 3.7 2.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.5 4.3 3.2
vertex 2.6 3.7 2.9
vertex 2.6 4.3 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.5 3.7 2.9
vertex 1.5 4.3 3.2
vertex 1.5 4.3 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.6 3.7 2.9
vertex 2.6 4.3 2.5
vertex 2.6 4.3 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.5 3 2.9
vertex 1.5 3.5 2.5
vertex 2.6 3.5 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.5 3 2.9
vertex 2.6 3.5 2.5
vertex 2.6 3 2.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.5 3.5 2.5
vertex 1.5 3.5 3.2
vertex 2.6 3.5 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.5 3.5 2.5
vertex 2.6 3.5 3.2
vertex 2.6 3.5 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.5 3.5 3.2
vertex 1.5 3 2.9
vertex 2.6 3 2.9
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.5 3.5 3.2
vertex 2.6 3 2.9
vertex 2.6 3.5 3.2
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 1.5 3 2.9
vertex 1.5 3.5 3.2
vertex 1.5 3.5 2.5
endloop
endfacet
facet normal 0 0 0
outer loop
vertex 2.6 3 2.9
vertex 2.6 3.5 2.5
vertex 2.6 3.5 3.2
endloop
endfacet
endsolid room03
```

</details>
