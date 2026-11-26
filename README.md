<!-- HONA // 3D INTERACTIVE HORROR README -->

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

## DO NOT INSPECT THE TERMINAL (Interactive 3D WebGL Horror)

> **Controls:** Drag to orbit 360° · Zoom **into the CRT screen** · Flip **underneath the floor** · Toggle **Wireframe** in the top-right toolbar.

<details name="corridor" open>
<summary><b>ROOM 01 // THE TERMINAL — Inspect the desk. Spin behind the monitor. Flip the floor upside down.</b></summary>

```stl
solid room01
facet normal 0 0 1
outer loop
vertex -8 -7 0.5
vertex 8 -7 0.5
vertex 8 7 0.5
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -8 -7 0.5
vertex 8 7 0.5
vertex -8 7 0.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -8 7 0
vertex 8 7 0
vertex 8 -7 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -8 7 0
vertex 8 -7 0
vertex -8 -7 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -8 -7 0
vertex 8 -7 0
vertex 8 -7 0.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -8 -7 0
vertex 8 -7 0.5
vertex -8 -7 0.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 8 7 0
vertex -8 7 0
vertex -8 7 0.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 8 7 0
vertex -8 7 0.5
vertex 8 7 0.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -8 7 0
vertex -8 -7 0
vertex -8 -7 0.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -8 7 0
vertex -8 -7 0.5
vertex -8 7 0.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 8 -7 0
vertex 8 7 0
vertex 8 7 0.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 8 -7 0
vertex 8 7 0.5
vertex 8 -7 0.5
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -8 6.2 8.5
vertex -2.6 6.2 8.5
vertex -2.6 7 8.5
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -8 6.2 8.5
vertex -2.6 7 8.5
vertex -8 7 8.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -8 7 0.5
vertex -2.6 7 0.5
vertex -2.6 6.2 0.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -8 7 0.5
vertex -2.6 6.2 0.5
vertex -8 6.2 0.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -8 6.2 0.5
vertex -2.6 6.2 0.5
vertex -2.6 6.2 8.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -8 6.2 0.5
vertex -2.6 6.2 8.5
vertex -8 6.2 8.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.6 7 0.5
vertex -8 7 0.5
vertex -8 7 8.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.6 7 0.5
vertex -8 7 8.5
vertex -2.6 7 8.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -8 7 0.5
vertex -8 6.2 0.5
vertex -8 6.2 8.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -8 7 0.5
vertex -8 6.2 8.5
vertex -8 7 8.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.6 6.2 0.5
vertex -2.6 7 0.5
vertex -2.6 7 8.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.6 6.2 0.5
vertex -2.6 7 8.5
vertex -2.6 6.2 8.5
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.6 6.2 8.5
vertex 8 6.2 8.5
vertex 8 7 8.5
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.6 6.2 8.5
vertex 8 7 8.5
vertex 2.6 7 8.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.6 7 0.5
vertex 8 7 0.5
vertex 8 6.2 0.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.6 7 0.5
vertex 8 6.2 0.5
vertex 2.6 6.2 0.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.6 6.2 0.5
vertex 8 6.2 0.5
vertex 8 6.2 8.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.6 6.2 0.5
vertex 8 6.2 8.5
vertex 2.6 6.2 8.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 8 7 0.5
vertex 2.6 7 0.5
vertex 2.6 7 8.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 8 7 0.5
vertex 2.6 7 8.5
vertex 8 7 8.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.6 7 0.5
vertex 2.6 6.2 0.5
vertex 2.6 6.2 8.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.6 7 0.5
vertex 2.6 6.2 8.5
vertex 2.6 7 8.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 8 6.2 0.5
vertex 8 7 0.5
vertex 8 7 8.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 8 6.2 0.5
vertex 8 7 8.5
vertex 8 6.2 8.5
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.6 6.2 8.5
vertex 2.6 6.2 8.5
vertex 2.6 7 8.5
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.6 6.2 8.5
vertex 2.6 7 8.5
vertex -2.6 7 8.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.6 7 6.4
vertex 2.6 7 6.4
vertex 2.6 6.2 6.4
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.6 7 6.4
vertex 2.6 6.2 6.4
vertex -2.6 6.2 6.4
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.6 6.2 6.4
vertex 2.6 6.2 6.4
vertex 2.6 6.2 8.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.6 6.2 6.4
vertex 2.6 6.2 8.5
vertex -2.6 6.2 8.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.6 7 6.4
vertex -2.6 7 6.4
vertex -2.6 7 8.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.6 7 6.4
vertex -2.6 7 8.5
vertex 2.6 7 8.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.6 7 6.4
vertex -2.6 6.2 6.4
vertex -2.6 6.2 8.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.6 7 6.4
vertex -2.6 6.2 8.5
vertex -2.6 7 8.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.6 6.2 6.4
vertex 2.6 7 6.4
vertex 2.6 7 8.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.6 6.2 6.4
vertex 2.6 7 8.5
vertex 2.6 6.2 8.5
endloop
endfacet
facet normal 0.03 -0.05 1
outer loop
vertex -7.07 -5.87 7.98
vertex -6.18 -5.78 7.96
vertex -6.26 -4.89 8
endloop
endfacet
facet normal 0.03 -0.05 1
outer loop
vertex -7.07 -5.87 7.98
vertex -6.26 -4.89 8
vertex -7.16 -4.98 8.03
endloop
endfacet
facet normal -0.03 0.05 -1
outer loop
vertex -7.42 -4.62 0.44
vertex -6.53 -4.53 0.42
vertex -6.44 -5.42 0.37
endloop
endfacet
facet normal -0.03 0.05 -1
outer loop
vertex -7.42 -4.62 0.44
vertex -6.44 -5.42 0.37
vertex -7.34 -5.51 0.4
endloop
endfacet
facet normal 0.1 -0.99 -0.05
outer loop
vertex -7.34 -5.51 0.4
vertex -6.44 -5.42 0.37
vertex -6.18 -5.78 7.96
endloop
endfacet
facet normal 0.1 -0.99 -0.05
outer loop
vertex -7.34 -5.51 0.4
vertex -6.18 -5.78 7.96
vertex -7.07 -5.87 7.98
endloop
endfacet
facet normal -0.1 0.99 0.05
outer loop
vertex -6.53 -4.53 0.42
vertex -7.42 -4.62 0.44
vertex -7.16 -4.98 8.03
endloop
endfacet
facet normal -0.1 0.99 0.05
outer loop
vertex -6.53 -4.53 0.42
vertex -7.16 -4.98 8.03
vertex -6.26 -4.89 8
endloop
endfacet
facet normal -0.99 -0.1 0.03
outer loop
vertex -7.42 -4.62 0.44
vertex -7.34 -5.51 0.4
vertex -7.07 -5.87 7.98
endloop
endfacet
facet normal -0.99 -0.1 0.03
outer loop
vertex -7.42 -4.62 0.44
vertex -7.07 -5.87 7.98
vertex -7.16 -4.98 8.03
endloop
endfacet
facet normal 0.99 0.1 -0.03
outer loop
vertex -6.44 -5.42 0.37
vertex -6.53 -4.53 0.42
vertex -6.26 -4.89 8
endloop
endfacet
facet normal 0.99 0.1 -0.03
outer loop
vertex -6.44 -5.42 0.37
vertex -6.26 -4.89 8
vertex -6.18 -5.78 7.96
endloop
endfacet
facet normal -0.05 0.04 1
outer loop
vertex 6.14 -5.45 7.99
vertex 7.03 -5.52 8.03
vertex 7.11 -4.62 8
endloop
endfacet
facet normal -0.05 0.04 1
outer loop
vertex 6.14 -5.45 7.99
vertex 7.11 -4.62 8
vertex 6.21 -4.55 7.95
endloop
endfacet
facet normal 0.05 -0.04 -1
outer loop
vertex 6.57 -4.88 0.37
vertex 7.46 -4.95 0.41
vertex 7.39 -5.85 0.45
endloop
endfacet
facet normal 0.05 -0.04 -1
outer loop
vertex 6.57 -4.88 0.37
vertex 7.39 -5.85 0.45
vertex 6.49 -5.78 0.4
endloop
endfacet
facet normal -0.08 -1 0.04
outer loop
vertex 6.49 -5.78 0.4
vertex 7.39 -5.85 0.45
vertex 7.03 -5.52 8.03
endloop
endfacet
facet normal -0.08 -1 0.04
outer loop
vertex 6.49 -5.78 0.4
vertex 7.03 -5.52 8.03
vertex 6.14 -5.45 7.99
endloop
endfacet
facet normal 0.08 1 -0.04
outer loop
vertex 7.46 -4.95 0.41
vertex 6.57 -4.88 0.37
vertex 6.21 -4.55 7.95
endloop
endfacet
facet normal 0.08 1 -0.04
outer loop
vertex 7.46 -4.95 0.41
vertex 6.21 -4.55 7.95
vertex 7.11 -4.62 8
endloop
endfacet
facet normal -1 0.08 -0.05
outer loop
vertex 6.57 -4.88 0.37
vertex 6.49 -5.78 0.4
vertex 6.14 -5.45 7.99
endloop
endfacet
facet normal -1 0.08 -0.05
outer loop
vertex 6.57 -4.88 0.37
vertex 6.14 -5.45 7.99
vertex 6.21 -4.55 7.95
endloop
endfacet
facet normal 1 -0.08 0.05
outer loop
vertex 7.39 -5.85 0.45
vertex 7.46 -4.95 0.41
vertex 7.11 -4.62 8
endloop
endfacet
facet normal 1 -0.08 0.05
outer loop
vertex 7.39 -5.85 0.45
vertex 7.11 -4.62 8
vertex 7.03 -5.52 8.03
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.2 -1.8 3.4
vertex 4.2 -1.8 3.4
vertex 4.2 2.2 3.4
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.2 -1.8 3.4
vertex 4.2 2.2 3.4
vertex -4.2 2.2 3.4
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.2 2.2 3
vertex 4.2 2.2 3
vertex 4.2 -1.8 3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.2 2.2 3
vertex 4.2 -1.8 3
vertex -4.2 -1.8 3
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.2 -1.8 3
vertex 4.2 -1.8 3
vertex 4.2 -1.8 3.4
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.2 -1.8 3
vertex 4.2 -1.8 3.4
vertex -4.2 -1.8 3.4
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4.2 2.2 3
vertex -4.2 2.2 3
vertex -4.2 2.2 3.4
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4.2 2.2 3
vertex -4.2 2.2 3.4
vertex 4.2 2.2 3.4
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.2 2.2 3
vertex -4.2 -1.8 3
vertex -4.2 -1.8 3.4
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.2 2.2 3
vertex -4.2 -1.8 3.4
vertex -4.2 2.2 3.4
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 4.2 -1.8 3
vertex 4.2 2.2 3
vertex 4.2 2.2 3.4
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 4.2 -1.8 3
vertex 4.2 2.2 3.4
vertex 4.2 -1.8 3.4
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.9 -1.5 3
vertex -3.5 -1.5 3
vertex -3.5 -1.1 3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.9 -1.5 3
vertex -3.5 -1.1 3
vertex -3.9 -1.1 3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.9 -1.1 0.5
vertex -3.5 -1.1 0.5
vertex -3.5 -1.5 0.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.9 -1.1 0.5
vertex -3.5 -1.5 0.5
vertex -3.9 -1.5 0.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.9 -1.5 0.5
vertex -3.5 -1.5 0.5
vertex -3.5 -1.5 3
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.9 -1.5 0.5
vertex -3.5 -1.5 3
vertex -3.9 -1.5 3
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.5 -1.1 0.5
vertex -3.9 -1.1 0.5
vertex -3.9 -1.1 3
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.5 -1.1 0.5
vertex -3.9 -1.1 3
vertex -3.5 -1.1 3
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.9 -1.1 0.5
vertex -3.9 -1.5 0.5
vertex -3.9 -1.5 3
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.9 -1.1 0.5
vertex -3.9 -1.5 3
vertex -3.9 -1.1 3
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.5 -1.5 0.5
vertex -3.5 -1.1 0.5
vertex -3.5 -1.1 3
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.5 -1.5 0.5
vertex -3.5 -1.1 3
vertex -3.5 -1.5 3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.5 -1.5 3
vertex 3.9 -1.5 3
vertex 3.9 -1.1 3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.5 -1.5 3
vertex 3.9 -1.1 3
vertex 3.5 -1.1 3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.5 -1.1 0.5
vertex 3.9 -1.1 0.5
vertex 3.9 -1.5 0.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.5 -1.1 0.5
vertex 3.9 -1.5 0.5
vertex 3.5 -1.5 0.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.5 -1.5 0.5
vertex 3.9 -1.5 0.5
vertex 3.9 -1.5 3
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.5 -1.5 0.5
vertex 3.9 -1.5 3
vertex 3.5 -1.5 3
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.9 -1.1 0.5
vertex 3.5 -1.1 0.5
vertex 3.5 -1.1 3
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.9 -1.1 0.5
vertex 3.5 -1.1 3
vertex 3.9 -1.1 3
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3.5 -1.1 0.5
vertex 3.5 -1.5 0.5
vertex 3.5 -1.5 3
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3.5 -1.1 0.5
vertex 3.5 -1.5 3
vertex 3.5 -1.1 3
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.9 -1.5 0.5
vertex 3.9 -1.1 0.5
vertex 3.9 -1.1 3
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.9 -1.5 0.5
vertex 3.9 -1.1 3
vertex 3.9 -1.5 3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.9 1.5 3
vertex -3.5 1.5 3
vertex -3.5 1.9 3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.9 1.5 3
vertex -3.5 1.9 3
vertex -3.9 1.9 3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.9 1.9 0.5
vertex -3.5 1.9 0.5
vertex -3.5 1.5 0.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.9 1.9 0.5
vertex -3.5 1.5 0.5
vertex -3.9 1.5 0.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.9 1.5 0.5
vertex -3.5 1.5 0.5
vertex -3.5 1.5 3
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.9 1.5 0.5
vertex -3.5 1.5 3
vertex -3.9 1.5 3
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.5 1.9 0.5
vertex -3.9 1.9 0.5
vertex -3.9 1.9 3
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.5 1.9 0.5
vertex -3.9 1.9 3
vertex -3.5 1.9 3
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.9 1.9 0.5
vertex -3.9 1.5 0.5
vertex -3.9 1.5 3
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.9 1.9 0.5
vertex -3.9 1.5 3
vertex -3.9 1.9 3
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.5 1.5 0.5
vertex -3.5 1.9 0.5
vertex -3.5 1.9 3
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.5 1.5 0.5
vertex -3.5 1.9 3
vertex -3.5 1.5 3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.5 1.5 3
vertex 3.9 1.5 3
vertex 3.9 1.9 3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.5 1.5 3
vertex 3.9 1.9 3
vertex 3.5 1.9 3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.5 1.9 0.5
vertex 3.9 1.9 0.5
vertex 3.9 1.5 0.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.5 1.9 0.5
vertex 3.9 1.5 0.5
vertex 3.5 1.5 0.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.5 1.5 0.5
vertex 3.9 1.5 0.5
vertex 3.9 1.5 3
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.5 1.5 0.5
vertex 3.9 1.5 3
vertex 3.5 1.5 3
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.9 1.9 0.5
vertex 3.5 1.9 0.5
vertex 3.5 1.9 3
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.9 1.9 0.5
vertex 3.5 1.9 3
vertex 3.9 1.9 3
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3.5 1.9 0.5
vertex 3.5 1.5 0.5
vertex 3.5 1.5 3
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3.5 1.9 0.5
vertex 3.5 1.5 3
vertex 3.5 1.9 3
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.9 1.5 0.5
vertex 3.9 1.9 0.5
vertex 3.9 1.9 3
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.9 1.5 0.5
vertex 3.9 1.9 3
vertex 3.9 1.5 3
endloop
endfacet
facet normal 0.01 -0.08 1
outer loop
vertex -1.76 -1.57 3.62
vertex 1.44 -1.34 3.62
vertex 1.36 -0.25 3.7
endloop
endfacet
facet normal 0.01 -0.08 1
outer loop
vertex -1.76 -1.57 3.62
vertex 1.36 -0.25 3.7
vertex -1.83 -0.47 3.7
endloop
endfacet
facet normal -0.01 0.08 -1
outer loop
vertex -1.84 -0.46 3.48
vertex 1.36 -0.23 3.48
vertex 1.43 -1.33 3.4
endloop
endfacet
facet normal -0.01 0.08 -1
outer loop
vertex -1.84 -0.46 3.48
vertex 1.43 -1.33 3.4
vertex -1.76 -1.55 3.4
endloop
endfacet
facet normal 0.07 -0.99 -0.08
outer loop
vertex -1.76 -1.55 3.4
vertex 1.43 -1.33 3.4
vertex 1.44 -1.34 3.62
endloop
endfacet
facet normal 0.07 -0.99 -0.08
outer loop
vertex -1.76 -1.55 3.4
vertex 1.44 -1.34 3.62
vertex -1.76 -1.57 3.62
endloop
endfacet
facet normal -0.07 0.99 0.08
outer loop
vertex 1.36 -0.23 3.48
vertex -1.84 -0.46 3.48
vertex -1.83 -0.47 3.7
endloop
endfacet
facet normal -0.07 0.99 0.08
outer loop
vertex 1.36 -0.23 3.48
vertex -1.83 -0.47 3.7
vertex 1.36 -0.25 3.7
endloop
endfacet
facet normal -1 -0.07 0
outer loop
vertex -1.84 -0.46 3.48
vertex -1.76 -1.55 3.4
vertex -1.76 -1.57 3.62
endloop
endfacet
facet normal -1 -0.07 0
outer loop
vertex -1.84 -0.46 3.48
vertex -1.76 -1.57 3.62
vertex -1.83 -0.47 3.7
endloop
endfacet
facet normal 1 0.07 0
outer loop
vertex 1.43 -1.33 3.4
vertex 1.36 -0.23 3.48
vertex 1.36 -0.25 3.7
endloop
endfacet
facet normal 1 0.07 0
outer loop
vertex 1.43 -1.33 3.4
vertex 1.36 -0.25 3.7
vertex 1.44 -1.34 3.62
endloop
endfacet
facet normal 0.18 0.04 0.98
outer loop
vertex 0.98 -5.61 1.71
vertex 2.81 -4.65 1.33
vertex 1.86 -2.78 1.44
endloop
endfacet
facet normal 0.18 0.04 0.98
outer loop
vertex 0.98 -5.61 1.71
vertex 1.86 -2.78 1.44
vertex 0.03 -3.74 1.81
endloop
endfacet
facet normal -0.18 -0.04 -0.98
outer loop
vertex -0.01 -3.75 1.57
vertex 1.82 -2.79 1.19
vertex 2.77 -4.66 1.09
endloop
endfacet
facet normal -0.18 -0.04 -0.98
outer loop
vertex -0.01 -3.75 1.57
vertex 2.77 -4.66 1.09
vertex 0.94 -5.62 1.46
endloop
endfacet
facet normal 0.45 -0.89 -0.05
outer loop
vertex 0.94 -5.62 1.46
vertex 2.77 -4.66 1.09
vertex 2.81 -4.65 1.33
endloop
endfacet
facet normal 0.45 -0.89 -0.05
outer loop
vertex 0.94 -5.62 1.46
vertex 2.81 -4.65 1.33
vertex 0.98 -5.61 1.71
endloop
endfacet
facet normal -0.45 0.89 0.05
outer loop
vertex 1.82 -2.79 1.19
vertex -0.01 -3.75 1.57
vertex 0.03 -3.74 1.81
endloop
endfacet
facet normal -0.45 0.89 0.05
outer loop
vertex 1.82 -2.79 1.19
vertex 0.03 -3.74 1.81
vertex 1.86 -2.78 1.44
endloop
endfacet
facet normal -0.87 -0.45 0.18
outer loop
vertex -0.01 -3.75 1.57
vertex 0.94 -5.62 1.46
vertex 0.98 -5.61 1.71
endloop
endfacet
facet normal -0.87 -0.45 0.18
outer loop
vertex -0.01 -3.75 1.57
vertex 0.98 -5.61 1.71
vertex 0.03 -3.74 1.81
endloop
endfacet
facet normal 0.87 0.45 -0.18
outer loop
vertex 2.77 -4.66 1.09
vertex 1.82 -2.79 1.19
vertex 1.86 -2.78 1.44
endloop
endfacet
facet normal 0.87 0.45 -0.18
outer loop
vertex 2.77 -4.66 1.09
vertex 1.86 -2.78 1.44
vertex 2.81 -4.65 1.33
endloop
endfacet
facet normal 0.04 0.19 0.98
outer loop
vertex 1.07 -5.38 3.82
vertex 2.92 -4.42 3.57
vertex 2.81 -4.2 3.54
endloop
endfacet
facet normal 0.04 0.19 0.98
outer loop
vertex 1.07 -5.38 3.82
vertex 2.81 -4.2 3.54
vertex 0.96 -5.17 3.79
endloop
endfacet
facet normal -0.04 -0.19 -0.98
outer loop
vertex 0.88 -5.58 1.63
vertex 2.73 -4.62 1.38
vertex 2.84 -4.83 1.41
endloop
endfacet
facet normal -0.04 -0.19 -0.98
outer loop
vertex 0.88 -5.58 1.63
vertex 2.84 -4.83 1.41
vertex 0.99 -5.8 1.66
endloop
endfacet
facet normal 0.47 -0.87 0.15
outer loop
vertex 0.99 -5.8 1.66
vertex 2.84 -4.83 1.41
vertex 2.92 -4.42 3.57
endloop
endfacet
facet normal 0.47 -0.87 0.15
outer loop
vertex 0.99 -5.8 1.66
vertex 2.92 -4.42 3.57
vertex 1.07 -5.38 3.82
endloop
endfacet
facet normal -0.47 0.87 -0.15
outer loop
vertex 2.73 -4.62 1.38
vertex 0.88 -5.58 1.63
vertex 0.96 -5.17 3.79
endloop
endfacet
facet normal -0.47 0.87 -0.15
outer loop
vertex 2.73 -4.62 1.38
vertex 0.96 -5.17 3.79
vertex 2.81 -4.2 3.54
endloop
endfacet
facet normal -0.88 -0.46 0.12
outer loop
vertex 0.88 -5.58 1.63
vertex 0.99 -5.8 1.66
vertex 1.07 -5.38 3.82
endloop
endfacet
facet normal -0.88 -0.46 0.12
outer loop
vertex 0.88 -5.58 1.63
vertex 1.07 -5.38 3.82
vertex 0.96 -5.17 3.79
endloop
endfacet
facet normal 0.88 0.46 -0.12
outer loop
vertex 2.84 -4.83 1.41
vertex 2.73 -4.62 1.38
vertex 2.81 -4.2 3.54
endloop
endfacet
facet normal 0.88 0.46 -0.12
outer loop
vertex 2.84 -4.83 1.41
vertex 2.81 -4.2 3.54
vertex 2.92 -4.42 3.57
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.4 -0.1 3.85
vertex 2.4 -0.1 3.85
vertex 2.4 2.6 3.85
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.4 -0.1 3.85
vertex 2.4 2.6 3.85
vertex -2.4 2.6 3.85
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
vertex 2.4 -0.1 3.85
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.4 -0.1 3.4
vertex 2.4 -0.1 3.85
vertex -2.4 -0.1 3.85
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.4 2.6 3.4
vertex -2.4 2.6 3.4
vertex -2.4 2.6 3.85
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.4 2.6 3.4
vertex -2.4 2.6 3.85
vertex 2.4 2.6 3.85
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.4 2.6 3.4
vertex -2.4 -0.1 3.4
vertex -2.4 -0.1 3.85
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.4 2.6 3.4
vertex -2.4 -0.1 3.85
vertex -2.4 2.6 3.85
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.4 -0.1 3.4
vertex 2.4 2.6 3.4
vertex 2.4 2.6 3.85
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.4 -0.1 3.4
vertex 2.4 2.6 3.85
vertex 2.4 -0.1 3.85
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
vertex -2.4 2.6 7.15
vertex 2.4 2.6 7.15
vertex 2.4 -0.1 7.15
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.4 2.6 7.15
vertex 2.4 -0.1 7.15
vertex -2.4 -0.1 7.15
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.4 -0.1 7.15
vertex 2.4 -0.1 7.15
vertex 2.4 -0.1 7.6
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.4 -0.1 7.15
vertex 2.4 -0.1 7.6
vertex -2.4 -0.1 7.6
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.4 2.6 7.15
vertex -2.4 2.6 7.15
vertex -2.4 2.6 7.6
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.4 2.6 7.15
vertex -2.4 2.6 7.6
vertex 2.4 2.6 7.6
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.4 2.6 7.15
vertex -2.4 -0.1 7.15
vertex -2.4 -0.1 7.6
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.4 2.6 7.15
vertex -2.4 -0.1 7.6
vertex -2.4 2.6 7.6
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.4 -0.1 7.15
vertex 2.4 2.6 7.15
vertex 2.4 2.6 7.6
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.4 -0.1 7.15
vertex 2.4 2.6 7.6
vertex 2.4 -0.1 7.6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.4 -0.1 7.15
vertex -1.95 -0.1 7.15
vertex -1.95 2.6 7.15
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.4 -0.1 7.15
vertex -1.95 2.6 7.15
vertex -2.4 2.6 7.15
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.4 2.6 3.85
vertex -1.95 2.6 3.85
vertex -1.95 -0.1 3.85
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.4 2.6 3.85
vertex -1.95 -0.1 3.85
vertex -2.4 -0.1 3.85
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.4 -0.1 3.85
vertex -1.95 -0.1 3.85
vertex -1.95 -0.1 7.15
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.4 -0.1 3.85
vertex -1.95 -0.1 7.15
vertex -2.4 -0.1 7.15
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.95 2.6 3.85
vertex -2.4 2.6 3.85
vertex -2.4 2.6 7.15
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.95 2.6 3.85
vertex -2.4 2.6 7.15
vertex -1.95 2.6 7.15
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.4 2.6 3.85
vertex -2.4 -0.1 3.85
vertex -2.4 -0.1 7.15
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.4 2.6 3.85
vertex -2.4 -0.1 7.15
vertex -2.4 2.6 7.15
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.95 -0.1 3.85
vertex -1.95 2.6 3.85
vertex -1.95 2.6 7.15
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.95 -0.1 3.85
vertex -1.95 2.6 7.15
vertex -1.95 -0.1 7.15
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.95 -0.1 7.15
vertex 2.4 -0.1 7.15
vertex 2.4 2.6 7.15
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.95 -0.1 7.15
vertex 2.4 2.6 7.15
vertex 1.95 2.6 7.15
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.95 2.6 3.85
vertex 2.4 2.6 3.85
vertex 2.4 -0.1 3.85
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.95 2.6 3.85
vertex 2.4 -0.1 3.85
vertex 1.95 -0.1 3.85
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.95 -0.1 3.85
vertex 2.4 -0.1 3.85
vertex 2.4 -0.1 7.15
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.95 -0.1 3.85
vertex 2.4 -0.1 7.15
vertex 1.95 -0.1 7.15
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.4 2.6 3.85
vertex 1.95 2.6 3.85
vertex 1.95 2.6 7.15
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.4 2.6 3.85
vertex 1.95 2.6 7.15
vertex 2.4 2.6 7.15
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.95 2.6 3.85
vertex 1.95 -0.1 3.85
vertex 1.95 -0.1 7.15
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.95 2.6 3.85
vertex 1.95 -0.1 7.15
vertex 1.95 2.6 7.15
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.4 -0.1 3.85
vertex 2.4 2.6 3.85
vertex 2.4 2.6 7.15
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.4 -0.1 3.85
vertex 2.4 2.6 7.15
vertex 2.4 -0.1 7.15
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2 2.2 7.15
vertex 2 2.2 7.15
vertex 2 2.6 7.15
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2 2.2 7.15
vertex 2 2.6 7.15
vertex -2 2.6 7.15
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2 2.6 3.85
vertex 2 2.6 3.85
vertex 2 2.2 3.85
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2 2.6 3.85
vertex 2 2.2 3.85
vertex -2 2.2 3.85
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2 2.2 3.85
vertex 2 2.2 3.85
vertex 2 2.2 7.15
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2 2.2 3.85
vertex 2 2.2 7.15
vertex -2 2.2 7.15
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2 2.6 3.85
vertex -2 2.6 3.85
vertex -2 2.6 7.15
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2 2.6 3.85
vertex -2 2.6 7.15
vertex 2 2.6 7.15
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2 2.6 3.85
vertex -2 2.2 3.85
vertex -2 2.2 7.15
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2 2.6 3.85
vertex -2 2.2 7.15
vertex -2 2.6 7.15
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2 2.2 3.85
vertex 2 2.6 3.85
vertex 2 2.6 7.15
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2 2.2 3.85
vertex 2 2.6 7.15
vertex 2 2.2 7.15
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
facet normal -0.12 -0.08 0.99
outer loop
vertex -0.9 0.57 6.43
vertex 0.66 0.57 6.62
vertex 0.65 1.98 6.73
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex -0.9 0.57 6.43
vertex 0.65 1.98 6.73
vertex -0.91 1.98 6.54
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex -0.83 2.04 5.87
vertex 0.73 2.04 6.05
vertex 0.75 0.63 5.94
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex -0.83 2.04 5.87
vertex 0.75 0.63 5.94
vertex -0.82 0.63 5.75
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex -0.82 0.63 5.75
vertex 0.75 0.63 5.94
vertex 0.66 0.57 6.62
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex -0.82 0.63 5.75
vertex 0.66 0.57 6.62
vertex -0.9 0.57 6.43
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex 0.73 2.04 6.05
vertex -0.83 2.04 5.87
vertex -0.91 1.98 6.54
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex 0.73 2.04 6.05
vertex -0.91 1.98 6.54
vertex 0.65 1.98 6.73
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -0.83 2.04 5.87
vertex -0.82 0.63 5.75
vertex -0.9 0.57 6.43
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -0.83 2.04 5.87
vertex -0.9 0.57 6.43
vertex -0.91 1.98 6.54
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.75 0.63 5.94
vertex 0.73 2.04 6.05
vertex 0.65 1.98 6.73
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.75 0.63 5.94
vertex 0.65 1.98 6.73
vertex 0.66 0.57 6.62
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex -0.81 1.24 6.1
vertex 0.65 1.24 6.27
vertex 0.65 1.97 6.33
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex -0.81 1.24 6.1
vertex 0.65 1.97 6.33
vertex -0.81 1.97 6.15
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex -0.65 2.08 4.8
vertex 0.81 2.08 4.98
vertex 0.82 1.34 4.92
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex -0.65 2.08 4.8
vertex 0.82 1.34 4.92
vertex -0.64 1.34 4.75
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex -0.64 1.34 4.75
vertex 0.82 1.34 4.92
vertex 0.65 1.24 6.27
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex -0.64 1.34 4.75
vertex 0.65 1.24 6.27
vertex -0.81 1.24 6.1
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex 0.81 2.08 4.98
vertex -0.65 2.08 4.8
vertex -0.81 1.97 6.15
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex 0.81 2.08 4.98
vertex -0.81 1.97 6.15
vertex 0.65 1.97 6.33
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -0.65 2.08 4.8
vertex -0.64 1.34 4.75
vertex -0.81 1.24 6.1
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -0.65 2.08 4.8
vertex -0.81 1.24 6.1
vertex -0.81 1.97 6.15
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.82 1.34 4.92
vertex 0.81 2.08 4.98
vertex 0.65 1.97 6.33
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.82 1.34 4.92
vertex 0.65 1.97 6.33
vertex 0.65 1.24 6.27
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex -0.86 0.63 5.99
vertex -0.56 0.63 6.02
vertex -0.57 1.57 6.1
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex -0.86 0.63 5.99
vertex -0.57 1.57 6.1
vertex -0.87 1.57 6.06
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex -0.74 1.66 5.02
vertex -0.45 1.66 5.06
vertex -0.44 0.72 4.98
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex -0.74 1.66 5.02
vertex -0.44 0.72 4.98
vertex -0.73 0.72 4.95
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex -0.73 0.72 4.95
vertex -0.44 0.72 4.98
vertex -0.56 0.63 6.02
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex -0.73 0.72 4.95
vertex -0.56 0.63 6.02
vertex -0.86 0.63 5.99
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex -0.45 1.66 5.06
vertex -0.74 1.66 5.02
vertex -0.87 1.57 6.06
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex -0.45 1.66 5.06
vertex -0.87 1.57 6.06
vertex -0.57 1.57 6.1
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -0.74 1.66 5.02
vertex -0.73 0.72 4.95
vertex -0.86 0.63 5.99
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -0.74 1.66 5.02
vertex -0.86 0.63 5.99
vertex -0.87 1.57 6.06
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex -0.44 0.72 4.98
vertex -0.45 1.66 5.06
vertex -0.57 1.57 6.1
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex -0.44 0.72 4.98
vertex -0.57 1.57 6.1
vertex -0.56 0.63 6.02
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex 0.44 0.63 6.14
vertex 0.73 0.63 6.18
vertex 0.72 1.57 6.25
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex 0.44 0.63 6.14
vertex 0.72 1.57 6.25
vertex 0.43 1.57 6.22
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex 0.55 1.66 5.18
vertex 0.84 1.66 5.22
vertex 0.85 0.72 5.14
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex 0.55 1.66 5.18
vertex 0.85 0.72 5.14
vertex 0.56 0.72 5.11
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex 0.56 0.72 5.11
vertex 0.85 0.72 5.14
vertex 0.73 0.63 6.18
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex 0.56 0.72 5.11
vertex 0.73 0.63 6.18
vertex 0.44 0.63 6.14
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex 0.84 1.66 5.22
vertex 0.55 1.66 5.18
vertex 0.43 1.57 6.22
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex 0.84 1.66 5.22
vertex 0.43 1.57 6.22
vertex 0.72 1.57 6.25
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 0.55 1.66 5.18
vertex 0.56 0.72 5.11
vertex 0.44 0.63 6.14
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 0.55 1.66 5.18
vertex 0.44 0.63 6.14
vertex 0.43 1.57 6.22
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.85 0.72 5.14
vertex 0.84 1.66 5.22
vertex 0.72 1.57 6.25
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.85 0.72 5.14
vertex 0.72 1.57 6.25
vertex 0.73 0.63 6.18
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex -0.17 0.53 5.98
vertex 0.06 0.53 6.01
vertex 0.05 1.31 6.07
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex -0.17 0.53 5.98
vertex 0.05 1.31 6.07
vertex -0.18 1.31 6.05
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex -0.09 1.37 5.37
vertex 0.13 1.37 5.4
vertex 0.14 0.58 5.34
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex -0.09 1.37 5.37
vertex 0.14 0.58 5.34
vertex -0.09 0.58 5.31
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex -0.09 0.58 5.31
vertex 0.14 0.58 5.34
vertex 0.06 0.53 6.01
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex -0.09 0.58 5.31
vertex 0.06 0.53 6.01
vertex -0.17 0.53 5.98
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex 0.13 1.37 5.4
vertex -0.09 1.37 5.37
vertex -0.18 1.31 6.05
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex 0.13 1.37 5.4
vertex -0.18 1.31 6.05
vertex 0.05 1.31 6.07
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -0.09 1.37 5.37
vertex -0.09 0.58 5.31
vertex -0.17 0.53 5.98
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -0.09 1.37 5.37
vertex -0.17 0.53 5.98
vertex -0.18 1.31 6.05
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.14 0.58 5.34
vertex 0.13 1.37 5.4
vertex 0.05 1.31 6.07
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.14 0.58 5.34
vertex 0.05 1.31 6.07
vertex 0.06 0.53 6.01
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex -0.71 0.66 5.32
vertex -0.13 0.66 5.39
vertex -0.14 1.13 5.43
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex -0.71 0.66 5.32
vertex -0.14 1.13 5.43
vertex -0.71 1.13 5.36
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex -0.68 1.15 5.11
vertex -0.11 1.15 5.18
vertex -0.1 0.68 5.14
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex -0.68 1.15 5.11
vertex -0.1 0.68 5.14
vertex -0.68 0.68 5.07
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex -0.68 0.68 5.07
vertex -0.1 0.68 5.14
vertex -0.13 0.66 5.39
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex -0.68 0.68 5.07
vertex -0.13 0.66 5.39
vertex -0.71 0.66 5.32
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex -0.11 1.15 5.18
vertex -0.68 1.15 5.11
vertex -0.71 1.13 5.36
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex -0.11 1.15 5.18
vertex -0.71 1.13 5.36
vertex -0.14 1.13 5.43
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -0.68 1.15 5.11
vertex -0.68 0.68 5.07
vertex -0.71 0.66 5.32
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -0.68 1.15 5.11
vertex -0.71 0.66 5.32
vertex -0.71 1.13 5.36
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex -0.1 0.68 5.14
vertex -0.11 1.15 5.18
vertex -0.14 1.13 5.43
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex -0.1 0.68 5.14
vertex -0.14 1.13 5.43
vertex -0.13 0.66 5.39
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex 0.17 0.66 5.42
vertex 0.74 0.66 5.49
vertex 0.74 1.13 5.53
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex 0.17 0.66 5.42
vertex 0.74 1.13 5.53
vertex 0.16 1.13 5.46
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex 0.19 1.15 5.21
vertex 0.77 1.15 5.28
vertex 0.77 0.68 5.24
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex 0.19 1.15 5.21
vertex 0.77 0.68 5.24
vertex 0.2 0.68 5.18
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex 0.2 0.68 5.18
vertex 0.77 0.68 5.24
vertex 0.74 0.66 5.49
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex 0.2 0.68 5.18
vertex 0.74 0.66 5.49
vertex 0.17 0.66 5.42
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex 0.77 1.15 5.28
vertex 0.19 1.15 5.21
vertex 0.16 1.13 5.46
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex 0.77 1.15 5.28
vertex 0.16 1.13 5.46
vertex 0.74 1.13 5.53
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 0.19 1.15 5.21
vertex 0.2 0.68 5.18
vertex 0.17 0.66 5.42
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 0.19 1.15 5.21
vertex 0.17 0.66 5.42
vertex 0.16 1.13 5.46
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.77 0.68 5.24
vertex 0.77 1.15 5.28
vertex 0.74 1.13 5.53
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.77 0.68 5.24
vertex 0.74 1.13 5.53
vertex 0.74 0.66 5.49
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex -0.45 1.11 5.72
vertex -0.31 1.11 5.73
vertex -0.31 1.26 5.74
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex -0.45 1.11 5.72
vertex -0.31 1.26 5.74
vertex -0.45 1.26 5.73
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex -0.44 1.27 5.58
vertex -0.29 1.27 5.6
vertex -0.29 1.12 5.59
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex -0.44 1.27 5.58
vertex -0.29 1.12 5.59
vertex -0.44 1.12 5.57
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex -0.44 1.12 5.57
vertex -0.29 1.12 5.59
vertex -0.31 1.11 5.73
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex -0.44 1.12 5.57
vertex -0.31 1.11 5.73
vertex -0.45 1.11 5.72
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex -0.29 1.27 5.6
vertex -0.44 1.27 5.58
vertex -0.45 1.26 5.73
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex -0.29 1.27 5.6
vertex -0.45 1.26 5.73
vertex -0.31 1.26 5.74
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -0.44 1.27 5.58
vertex -0.44 1.12 5.57
vertex -0.45 1.11 5.72
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -0.44 1.27 5.58
vertex -0.45 1.11 5.72
vertex -0.45 1.26 5.73
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex -0.29 1.12 5.59
vertex -0.29 1.27 5.6
vertex -0.31 1.26 5.74
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex -0.29 1.12 5.59
vertex -0.31 1.26 5.74
vertex -0.31 1.11 5.73
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex 0.26 1.11 5.8
vertex 0.4 1.11 5.82
vertex 0.4 1.26 5.83
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex 0.26 1.11 5.8
vertex 0.4 1.26 5.83
vertex 0.25 1.26 5.81
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex 0.27 1.27 5.67
vertex 0.42 1.27 5.68
vertex 0.42 1.12 5.67
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex 0.27 1.27 5.67
vertex 0.42 1.12 5.67
vertex 0.27 1.12 5.66
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex 0.27 1.12 5.66
vertex 0.42 1.12 5.67
vertex 0.4 1.11 5.82
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex 0.27 1.12 5.66
vertex 0.4 1.11 5.82
vertex 0.26 1.11 5.8
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex 0.42 1.27 5.68
vertex 0.27 1.27 5.67
vertex 0.25 1.26 5.81
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex 0.42 1.27 5.68
vertex 0.25 1.26 5.81
vertex 0.4 1.26 5.83
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 0.27 1.27 5.67
vertex 0.27 1.12 5.66
vertex 0.26 1.11 5.8
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 0.27 1.27 5.67
vertex 0.26 1.11 5.8
vertex 0.25 1.26 5.81
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.42 1.12 5.67
vertex 0.42 1.27 5.68
vertex 0.4 1.26 5.83
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.42 1.12 5.67
vertex 0.4 1.26 5.83
vertex 0.4 1.11 5.82
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex -0.46 0.61 4.72
vertex 0.64 0.61 4.85
vertex 0.63 1.5 4.92
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex -0.46 0.61 4.72
vertex 0.63 1.5 4.92
vertex -0.46 1.5 4.79
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex -0.43 1.52 4.52
vertex 0.66 1.52 4.65
vertex 0.67 0.63 4.58
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex -0.43 1.52 4.52
vertex 0.67 0.63 4.58
vertex -0.42 0.63 4.45
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex -0.42 0.63 4.45
vertex 0.67 0.63 4.58
vertex 0.64 0.61 4.85
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex -0.42 0.63 4.45
vertex 0.64 0.61 4.85
vertex -0.46 0.61 4.72
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex 0.66 1.52 4.65
vertex -0.43 1.52 4.52
vertex -0.46 1.5 4.79
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex 0.66 1.52 4.65
vertex -0.46 1.5 4.79
vertex 0.63 1.5 4.92
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -0.43 1.52 4.52
vertex -0.42 0.63 4.45
vertex -0.46 0.61 4.72
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -0.43 1.52 4.52
vertex -0.46 0.61 4.72
vertex -0.46 1.5 4.79
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.67 0.63 4.58
vertex 0.66 1.52 4.65
vertex 0.63 1.5 4.92
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.67 0.63 4.58
vertex 0.63 1.5 4.92
vertex 0.64 0.61 4.85
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex -0.55 0.94 5.18
vertex -0.34 0.94 5.2
vertex -0.34 1.51 5.25
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex -0.55 0.94 5.18
vertex -0.34 1.51 5.25
vertex -0.55 1.51 5.22
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex -0.48 1.56 4.65
vertex -0.28 1.56 4.67
vertex -0.27 0.98 4.63
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex -0.48 1.56 4.65
vertex -0.27 0.98 4.63
vertex -0.48 0.98 4.6
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex -0.48 0.98 4.6
vertex -0.27 0.98 4.63
vertex -0.34 0.94 5.2
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex -0.48 0.98 4.6
vertex -0.34 0.94 5.2
vertex -0.55 0.94 5.18
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex -0.28 1.56 4.67
vertex -0.48 1.56 4.65
vertex -0.55 1.51 5.22
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex -0.28 1.56 4.67
vertex -0.55 1.51 5.22
vertex -0.34 1.51 5.25
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -0.48 1.56 4.65
vertex -0.48 0.98 4.6
vertex -0.55 0.94 5.18
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -0.48 1.56 4.65
vertex -0.55 0.94 5.18
vertex -0.55 1.51 5.22
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex -0.27 0.98 4.63
vertex -0.28 1.56 4.67
vertex -0.34 1.51 5.25
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex -0.27 0.98 4.63
vertex -0.34 1.51 5.25
vertex -0.34 0.94 5.2
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex 0.41 0.94 5.29
vertex 0.62 0.94 5.32
vertex 0.61 1.51 5.36
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex 0.41 0.94 5.29
vertex 0.61 1.51 5.36
vertex 0.41 1.51 5.34
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex 0.48 1.56 4.77
vertex 0.68 1.56 4.79
vertex 0.69 0.98 4.74
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex 0.48 1.56 4.77
vertex 0.69 0.98 4.74
vertex 0.48 0.98 4.72
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex 0.48 0.98 4.72
vertex 0.69 0.98 4.74
vertex 0.62 0.94 5.32
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex 0.48 0.98 4.72
vertex 0.62 0.94 5.32
vertex 0.41 0.94 5.29
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex 0.68 1.56 4.79
vertex 0.48 1.56 4.77
vertex 0.41 1.51 5.34
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex 0.68 1.56 4.79
vertex 0.41 1.51 5.34
vertex 0.61 1.51 5.36
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 0.48 1.56 4.77
vertex 0.48 0.98 4.72
vertex 0.41 0.94 5.29
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 0.48 1.56 4.77
vertex 0.41 0.94 5.29
vertex 0.41 1.51 5.34
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.69 0.98 4.74
vertex 0.68 1.56 4.79
vertex 0.61 1.51 5.36
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.69 0.98 4.74
vertex 0.61 1.51 5.36
vertex 0.62 0.94 5.32
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex -0.36 0.75 5.19
vertex -0.27 0.75 5.2
vertex -0.28 0.88 5.21
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex -0.36 0.75 5.19
vertex -0.28 0.88 5.21
vertex -0.36 0.88 5.2
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex -0.34 0.89 5.01
vertex -0.25 0.89 5.02
vertex -0.25 0.77 5.01
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex -0.34 0.89 5.01
vertex -0.25 0.77 5.01
vertex -0.34 0.77 5
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex -0.34 0.77 5
vertex -0.25 0.77 5.01
vertex -0.27 0.75 5.2
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex -0.34 0.77 5
vertex -0.27 0.75 5.2
vertex -0.36 0.75 5.19
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex -0.25 0.89 5.02
vertex -0.34 0.89 5.01
vertex -0.36 0.88 5.2
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex -0.25 0.89 5.02
vertex -0.36 0.88 5.2
vertex -0.28 0.88 5.21
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -0.34 0.89 5.01
vertex -0.34 0.77 5
vertex -0.36 0.75 5.19
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -0.34 0.89 5.01
vertex -0.36 0.75 5.19
vertex -0.36 0.88 5.2
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex -0.25 0.77 5.01
vertex -0.25 0.89 5.02
vertex -0.28 0.88 5.21
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex -0.25 0.77 5.01
vertex -0.28 0.88 5.21
vertex -0.27 0.75 5.2
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex -0.28 0.8 4.87
vertex -0.19 0.8 4.88
vertex -0.2 0.93 4.89
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex -0.28 0.8 4.87
vertex -0.2 0.93 4.89
vertex -0.28 0.93 4.88
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex -0.26 0.94 4.72
vertex -0.18 0.94 4.73
vertex -0.17 0.81 4.72
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex -0.26 0.94 4.72
vertex -0.17 0.81 4.72
vertex -0.26 0.81 4.71
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex -0.26 0.81 4.71
vertex -0.17 0.81 4.72
vertex -0.19 0.8 4.88
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex -0.26 0.81 4.71
vertex -0.19 0.8 4.88
vertex -0.28 0.8 4.87
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex -0.18 0.94 4.73
vertex -0.26 0.94 4.72
vertex -0.28 0.93 4.88
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex -0.18 0.94 4.73
vertex -0.28 0.93 4.88
vertex -0.2 0.93 4.89
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -0.26 0.94 4.72
vertex -0.26 0.81 4.71
vertex -0.28 0.8 4.87
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -0.26 0.94 4.72
vertex -0.28 0.8 4.87
vertex -0.28 0.93 4.88
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex -0.17 0.81 4.72
vertex -0.18 0.94 4.73
vertex -0.2 0.93 4.89
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex -0.17 0.81 4.72
vertex -0.2 0.93 4.89
vertex -0.19 0.8 4.88
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex -0.18 0.75 5.21
vertex -0.1 0.75 5.22
vertex -0.1 0.88 5.23
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex -0.18 0.75 5.21
vertex -0.1 0.88 5.23
vertex -0.18 0.88 5.22
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex -0.16 0.89 5.03
vertex -0.08 0.89 5.04
vertex -0.08 0.77 5.03
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex -0.16 0.89 5.03
vertex -0.08 0.77 5.03
vertex -0.16 0.77 5.02
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex -0.16 0.77 5.02
vertex -0.08 0.77 5.03
vertex -0.1 0.75 5.22
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex -0.16 0.77 5.02
vertex -0.1 0.75 5.22
vertex -0.18 0.75 5.21
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex -0.08 0.89 5.04
vertex -0.16 0.89 5.03
vertex -0.18 0.88 5.22
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex -0.08 0.89 5.04
vertex -0.18 0.88 5.22
vertex -0.1 0.88 5.23
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -0.16 0.89 5.03
vertex -0.16 0.77 5.02
vertex -0.18 0.75 5.21
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -0.16 0.89 5.03
vertex -0.18 0.75 5.21
vertex -0.18 0.88 5.22
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex -0.08 0.77 5.03
vertex -0.08 0.89 5.04
vertex -0.1 0.88 5.23
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex -0.08 0.77 5.03
vertex -0.1 0.88 5.23
vertex -0.1 0.75 5.22
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex -0.1 0.8 4.89
vertex -0.02 0.8 4.9
vertex -0.02 0.93 4.91
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex -0.1 0.8 4.89
vertex -0.02 0.93 4.91
vertex -0.1 0.93 4.9
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex -0.08 0.94 4.74
vertex 0 0.94 4.75
vertex 0 0.81 4.74
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex -0.08 0.94 4.74
vertex 0 0.81 4.74
vertex -0.08 0.81 4.73
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex -0.08 0.81 4.73
vertex 0 0.81 4.74
vertex -0.02 0.8 4.9
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex -0.08 0.81 4.73
vertex -0.02 0.8 4.9
vertex -0.1 0.8 4.89
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex 0 0.94 4.75
vertex -0.08 0.94 4.74
vertex -0.1 0.93 4.9
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex 0 0.94 4.75
vertex -0.1 0.93 4.9
vertex -0.02 0.93 4.91
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -0.08 0.94 4.74
vertex -0.08 0.81 4.73
vertex -0.1 0.8 4.89
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -0.08 0.94 4.74
vertex -0.1 0.8 4.89
vertex -0.1 0.93 4.9
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0 0.81 4.74
vertex 0 0.94 4.75
vertex -0.02 0.93 4.91
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0 0.81 4.74
vertex -0.02 0.93 4.91
vertex -0.02 0.8 4.9
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex 0 0.75 5.23
vertex 0.08 0.75 5.24
vertex 0.08 0.88 5.25
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex 0 0.75 5.23
vertex 0.08 0.88 5.25
vertex -0.01 0.88 5.24
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex 0.02 0.89 5.05
vertex 0.1 0.89 5.06
vertex 0.1 0.77 5.05
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex 0.02 0.89 5.05
vertex 0.1 0.77 5.05
vertex 0.02 0.77 5.04
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex 0.02 0.77 5.04
vertex 0.1 0.77 5.05
vertex 0.08 0.75 5.24
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex 0.02 0.77 5.04
vertex 0.08 0.75 5.24
vertex 0 0.75 5.23
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex 0.1 0.89 5.06
vertex 0.02 0.89 5.05
vertex -0.01 0.88 5.24
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex 0.1 0.89 5.06
vertex -0.01 0.88 5.24
vertex 0.08 0.88 5.25
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 0.02 0.89 5.05
vertex 0.02 0.77 5.04
vertex 0 0.75 5.23
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 0.02 0.89 5.05
vertex 0 0.75 5.23
vertex -0.01 0.88 5.24
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.1 0.77 5.05
vertex 0.1 0.89 5.06
vertex 0.08 0.88 5.25
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.1 0.77 5.05
vertex 0.08 0.88 5.25
vertex 0.08 0.75 5.24
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex 0.08 0.8 4.92
vertex 0.16 0.8 4.93
vertex 0.16 0.93 4.94
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex 0.08 0.8 4.92
vertex 0.16 0.93 4.94
vertex 0.08 0.93 4.93
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex 0.1 0.94 4.76
vertex 0.18 0.94 4.77
vertex 0.18 0.81 4.76
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex 0.1 0.94 4.76
vertex 0.18 0.81 4.76
vertex 0.1 0.81 4.75
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex 0.1 0.81 4.75
vertex 0.18 0.81 4.76
vertex 0.16 0.8 4.93
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex 0.1 0.81 4.75
vertex 0.16 0.8 4.93
vertex 0.08 0.8 4.92
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex 0.18 0.94 4.77
vertex 0.1 0.94 4.76
vertex 0.08 0.93 4.93
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex 0.18 0.94 4.77
vertex 0.08 0.93 4.93
vertex 0.16 0.93 4.94
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 0.1 0.94 4.76
vertex 0.1 0.81 4.75
vertex 0.08 0.8 4.92
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 0.1 0.94 4.76
vertex 0.08 0.8 4.92
vertex 0.08 0.93 4.93
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.18 0.81 4.76
vertex 0.18 0.94 4.77
vertex 0.16 0.93 4.94
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.18 0.81 4.76
vertex 0.16 0.93 4.94
vertex 0.16 0.8 4.93
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex 0.17 0.75 5.25
vertex 0.26 0.75 5.26
vertex 0.26 0.88 5.27
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex 0.17 0.75 5.25
vertex 0.26 0.88 5.27
vertex 0.17 0.88 5.26
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex 0.19 0.89 5.08
vertex 0.28 0.89 5.09
vertex 0.28 0.77 5.08
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex 0.19 0.89 5.08
vertex 0.28 0.77 5.08
vertex 0.2 0.77 5.07
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex 0.2 0.77 5.07
vertex 0.28 0.77 5.08
vertex 0.26 0.75 5.26
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex 0.2 0.77 5.07
vertex 0.26 0.75 5.26
vertex 0.17 0.75 5.25
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex 0.28 0.89 5.09
vertex 0.19 0.89 5.08
vertex 0.17 0.88 5.26
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex 0.28 0.89 5.09
vertex 0.17 0.88 5.26
vertex 0.26 0.88 5.27
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 0.19 0.89 5.08
vertex 0.2 0.77 5.07
vertex 0.17 0.75 5.25
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 0.19 0.89 5.08
vertex 0.17 0.75 5.25
vertex 0.17 0.88 5.26
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.28 0.77 5.08
vertex 0.28 0.89 5.09
vertex 0.26 0.88 5.27
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.28 0.77 5.08
vertex 0.26 0.88 5.27
vertex 0.26 0.75 5.26
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex 0.25 0.8 4.94
vertex 0.34 0.8 4.95
vertex 0.34 0.93 4.96
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex 0.25 0.8 4.94
vertex 0.34 0.93 4.96
vertex 0.25 0.93 4.95
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex 0.27 0.94 4.78
vertex 0.36 0.94 4.79
vertex 0.36 0.81 4.78
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex 0.27 0.94 4.78
vertex 0.36 0.81 4.78
vertex 0.27 0.81 4.77
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex 0.27 0.81 4.77
vertex 0.36 0.81 4.78
vertex 0.34 0.8 4.95
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex 0.27 0.81 4.77
vertex 0.34 0.8 4.95
vertex 0.25 0.8 4.94
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex 0.36 0.94 4.79
vertex 0.27 0.94 4.78
vertex 0.25 0.93 4.95
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex 0.36 0.94 4.79
vertex 0.25 0.93 4.95
vertex 0.34 0.93 4.96
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 0.27 0.94 4.78
vertex 0.27 0.81 4.77
vertex 0.25 0.8 4.94
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 0.27 0.94 4.78
vertex 0.25 0.8 4.94
vertex 0.25 0.93 4.95
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.36 0.81 4.78
vertex 0.36 0.94 4.79
vertex 0.34 0.93 4.96
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.36 0.81 4.78
vertex 0.34 0.93 4.96
vertex 0.34 0.8 4.95
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex 0.35 0.75 5.27
vertex 0.43 0.75 5.28
vertex 0.43 0.88 5.29
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex 0.35 0.75 5.27
vertex 0.43 0.88 5.29
vertex 0.35 0.88 5.28
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex 0.37 0.89 5.1
vertex 0.46 0.89 5.11
vertex 0.46 0.77 5.1
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex 0.37 0.89 5.1
vertex 0.46 0.77 5.1
vertex 0.37 0.77 5.09
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex 0.37 0.77 5.09
vertex 0.46 0.77 5.1
vertex 0.43 0.75 5.28
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex 0.37 0.77 5.09
vertex 0.43 0.75 5.28
vertex 0.35 0.75 5.27
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex 0.46 0.89 5.11
vertex 0.37 0.89 5.1
vertex 0.35 0.88 5.28
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex 0.46 0.89 5.11
vertex 0.35 0.88 5.28
vertex 0.43 0.88 5.29
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 0.37 0.89 5.1
vertex 0.37 0.77 5.09
vertex 0.35 0.75 5.27
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 0.37 0.89 5.1
vertex 0.35 0.75 5.27
vertex 0.35 0.88 5.28
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.46 0.77 5.1
vertex 0.46 0.89 5.11
vertex 0.43 0.88 5.29
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.46 0.77 5.1
vertex 0.43 0.88 5.29
vertex 0.43 0.75 5.28
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex 0.43 0.8 4.96
vertex 0.51 0.8 4.97
vertex 0.51 0.93 4.98
endloop
endfacet
facet normal -0.12 -0.08 0.99
outer loop
vertex 0.43 0.8 4.96
vertex 0.51 0.93 4.98
vertex 0.43 0.93 4.97
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex 0.45 0.94 4.8
vertex 0.53 0.94 4.81
vertex 0.53 0.81 4.8
endloop
endfacet
facet normal 0.12 0.08 -0.99
outer loop
vertex 0.45 0.94 4.8
vertex 0.53 0.81 4.8
vertex 0.45 0.81 4.79
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex 0.45 0.81 4.79
vertex 0.53 0.81 4.8
vertex 0.51 0.8 4.97
endloop
endfacet
facet normal 0.01 -1 -0.08
outer loop
vertex 0.45 0.81 4.79
vertex 0.51 0.8 4.97
vertex 0.43 0.8 4.96
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex 0.53 0.94 4.81
vertex 0.45 0.94 4.8
vertex 0.43 0.93 4.97
endloop
endfacet
facet normal -0.01 1 0.08
outer loop
vertex 0.53 0.94 4.81
vertex 0.43 0.93 4.97
vertex 0.51 0.93 4.98
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 0.45 0.94 4.8
vertex 0.45 0.81 4.79
vertex 0.43 0.8 4.96
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 0.45 0.94 4.8
vertex 0.43 0.8 4.96
vertex 0.43 0.93 4.97
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.53 0.81 4.8
vertex 0.53 0.94 4.81
vertex 0.51 0.93 4.98
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.53 0.81 4.8
vertex 0.51 0.93 4.98
vertex 0.51 0.8 4.97
endloop
endfacet
facet normal -0.19 0.73 0.66
outer loop
vertex -2.5 2.49 7.99
vertex -1.81 2.67 7.99
vertex -1.85 2.8 7.84
endloop
endfacet
facet normal -0.19 0.73 0.66
outer loop
vertex -2.5 2.49 7.99
vertex -1.85 2.8 7.84
vertex -2.54 2.62 7.84
endloop
endfacet
facet normal 0.19 -0.73 -0.66
outer loop
vertex -2.39 2.03 7.31
vertex -1.7 2.21 7.31
vertex -1.66 2.08 7.46
endloop
endfacet
facet normal 0.19 -0.73 -0.66
outer loop
vertex -2.39 2.03 7.31
vertex -1.66 2.08 7.46
vertex -2.35 1.9 7.46
endloop
endfacet
facet normal 0.16 -0.64 0.75
outer loop
vertex -2.35 1.9 7.46
vertex -1.66 2.08 7.46
vertex -1.81 2.67 7.99
endloop
endfacet
facet normal 0.16 -0.64 0.75
outer loop
vertex -2.35 1.9 7.46
vertex -1.81 2.67 7.99
vertex -2.5 2.49 7.99
endloop
endfacet
facet normal -0.16 0.64 -0.75
outer loop
vertex -1.7 2.21 7.31
vertex -2.39 2.03 7.31
vertex -2.54 2.62 7.84
endloop
endfacet
facet normal -0.16 0.64 -0.75
outer loop
vertex -1.7 2.21 7.31
vertex -2.54 2.62 7.84
vertex -1.85 2.8 7.84
endloop
endfacet
facet normal -0.97 -0.25 0
outer loop
vertex -2.39 2.03 7.31
vertex -2.35 1.9 7.46
vertex -2.5 2.49 7.99
endloop
endfacet
facet normal -0.97 -0.25 0
outer loop
vertex -2.39 2.03 7.31
vertex -2.5 2.49 7.99
vertex -2.54 2.62 7.84
endloop
endfacet
facet normal 0.97 0.25 0
outer loop
vertex -1.66 2.08 7.46
vertex -1.7 2.21 7.31
vertex -1.85 2.8 7.84
endloop
endfacet
facet normal 0.97 0.25 0
outer loop
vertex -1.66 2.08 7.46
vertex -1.85 2.8 7.84
vertex -1.81 2.67 7.99
endloop
endfacet
facet normal -0.57 0.78 -0.24
outer loop
vertex -2.48 2.56 7.83
vertex -2.56 2.5 7.81
vertex -2.69 2.56 8.32
endloop
endfacet
facet normal -0.57 0.78 -0.24
outer loop
vertex -2.48 2.56 7.83
vertex -2.69 2.56 8.32
vertex -2.63 2.6 8.33
endloop
endfacet
facet normal -0.92 -0.34 -0.19
outer loop
vertex -2.56 2.5 7.81
vertex -2.53 2.4 7.83
vertex -2.67 2.48 8.33
endloop
endfacet
facet normal -0.92 -0.34 -0.19
outer loop
vertex -2.56 2.5 7.81
vertex -2.67 2.48 8.33
vertex -2.69 2.56 8.32
endloop
endfacet
facet normal -0.01 -0.99 0.16
outer loop
vertex -2.53 2.4 7.83
vertex -2.44 2.41 7.86
vertex -2.59 2.49 8.35
endloop
endfacet
facet normal -0.01 -0.99 0.16
outer loop
vertex -2.53 2.4 7.83
vertex -2.59 2.49 8.35
vertex -2.67 2.48 8.33
endloop
endfacet
facet normal 0.91 -0.27 0.33
outer loop
vertex -2.44 2.41 7.86
vertex -2.41 2.5 7.86
vertex -2.57 2.56 8.35
endloop
endfacet
facet normal 0.91 -0.27 0.33
outer loop
vertex -2.44 2.41 7.86
vertex -2.57 2.56 8.35
vertex -2.59 2.49 8.35
endloop
endfacet
facet normal 0.56 0.83 0.08
outer loop
vertex -2.41 2.5 7.86
vertex -2.48 2.56 7.83
vertex -2.63 2.6 8.33
endloop
endfacet
facet normal 0.56 0.83 0.08
outer loop
vertex -2.41 2.5 7.86
vertex -2.63 2.6 8.33
vertex -2.57 2.56 8.35
endloop
endfacet
facet normal 0.28 -0.13 -0.95
outer loop
vertex -2.48 2.56 7.83
vertex -2.53 2.4 7.83
vertex -2.56 2.5 7.81
endloop
endfacet
facet normal -0.28 0.13 0.95
outer loop
vertex -2.63 2.6 8.33
vertex -2.69 2.56 8.32
vertex -2.67 2.48 8.33
endloop
endfacet
facet normal 0.28 -0.13 -0.95
outer loop
vertex -2.48 2.56 7.83
vertex -2.44 2.41 7.86
vertex -2.53 2.4 7.83
endloop
endfacet
facet normal -0.28 0.13 0.95
outer loop
vertex -2.63 2.6 8.33
vertex -2.67 2.48 8.33
vertex -2.59 2.49 8.35
endloop
endfacet
facet normal 0.28 -0.13 -0.95
outer loop
vertex -2.48 2.56 7.83
vertex -2.41 2.5 7.86
vertex -2.44 2.41 7.86
endloop
endfacet
facet normal -0.28 0.13 0.95
outer loop
vertex -2.63 2.6 8.33
vertex -2.59 2.49 8.35
vertex -2.57 2.56 8.35
endloop
endfacet
facet normal -0.22 0.9 -0.38
outer loop
vertex -2.61 2.6 8.34
vertex -2.66 2.57 8.28
vertex -2.78 2.59 8.41
endloop
endfacet
facet normal -0.22 0.9 -0.38
outer loop
vertex -2.61 2.6 8.34
vertex -2.78 2.59 8.41
vertex -2.76 2.61 8.43
endloop
endfacet
facet normal -0.73 -0.1 -0.68
outer loop
vertex -2.66 2.57 8.28
vertex -2.66 2.49 8.3
vertex -2.78 2.56 8.42
endloop
endfacet
facet normal -0.73 -0.1 -0.68
outer loop
vertex -2.66 2.57 8.28
vertex -2.78 2.56 8.42
vertex -2.78 2.59 8.41
endloop
endfacet
facet normal -0.42 -0.9 0.1
outer loop
vertex -2.66 2.49 8.3
vertex -2.62 2.48 8.37
vertex -2.76 2.55 8.45
endloop
endfacet
facet normal -0.42 -0.9 0.1
outer loop
vertex -2.66 2.49 8.3
vertex -2.76 2.55 8.45
vertex -2.78 2.56 8.42
endloop
endfacet
facet normal 0.27 -0.4 0.88
outer loop
vertex -2.62 2.48 8.37
vertex -2.59 2.55 8.39
vertex -2.75 2.58 8.46
endloop
endfacet
facet normal 0.27 -0.4 0.88
outer loop
vertex -2.62 2.48 8.37
vertex -2.75 2.58 8.46
vertex -2.76 2.55 8.45
endloop
endfacet
facet normal 0.39 0.71 0.58
outer loop
vertex -2.59 2.55 8.39
vertex -2.61 2.6 8.34
vertex -2.76 2.61 8.43
endloop
endfacet
facet normal 0.39 0.71 0.58
outer loop
vertex -2.59 2.55 8.39
vertex -2.76 2.61 8.43
vertex -2.75 2.58 8.46
endloop
endfacet
facet normal 0.8 -0.24 -0.56
outer loop
vertex -2.61 2.6 8.34
vertex -2.66 2.49 8.3
vertex -2.66 2.57 8.28
endloop
endfacet
facet normal -0.8 0.24 0.56
outer loop
vertex -2.76 2.61 8.43
vertex -2.78 2.59 8.41
vertex -2.78 2.56 8.42
endloop
endfacet
facet normal 0.8 -0.24 -0.56
outer loop
vertex -2.61 2.6 8.34
vertex -2.62 2.48 8.37
vertex -2.66 2.49 8.3
endloop
endfacet
facet normal -0.8 0.24 0.56
outer loop
vertex -2.76 2.61 8.43
vertex -2.78 2.56 8.42
vertex -2.76 2.55 8.45
endloop
endfacet
facet normal 0.8 -0.24 -0.56
outer loop
vertex -2.61 2.6 8.34
vertex -2.59 2.55 8.39
vertex -2.62 2.48 8.37
endloop
endfacet
facet normal -0.8 0.24 0.56
outer loop
vertex -2.76 2.61 8.43
vertex -2.76 2.55 8.45
vertex -2.75 2.58 8.46
endloop
endfacet
facet normal -0.58 0.76 -0.29
outer loop
vertex -2.37 2.66 7.88
vertex -2.45 2.6 7.88
vertex -2.53 2.78 8.55
endloop
endfacet
facet normal -0.58 0.76 -0.29
outer loop
vertex -2.37 2.66 7.88
vertex -2.53 2.78 8.55
vertex -2.47 2.83 8.54
endloop
endfacet
facet normal -0.94 -0.33 -0.02
outer loop
vertex -2.45 2.6 7.88
vertex -2.42 2.51 7.91
vertex -2.51 2.71 8.57
endloop
endfacet
facet normal -0.94 -0.33 -0.02
outer loop
vertex -2.45 2.6 7.88
vertex -2.51 2.71 8.57
vertex -2.53 2.78 8.55
endloop
endfacet
facet normal 0 -0.95 0.3
outer loop
vertex -2.42 2.51 7.91
vertex -2.32 2.51 7.93
vertex -2.43 2.72 8.58
endloop
endfacet
facet normal 0 -0.95 0.3
outer loop
vertex -2.42 2.51 7.91
vertex -2.43 2.72 8.58
vertex -2.51 2.71 8.57
endloop
endfacet
facet normal 0.94 -0.25 0.24
outer loop
vertex -2.32 2.51 7.93
vertex -2.29 2.6 7.9
vertex -2.41 2.79 8.56
endloop
endfacet
facet normal 0.94 -0.25 0.24
outer loop
vertex -2.32 2.51 7.93
vertex -2.41 2.79 8.56
vertex -2.43 2.72 8.58
endloop
endfacet
facet normal 0.58 0.81 -0.13
outer loop
vertex -2.29 2.6 7.9
vertex -2.37 2.66 7.88
vertex -2.47 2.83 8.54
endloop
endfacet
facet normal 0.58 0.81 -0.13
outer loop
vertex -2.29 2.6 7.9
vertex -2.47 2.83 8.54
vertex -2.41 2.79 8.56
endloop
endfacet
facet normal 0.14 -0.28 -0.95
outer loop
vertex -2.37 2.66 7.88
vertex -2.42 2.51 7.91
vertex -2.45 2.6 7.88
endloop
endfacet
facet normal -0.14 0.28 0.95
outer loop
vertex -2.47 2.83 8.54
vertex -2.53 2.78 8.55
vertex -2.51 2.71 8.57
endloop
endfacet
facet normal 0.14 -0.28 -0.95
outer loop
vertex -2.37 2.66 7.88
vertex -2.32 2.51 7.93
vertex -2.42 2.51 7.91
endloop
endfacet
facet normal -0.14 0.28 0.95
outer loop
vertex -2.47 2.83 8.54
vertex -2.51 2.71 8.57
vertex -2.43 2.72 8.58
endloop
endfacet
facet normal 0.14 -0.28 -0.95
outer loop
vertex -2.37 2.66 7.88
vertex -2.29 2.6 7.9
vertex -2.32 2.51 7.93
endloop
endfacet
facet normal -0.14 0.28 0.95
outer loop
vertex -2.47 2.83 8.54
vertex -2.43 2.72 8.58
vertex -2.41 2.79 8.56
endloop
endfacet
facet normal 0.45 0.85 -0.27
outer loop
vertex -2.41 2.8 8.56
vertex -2.48 2.82 8.52
vertex -2.57 2.96 8.8
endloop
endfacet
facet normal 0.45 0.85 -0.27
outer loop
vertex -2.41 2.8 8.56
vertex -2.57 2.96 8.8
vertex -2.54 2.95 8.82
endloop
endfacet
facet normal -0.66 0.57 -0.49
outer loop
vertex -2.48 2.82 8.52
vertex -2.53 2.77 8.54
vertex -2.59 2.94 8.81
endloop
endfacet
facet normal -0.66 0.57 -0.49
outer loop
vertex -2.48 2.82 8.52
vertex -2.59 2.94 8.81
vertex -2.57 2.96 8.8
endloop
endfacet
facet normal -0.9 -0.43 0.08
outer loop
vertex -2.53 2.77 8.54
vertex -2.5 2.71 8.58
vertex -2.58 2.91 8.83
endloop
endfacet
facet normal -0.9 -0.43 0.08
outer loop
vertex -2.53 2.77 8.54
vertex -2.58 2.91 8.83
vertex -2.59 2.94 8.81
endloop
endfacet
facet normal 0.07 -0.76 0.64
outer loop
vertex -2.5 2.71 8.58
vertex -2.43 2.73 8.6
vertex -2.54 2.92 8.83
endloop
endfacet
facet normal 0.07 -0.76 0.64
outer loop
vertex -2.5 2.71 8.58
vertex -2.54 2.92 8.83
vertex -2.58 2.91 8.83
endloop
endfacet
facet normal 0.9 0.02 0.43
outer loop
vertex -2.43 2.73 8.6
vertex -2.41 2.8 8.56
vertex -2.54 2.95 8.82
endloop
endfacet
facet normal 0.9 0.02 0.43
outer loop
vertex -2.43 2.73 8.6
vertex -2.54 2.95 8.82
vertex -2.54 2.92 8.83
endloop
endfacet
facet normal 0.29 -0.52 -0.8
outer loop
vertex -2.41 2.8 8.56
vertex -2.53 2.77 8.54
vertex -2.48 2.82 8.52
endloop
endfacet
facet normal -0.29 0.52 0.8
outer loop
vertex -2.54 2.95 8.82
vertex -2.57 2.96 8.8
vertex -2.59 2.94 8.81
endloop
endfacet
facet normal 0.29 -0.52 -0.8
outer loop
vertex -2.41 2.8 8.56
vertex -2.5 2.71 8.58
vertex -2.53 2.77 8.54
endloop
endfacet
facet normal -0.29 0.52 0.8
outer loop
vertex -2.54 2.95 8.82
vertex -2.59 2.94 8.81
vertex -2.58 2.91 8.83
endloop
endfacet
facet normal 0.29 -0.52 -0.8
outer loop
vertex -2.41 2.8 8.56
vertex -2.43 2.73 8.6
vertex -2.5 2.71 8.58
endloop
endfacet
facet normal -0.29 0.52 0.8
outer loop
vertex -2.54 2.95 8.82
vertex -2.58 2.91 8.83
vertex -2.54 2.92 8.83
endloop
endfacet
facet normal -0.59 0.76 -0.28
outer loop
vertex -2.17 2.72 7.89
vertex -2.26 2.66 7.9
vertex -2.3 2.89 8.62
endloop
endfacet
facet normal -0.59 0.76 -0.28
outer loop
vertex -2.17 2.72 7.89
vertex -2.3 2.89 8.62
vertex -2.23 2.94 8.61
endloop
endfacet
facet normal -0.95 -0.31 0.04
outer loop
vertex -2.26 2.66 7.9
vertex -2.22 2.57 7.93
vertex -2.27 2.82 8.65
endloop
endfacet
facet normal -0.95 -0.31 0.04
outer loop
vertex -2.26 2.66 7.9
vertex -2.27 2.82 8.65
vertex -2.3 2.89 8.62
endloop
endfacet
facet normal 0 -0.94 0.33
outer loop
vertex -2.22 2.57 7.93
vertex -2.12 2.58 7.94
vertex -2.19 2.82 8.65
endloop
endfacet
facet normal 0 -0.94 0.33
outer loop
vertex -2.22 2.57 7.93
vertex -2.19 2.82 8.65
vertex -2.27 2.82 8.65
endloop
endfacet
facet normal 0.95 -0.26 0.19
outer loop
vertex -2.12 2.58 7.94
vertex -2.09 2.67 7.91
vertex -2.17 2.9 8.63
endloop
endfacet
facet normal 0.95 -0.26 0.19
outer loop
vertex -2.12 2.58 7.94
vertex -2.17 2.9 8.63
vertex -2.19 2.82 8.65
endloop
endfacet
facet normal 0.58 0.79 -0.19
outer loop
vertex -2.09 2.67 7.91
vertex -2.17 2.72 7.89
vertex -2.23 2.94 8.61
endloop
endfacet
facet normal 0.58 0.79 -0.19
outer loop
vertex -2.09 2.67 7.91
vertex -2.23 2.94 8.61
vertex -2.17 2.9 8.63
endloop
endfacet
facet normal 0.08 -0.31 -0.95
outer loop
vertex -2.17 2.72 7.89
vertex -2.22 2.57 7.93
vertex -2.26 2.66 7.9
endloop
endfacet
facet normal -0.08 0.31 0.95
outer loop
vertex -2.23 2.94 8.61
vertex -2.3 2.89 8.62
vertex -2.27 2.82 8.65
endloop
endfacet
facet normal 0.08 -0.31 -0.95
outer loop
vertex -2.17 2.72 7.89
vertex -2.12 2.58 7.94
vertex -2.22 2.57 7.93
endloop
endfacet
facet normal -0.08 0.31 0.95
outer loop
vertex -2.23 2.94 8.61
vertex -2.27 2.82 8.65
vertex -2.19 2.82 8.65
endloop
endfacet
facet normal 0.08 -0.31 -0.95
outer loop
vertex -2.17 2.72 7.89
vertex -2.09 2.67 7.91
vertex -2.12 2.58 7.94
endloop
endfacet
facet normal -0.08 0.31 0.95
outer loop
vertex -2.23 2.94 8.61
vertex -2.19 2.82 8.65
vertex -2.17 2.9 8.63
endloop
endfacet
facet normal 0.65 0.71 -0.26
outer loop
vertex -2.17 2.89 8.63
vertex -2.23 2.93 8.6
vertex -2.28 3.11 8.93
endloop
endfacet
facet normal 0.65 0.71 -0.26
outer loop
vertex -2.17 2.89 8.63
vertex -2.28 3.11 8.93
vertex -2.26 3.09 8.95
endloop
endfacet
facet normal -0.5 0.73 -0.47
outer loop
vertex -2.23 2.93 8.6
vertex -2.29 2.89 8.61
vertex -2.31 3.09 8.94
endloop
endfacet
facet normal -0.5 0.73 -0.47
outer loop
vertex -2.23 2.93 8.6
vertex -2.31 3.09 8.94
vertex -2.28 3.11 8.93
endloop
endfacet
facet normal -0.98 -0.2 0.07
outer loop
vertex -2.29 2.89 8.61
vertex -2.28 2.83 8.65
vertex -2.31 3.06 8.96
endloop
endfacet
facet normal -0.98 -0.2 0.07
outer loop
vertex -2.29 2.89 8.61
vertex -2.31 3.06 8.96
vertex -2.31 3.09 8.94
endloop
endfacet
facet normal -0.12 -0.79 0.6
outer loop
vertex -2.28 2.83 8.65
vertex -2.2 2.83 8.67
vertex -2.27 3.06 8.96
endloop
endfacet
facet normal -0.12 -0.79 0.6
outer loop
vertex -2.28 2.83 8.65
vertex -2.27 3.06 8.96
vertex -2.31 3.06 8.96
endloop
endfacet
facet normal 0.89 -0.23 0.4
outer loop
vertex -2.2 2.83 8.67
vertex -2.17 2.89 8.63
vertex -2.26 3.09 8.95
endloop
endfacet
facet normal 0.89 -0.23 0.4
outer loop
vertex -2.2 2.83 8.67
vertex -2.26 3.09 8.95
vertex -2.27 3.06 8.96
endloop
endfacet
facet normal 0.14 -0.55 -0.83
outer loop
vertex -2.17 2.89 8.63
vertex -2.29 2.89 8.61
vertex -2.23 2.93 8.6
endloop
endfacet
facet normal -0.14 0.55 0.83
outer loop
vertex -2.26 3.09 8.95
vertex -2.28 3.11 8.93
vertex -2.31 3.09 8.94
endloop
endfacet
facet normal 0.14 -0.55 -0.83
outer loop
vertex -2.17 2.89 8.63
vertex -2.28 2.83 8.65
vertex -2.29 2.89 8.61
endloop
endfacet
facet normal -0.14 0.55 0.83
outer loop
vertex -2.26 3.09 8.95
vertex -2.31 3.09 8.94
vertex -2.31 3.06 8.96
endloop
endfacet
facet normal 0.14 -0.55 -0.83
outer loop
vertex -2.17 2.89 8.63
vertex -2.2 2.83 8.67
vertex -2.28 2.83 8.65
endloop
endfacet
facet normal -0.14 0.55 0.83
outer loop
vertex -2.26 3.09 8.95
vertex -2.31 3.06 8.96
vertex -2.27 3.06 8.96
endloop
endfacet
facet normal -0.59 0.77 -0.24
outer loop
vertex -1.97 2.76 7.87
vertex -2.05 2.7 7.89
vertex -2.05 2.91 8.55
endloop
endfacet
facet normal -0.59 0.77 -0.24
outer loop
vertex -1.97 2.76 7.87
vertex -2.05 2.91 8.55
vertex -1.98 2.96 8.54
endloop
endfacet
facet normal -0.95 -0.29 0.1
outer loop
vertex -2.05 2.7 7.89
vertex -2.02 2.61 7.92
vertex -2.02 2.84 8.58
endloop
endfacet
facet normal -0.95 -0.29 0.1
outer loop
vertex -2.05 2.7 7.89
vertex -2.02 2.84 8.58
vertex -2.05 2.91 8.55
endloop
endfacet
facet normal 0 -0.94 0.33
outer loop
vertex -2.02 2.61 7.92
vertex -1.92 2.61 7.92
vertex -1.94 2.84 8.58
endloop
endfacet
facet normal 0 -0.94 0.33
outer loop
vertex -2.02 2.61 7.92
vertex -1.94 2.84 8.58
vertex -2.02 2.84 8.58
endloop
endfacet
facet normal 0.95 -0.28 0.14
outer loop
vertex -1.92 2.61 7.92
vertex -1.89 2.7 7.89
vertex -1.92 2.91 8.56
endloop
endfacet
facet normal 0.95 -0.28 0.14
outer loop
vertex -1.92 2.61 7.92
vertex -1.92 2.91 8.56
vertex -1.94 2.84 8.58
endloop
endfacet
facet normal 0.59 0.78 -0.22
outer loop
vertex -1.89 2.7 7.89
vertex -1.97 2.76 7.87
vertex -1.98 2.96 8.54
endloop
endfacet
facet normal 0.59 0.78 -0.22
outer loop
vertex -1.89 2.7 7.89
vertex -1.98 2.96 8.54
vertex -1.92 2.91 8.56
endloop
endfacet
facet normal 0.02 -0.31 -0.95
outer loop
vertex -1.97 2.76 7.87
vertex -2.02 2.61 7.92
vertex -2.05 2.7 7.89
endloop
endfacet
facet normal -0.02 0.31 0.95
outer loop
vertex -1.98 2.96 8.54
vertex -2.05 2.91 8.55
vertex -2.02 2.84 8.58
endloop
endfacet
facet normal 0.02 -0.31 -0.95
outer loop
vertex -1.97 2.76 7.87
vertex -1.92 2.61 7.92
vertex -2.02 2.61 7.92
endloop
endfacet
facet normal -0.02 0.31 0.95
outer loop
vertex -1.98 2.96 8.54
vertex -2.02 2.84 8.58
vertex -1.94 2.84 8.58
endloop
endfacet
facet normal 0.02 -0.31 -0.95
outer loop
vertex -1.97 2.76 7.87
vertex -1.89 2.7 7.89
vertex -1.92 2.61 7.92
endloop
endfacet
facet normal -0.02 0.31 0.95
outer loop
vertex -1.98 2.96 8.54
vertex -1.94 2.84 8.58
vertex -1.92 2.91 8.56
endloop
endfacet
facet normal 0.78 0.57 -0.27
outer loop
vertex -1.92 2.9 8.56
vertex -1.97 2.94 8.52
vertex -1.98 3.1 8.8
endloop
endfacet
facet normal 0.78 0.57 -0.27
outer loop
vertex -1.92 2.9 8.56
vertex -1.98 3.1 8.8
vertex -1.96 3.08 8.82
endloop
endfacet
facet normal -0.35 0.8 -0.48
outer loop
vertex -1.97 2.94 8.52
vertex -2.04 2.92 8.54
vertex -2.02 3.09 8.81
endloop
endfacet
facet normal -0.35 0.8 -0.48
outer loop
vertex -1.97 2.94 8.52
vertex -2.02 3.09 8.81
vertex -1.98 3.1 8.8
endloop
endfacet
facet normal -1 0.01 0.08
outer loop
vertex -2.04 2.92 8.54
vertex -2.04 2.86 8.58
vertex -2.01 3.07 8.83
endloop
endfacet
facet normal -1 0.01 0.08
outer loop
vertex -2.04 2.92 8.54
vertex -2.01 3.07 8.83
vertex -2.02 3.09 8.81
endloop
endfacet
facet normal -0.27 -0.72 0.64
outer loop
vertex -2.04 2.86 8.58
vertex -1.96 2.84 8.6
vertex -1.98 3.06 8.83
endloop
endfacet
facet normal -0.27 -0.72 0.64
outer loop
vertex -2.04 2.86 8.58
vertex -1.98 3.06 8.83
vertex -2.01 3.07 8.83
endloop
endfacet
facet normal 0.82 -0.38 0.42
outer loop
vertex -1.96 2.84 8.6
vertex -1.92 2.9 8.56
vertex -1.96 3.08 8.82
endloop
endfacet
facet normal 0.82 -0.38 0.42
outer loop
vertex -1.96 2.84 8.6
vertex -1.96 3.08 8.82
vertex -1.98 3.06 8.83
endloop
endfacet
facet normal 0.03 -0.59 -0.81
outer loop
vertex -1.92 2.9 8.56
vertex -2.04 2.92 8.54
vertex -1.97 2.94 8.52
endloop
endfacet
facet normal -0.03 0.59 0.81
outer loop
vertex -1.96 3.08 8.82
vertex -1.98 3.1 8.8
vertex -2.02 3.09 8.81
endloop
endfacet
facet normal 0.03 -0.59 -0.81
outer loop
vertex -1.92 2.9 8.56
vertex -2.04 2.86 8.58
vertex -2.04 2.92 8.54
endloop
endfacet
facet normal -0.03 0.59 0.81
outer loop
vertex -1.96 3.08 8.82
vertex -2.02 3.09 8.81
vertex -2.01 3.07 8.83
endloop
endfacet
facet normal 0.03 -0.59 -0.81
outer loop
vertex -1.92 2.9 8.56
vertex -1.96 2.84 8.6
vertex -2.04 2.86 8.58
endloop
endfacet
facet normal -0.03 0.59 0.81
outer loop
vertex -1.96 3.08 8.82
vertex -2.01 3.07 8.83
vertex -1.98 3.06 8.83
endloop
endfacet
facet normal -0.58 0.78 -0.22
outer loop
vertex -1.82 2.71 7.79
vertex -1.9 2.66 7.82
vertex -1.83 2.86 8.37
endloop
endfacet
facet normal -0.58 0.78 -0.22
outer loop
vertex -1.82 2.71 7.79
vertex -1.83 2.86 8.37
vertex -1.76 2.9 8.35
endloop
endfacet
facet normal -0.94 -0.25 0.22
outer loop
vertex -1.9 2.66 7.82
vertex -1.87 2.57 7.85
vertex -1.8 2.79 8.4
endloop
endfacet
facet normal -0.94 -0.25 0.22
outer loop
vertex -1.9 2.66 7.82
vertex -1.8 2.79 8.4
vertex -1.83 2.86 8.37
endloop
endfacet
facet normal 0 -0.92 0.39
outer loop
vertex -1.87 2.57 7.85
vertex -1.77 2.56 7.85
vertex -1.73 2.79 8.39
endloop
endfacet
facet normal 0 -0.92 0.39
outer loop
vertex -1.87 2.57 7.85
vertex -1.73 2.79 8.39
vertex -1.8 2.79 8.4
endloop
endfacet
facet normal 0.95 -0.31 0.06
outer loop
vertex -1.77 2.56 7.85
vertex -1.74 2.65 7.81
vertex -1.7 2.86 8.36
endloop
endfacet
facet normal 0.95 -0.31 0.06
outer loop
vertex -1.77 2.56 7.85
vertex -1.7 2.86 8.36
vertex -1.73 2.79 8.39
endloop
endfacet
facet normal 0.59 0.74 -0.32
outer loop
vertex -1.74 2.65 7.81
vertex -1.82 2.71 7.79
vertex -1.76 2.9 8.35
endloop
endfacet
facet normal 0.59 0.74 -0.32
outer loop
vertex -1.74 2.65 7.81
vertex -1.76 2.9 8.35
vertex -1.7 2.86 8.36
endloop
endfacet
facet normal -0.09 -0.36 -0.93
outer loop
vertex -1.82 2.71 7.79
vertex -1.87 2.57 7.85
vertex -1.9 2.66 7.82
endloop
endfacet
facet normal 0.09 0.36 0.93
outer loop
vertex -1.76 2.9 8.35
vertex -1.83 2.86 8.37
vertex -1.8 2.79 8.4
endloop
endfacet
facet normal -0.09 -0.36 -0.93
outer loop
vertex -1.82 2.71 7.79
vertex -1.77 2.56 7.85
vertex -1.87 2.57 7.85
endloop
endfacet
facet normal 0.09 0.36 0.93
outer loop
vertex -1.76 2.9 8.35
vertex -1.8 2.79 8.4
vertex -1.73 2.79 8.39
endloop
endfacet
facet normal -0.09 -0.36 -0.93
outer loop
vertex -1.82 2.71 7.79
vertex -1.74 2.65 7.81
vertex -1.77 2.56 7.85
endloop
endfacet
facet normal 0.09 0.36 0.93
outer loop
vertex -1.76 2.9 8.35
vertex -1.73 2.79 8.39
vertex -1.7 2.86 8.36
endloop
endfacet
facet normal 0.9 0.18 -0.39
outer loop
vertex -1.7 2.82 8.38
vertex -1.73 2.87 8.32
vertex -1.69 3.04 8.5
endloop
endfacet
facet normal 0.9 0.18 -0.39
outer loop
vertex -1.7 2.82 8.38
vertex -1.69 3.04 8.5
vertex -1.68 3.02 8.52
endloop
endfacet
facet normal -0.09 0.73 -0.68
outer loop
vertex -1.73 2.87 8.32
vertex -1.81 2.88 8.34
vertex -1.72 3.05 8.51
endloop
endfacet
facet normal -0.09 0.73 -0.68
outer loop
vertex -1.73 2.87 8.32
vertex -1.72 3.05 8.51
vertex -1.69 3.04 8.5
endloop
endfacet
facet normal -0.92 0.39 0.07
outer loop
vertex -1.81 2.88 8.34
vertex -1.82 2.84 8.41
vertex -1.73 3.03 8.54
endloop
endfacet
facet normal -0.92 0.39 0.07
outer loop
vertex -1.81 2.88 8.34
vertex -1.73 3.03 8.54
vertex -1.72 3.05 8.51
endloop
endfacet
facet normal -0.43 -0.35 0.83
outer loop
vertex -1.82 2.84 8.41
vertex -1.76 2.8 8.43
vertex -1.7 3.01 8.54
endloop
endfacet
facet normal -0.43 -0.35 0.83
outer loop
vertex -1.82 2.84 8.41
vertex -1.7 3.01 8.54
vertex -1.73 3.03 8.54
endloop
endfacet
facet normal 0.69 -0.48 0.54
outer loop
vertex -1.76 2.8 8.43
vertex -1.7 2.82 8.38
vertex -1.68 3.02 8.52
endloop
endfacet
facet normal 0.69 -0.48 0.54
outer loop
vertex -1.76 2.8 8.43
vertex -1.68 3.02 8.52
vertex -1.7 3.01 8.54
endloop
endfacet
facet normal -0.24 -0.76 -0.6
outer loop
vertex -1.7 2.82 8.38
vertex -1.81 2.88 8.34
vertex -1.73 2.87 8.32
endloop
endfacet
facet normal 0.24 0.76 0.6
outer loop
vertex -1.68 3.02 8.52
vertex -1.69 3.04 8.5
vertex -1.72 3.05 8.51
endloop
endfacet
facet normal -0.24 -0.76 -0.6
outer loop
vertex -1.7 2.82 8.38
vertex -1.82 2.84 8.41
vertex -1.81 2.88 8.34
endloop
endfacet
facet normal 0.24 0.76 0.6
outer loop
vertex -1.68 3.02 8.52
vertex -1.72 3.05 8.51
vertex -1.73 3.03 8.54
endloop
endfacet
facet normal -0.24 -0.76 -0.6
outer loop
vertex -1.7 2.82 8.38
vertex -1.76 2.8 8.43
vertex -1.82 2.84 8.41
endloop
endfacet
facet normal 0.24 0.76 0.6
outer loop
vertex -1.68 3.02 8.52
vertex -1.73 3.03 8.54
vertex -1.7 3.01 8.54
endloop
endfacet
facet normal 0.19 0.73 0.66
outer loop
vertex 1.81 2.67 7.99
vertex 2.5 2.49 7.99
vertex 2.54 2.62 7.84
endloop
endfacet
facet normal 0.19 0.73 0.66
outer loop
vertex 1.81 2.67 7.99
vertex 2.54 2.62 7.84
vertex 1.85 2.8 7.84
endloop
endfacet
facet normal -0.19 -0.73 -0.66
outer loop
vertex 1.7 2.21 7.31
vertex 2.39 2.03 7.31
vertex 2.35 1.9 7.46
endloop
endfacet
facet normal -0.19 -0.73 -0.66
outer loop
vertex 1.7 2.21 7.31
vertex 2.35 1.9 7.46
vertex 1.66 2.08 7.46
endloop
endfacet
facet normal -0.16 -0.64 0.75
outer loop
vertex 1.66 2.08 7.46
vertex 2.35 1.9 7.46
vertex 2.5 2.49 7.99
endloop
endfacet
facet normal -0.16 -0.64 0.75
outer loop
vertex 1.66 2.08 7.46
vertex 2.5 2.49 7.99
vertex 1.81 2.67 7.99
endloop
endfacet
facet normal 0.16 0.64 -0.75
outer loop
vertex 2.39 2.03 7.31
vertex 1.7 2.21 7.31
vertex 1.85 2.8 7.84
endloop
endfacet
facet normal 0.16 0.64 -0.75
outer loop
vertex 2.39 2.03 7.31
vertex 1.85 2.8 7.84
vertex 2.54 2.62 7.84
endloop
endfacet
facet normal -0.97 0.25 0
outer loop
vertex 1.7 2.21 7.31
vertex 1.66 2.08 7.46
vertex 1.81 2.67 7.99
endloop
endfacet
facet normal -0.97 0.25 0
outer loop
vertex 1.7 2.21 7.31
vertex 1.81 2.67 7.99
vertex 1.85 2.8 7.84
endloop
endfacet
facet normal 0.97 -0.25 0
outer loop
vertex 2.35 1.9 7.46
vertex 2.39 2.03 7.31
vertex 2.54 2.62 7.84
endloop
endfacet
facet normal 0.97 -0.25 0
outer loop
vertex 2.35 1.9 7.46
vertex 2.54 2.62 7.84
vertex 2.5 2.49 7.99
endloop
endfacet
facet normal -0.58 0.76 -0.28
outer loop
vertex 1.82 2.72 7.82
vertex 1.74 2.66 7.82
vertex 1.66 2.79 8.32
endloop
endfacet
facet normal -0.58 0.76 -0.28
outer loop
vertex 1.82 2.72 7.82
vertex 1.66 2.79 8.32
vertex 1.73 2.83 8.32
endloop
endfacet
facet normal -0.94 -0.33 -0.06
outer loop
vertex 1.74 2.66 7.82
vertex 1.77 2.57 7.85
vertex 1.69 2.72 8.34
endloop
endfacet
facet normal -0.94 -0.33 -0.06
outer loop
vertex 1.74 2.66 7.82
vertex 1.69 2.72 8.34
vertex 1.66 2.79 8.32
endloop
endfacet
facet normal -0.01 -0.96 0.27
outer loop
vertex 1.77 2.57 7.85
vertex 1.87 2.58 7.86
vertex 1.77 2.72 8.36
endloop
endfacet
facet normal -0.01 -0.96 0.27
outer loop
vertex 1.77 2.57 7.85
vertex 1.77 2.72 8.36
vertex 1.69 2.72 8.34
endloop
endfacet
facet normal 0.93 -0.25 0.27
outer loop
vertex 1.87 2.58 7.86
vertex 1.9 2.67 7.85
vertex 1.79 2.79 8.34
endloop
endfacet
facet normal 0.93 -0.25 0.27
outer loop
vertex 1.87 2.58 7.86
vertex 1.79 2.79 8.34
vertex 1.77 2.72 8.36
endloop
endfacet
facet normal 0.57 0.82 -0.07
outer loop
vertex 1.9 2.67 7.85
vertex 1.82 2.72 7.82
vertex 1.73 2.83 8.32
endloop
endfacet
facet normal 0.57 0.82 -0.07
outer loop
vertex 1.9 2.67 7.85
vertex 1.73 2.83 8.32
vertex 1.79 2.79 8.34
endloop
endfacet
facet normal 0.18 -0.24 -0.95
outer loop
vertex 1.82 2.72 7.82
vertex 1.77 2.57 7.85
vertex 1.74 2.66 7.82
endloop
endfacet
facet normal -0.18 0.24 0.95
outer loop
vertex 1.73 2.83 8.32
vertex 1.66 2.79 8.32
vertex 1.69 2.72 8.34
endloop
endfacet
facet normal 0.18 -0.24 -0.95
outer loop
vertex 1.82 2.72 7.82
vertex 1.87 2.58 7.86
vertex 1.77 2.57 7.85
endloop
endfacet
facet normal -0.18 0.24 0.95
outer loop
vertex 1.73 2.83 8.32
vertex 1.69 2.72 8.34
vertex 1.77 2.72 8.36
endloop
endfacet
facet normal 0.18 -0.24 -0.95
outer loop
vertex 1.82 2.72 7.82
vertex 1.9 2.67 7.85
vertex 1.87 2.58 7.86
endloop
endfacet
facet normal -0.18 0.24 0.95
outer loop
vertex 1.73 2.83 8.32
vertex 1.77 2.72 8.36
vertex 1.79 2.79 8.34
endloop
endfacet
facet normal 0.23 0.89 -0.38
outer loop
vertex 1.77 2.82 8.34
vertex 1.72 2.81 8.28
vertex 1.62 2.89 8.41
endloop
endfacet
facet normal 0.23 0.89 -0.38
outer loop
vertex 1.77 2.82 8.34
vertex 1.62 2.89 8.41
vertex 1.65 2.89 8.43
endloop
endfacet
facet normal -0.69 0.26 -0.68
outer loop
vertex 1.72 2.81 8.28
vertex 1.67 2.75 8.3
vertex 1.6 2.86 8.42
endloop
endfacet
facet normal -0.69 0.26 -0.68
outer loop
vertex 1.72 2.81 8.28
vertex 1.6 2.86 8.42
vertex 1.62 2.89 8.41
endloop
endfacet
facet normal -0.8 -0.59 0.1
outer loop
vertex 1.67 2.75 8.3
vertex 1.7 2.72 8.37
vertex 1.62 2.85 8.45
endloop
endfacet
facet normal -0.8 -0.59 0.1
outer loop
vertex 1.67 2.75 8.3
vertex 1.62 2.85 8.45
vertex 1.6 2.86 8.42
endloop
endfacet
facet normal 0.05 -0.48 0.88
outer loop
vertex 1.7 2.72 8.37
vertex 1.77 2.76 8.39
vertex 1.64 2.87 8.46
endloop
endfacet
facet normal 0.05 -0.48 0.88
outer loop
vertex 1.7 2.72 8.37
vertex 1.64 2.87 8.46
vertex 1.62 2.85 8.45
endloop
endfacet
facet normal 0.69 0.44 0.58
outer loop
vertex 1.77 2.76 8.39
vertex 1.77 2.82 8.34
vertex 1.65 2.89 8.43
endloop
endfacet
facet normal 0.69 0.44 0.58
outer loop
vertex 1.77 2.76 8.39
vertex 1.65 2.89 8.43
vertex 1.64 2.87 8.46
endloop
endfacet
facet normal 0.59 -0.59 -0.56
outer loop
vertex 1.77 2.82 8.34
vertex 1.67 2.75 8.3
vertex 1.72 2.81 8.28
endloop
endfacet
facet normal -0.59 0.59 0.56
outer loop
vertex 1.65 2.89 8.43
vertex 1.62 2.89 8.41
vertex 1.6 2.86 8.42
endloop
endfacet
facet normal 0.59 -0.59 -0.56
outer loop
vertex 1.77 2.82 8.34
vertex 1.7 2.72 8.37
vertex 1.67 2.75 8.3
endloop
endfacet
facet normal -0.59 0.59 0.56
outer loop
vertex 1.65 2.89 8.43
vertex 1.6 2.86 8.42
vertex 1.62 2.85 8.45
endloop
endfacet
facet normal 0.59 -0.59 -0.56
outer loop
vertex 1.77 2.82 8.34
vertex 1.77 2.76 8.39
vertex 1.7 2.72 8.37
endloop
endfacet
facet normal -0.59 0.59 0.56
outer loop
vertex 1.65 2.89 8.43
vertex 1.62 2.85 8.45
vertex 1.64 2.87 8.46
endloop
endfacet
facet normal -0.59 0.78 -0.23
outer loop
vertex 1.97 2.76 7.87
vertex 1.89 2.7 7.89
vertex 1.91 2.91 8.55
endloop
endfacet
facet normal -0.59 0.78 -0.23
outer loop
vertex 1.97 2.76 7.87
vertex 1.91 2.91 8.55
vertex 1.97 2.96 8.54
endloop
endfacet
facet normal -0.95 -0.28 0.13
outer loop
vertex 1.89 2.7 7.89
vertex 1.92 2.61 7.92
vertex 1.94 2.84 8.58
endloop
endfacet
facet normal -0.95 -0.28 0.13
outer loop
vertex 1.89 2.7 7.89
vertex 1.94 2.84 8.58
vertex 1.91 2.91 8.55
endloop
endfacet
facet normal 0 -0.94 0.33
outer loop
vertex 1.92 2.61 7.92
vertex 2.02 2.61 7.92
vertex 2.01 2.84 8.58
endloop
endfacet
facet normal 0 -0.94 0.33
outer loop
vertex 1.92 2.61 7.92
vertex 2.01 2.84 8.58
vertex 1.94 2.84 8.58
endloop
endfacet
facet normal 0.95 -0.29 0.11
outer loop
vertex 2.02 2.61 7.92
vertex 2.05 2.7 7.89
vertex 2.04 2.91 8.55
endloop
endfacet
facet normal 0.95 -0.29 0.11
outer loop
vertex 2.02 2.61 7.92
vertex 2.04 2.91 8.55
vertex 2.01 2.84 8.58
endloop
endfacet
facet normal 0.59 0.77 -0.24
outer loop
vertex 2.05 2.7 7.89
vertex 1.97 2.76 7.87
vertex 1.97 2.96 8.54
endloop
endfacet
facet normal 0.59 0.77 -0.24
outer loop
vertex 2.05 2.7 7.89
vertex 1.97 2.96 8.54
vertex 2.04 2.91 8.55
endloop
endfacet
facet normal -0.01 -0.31 -0.95
outer loop
vertex 1.97 2.76 7.87
vertex 1.92 2.61 7.92
vertex 1.89 2.7 7.89
endloop
endfacet
facet normal 0.01 0.31 0.95
outer loop
vertex 1.97 2.96 8.54
vertex 1.91 2.91 8.55
vertex 1.94 2.84 8.58
endloop
endfacet
facet normal -0.01 -0.31 -0.95
outer loop
vertex 1.97 2.76 7.87
vertex 2.02 2.61 7.92
vertex 1.92 2.61 7.92
endloop
endfacet
facet normal 0.01 0.31 0.95
outer loop
vertex 1.97 2.96 8.54
vertex 1.94 2.84 8.58
vertex 2.01 2.84 8.58
endloop
endfacet
facet normal -0.01 -0.31 -0.95
outer loop
vertex 1.97 2.76 7.87
vertex 2.05 2.7 7.89
vertex 2.02 2.61 7.92
endloop
endfacet
facet normal 0.01 0.31 0.95
outer loop
vertex 1.97 2.96 8.54
vertex 2.01 2.84 8.58
vertex 2.04 2.91 8.55
endloop
endfacet
facet normal 0.8 0.53 -0.27
outer loop
vertex 2.04 2.89 8.56
vertex 1.99 2.95 8.52
vertex 1.98 3.11 8.8
endloop
endfacet
facet normal 0.8 0.53 -0.27
outer loop
vertex 2.04 2.89 8.56
vertex 1.98 3.11 8.8
vertex 2 3.09 8.82
endloop
endfacet
facet normal -0.31 0.82 -0.49
outer loop
vertex 1.99 2.95 8.52
vertex 1.92 2.93 8.54
vertex 1.95 3.1 8.81
endloop
endfacet
facet normal -0.31 0.82 -0.49
outer loop
vertex 1.99 2.95 8.52
vertex 1.95 3.1 8.81
vertex 1.98 3.11 8.8
endloop
endfacet
facet normal -1 0.06 0.08
outer loop
vertex 1.92 2.93 8.54
vertex 1.92 2.86 8.58
vertex 1.95 3.07 8.83
endloop
endfacet
facet normal -1 0.06 0.08
outer loop
vertex 1.92 2.93 8.54
vertex 1.95 3.07 8.83
vertex 1.95 3.1 8.81
endloop
endfacet
facet normal -0.31 -0.7 0.64
outer loop
vertex 1.92 2.86 8.58
vertex 1.99 2.84 8.6
vertex 1.98 3.06 8.83
endloop
endfacet
facet normal -0.31 -0.7 0.64
outer loop
vertex 1.92 2.86 8.58
vertex 1.98 3.06 8.83
vertex 1.95 3.07 8.83
endloop
endfacet
facet normal 0.81 -0.41 0.43
outer loop
vertex 1.99 2.84 8.6
vertex 2.04 2.89 8.56
vertex 2 3.09 8.82
endloop
endfacet
facet normal 0.81 -0.41 0.43
outer loop
vertex 1.99 2.84 8.6
vertex 2 3.09 8.82
vertex 1.98 3.06 8.83
endloop
endfacet
facet normal 0 -0.6 -0.8
outer loop
vertex 2.04 2.89 8.56
vertex 1.92 2.93 8.54
vertex 1.99 2.95 8.52
endloop
endfacet
facet normal 0 0.6 0.8
outer loop
vertex 2 3.09 8.82
vertex 1.98 3.11 8.8
vertex 1.95 3.1 8.81
endloop
endfacet
facet normal 0 -0.6 -0.8
outer loop
vertex 2.04 2.89 8.56
vertex 1.92 2.86 8.58
vertex 1.92 2.93 8.54
endloop
endfacet
facet normal 0 0.6 0.8
outer loop
vertex 2 3.09 8.82
vertex 1.95 3.1 8.81
vertex 1.95 3.07 8.83
endloop
endfacet
facet normal 0 -0.6 -0.8
outer loop
vertex 2.04 2.89 8.56
vertex 1.99 2.84 8.6
vertex 1.92 2.86 8.58
endloop
endfacet
facet normal 0 0.6 0.8
outer loop
vertex 2 3.09 8.82
vertex 1.95 3.07 8.83
vertex 1.98 3.06 8.83
endloop
endfacet
facet normal -0.58 0.79 -0.19
outer loop
vertex 2.17 2.72 7.89
vertex 2.09 2.67 7.91
vertex 2.17 2.9 8.63
endloop
endfacet
facet normal -0.58 0.79 -0.19
outer loop
vertex 2.17 2.72 7.89
vertex 2.17 2.9 8.63
vertex 2.23 2.94 8.61
endloop
endfacet
facet normal -0.95 -0.26 0.19
outer loop
vertex 2.09 2.67 7.91
vertex 2.12 2.58 7.94
vertex 2.19 2.82 8.65
endloop
endfacet
facet normal -0.95 -0.26 0.19
outer loop
vertex 2.09 2.67 7.91
vertex 2.19 2.82 8.65
vertex 2.17 2.9 8.63
endloop
endfacet
facet normal 0 -0.94 0.33
outer loop
vertex 2.12 2.58 7.94
vertex 2.22 2.57 7.93
vertex 2.27 2.82 8.65
endloop
endfacet
facet normal 0 -0.94 0.33
outer loop
vertex 2.12 2.58 7.94
vertex 2.27 2.82 8.65
vertex 2.19 2.82 8.65
endloop
endfacet
facet normal 0.95 -0.31 0.04
outer loop
vertex 2.22 2.57 7.93
vertex 2.26 2.66 7.9
vertex 2.3 2.89 8.62
endloop
endfacet
facet normal 0.95 -0.31 0.04
outer loop
vertex 2.22 2.57 7.93
vertex 2.3 2.89 8.62
vertex 2.27 2.82 8.65
endloop
endfacet
facet normal 0.59 0.76 -0.28
outer loop
vertex 2.26 2.66 7.9
vertex 2.17 2.72 7.89
vertex 2.23 2.94 8.61
endloop
endfacet
facet normal 0.59 0.76 -0.28
outer loop
vertex 2.26 2.66 7.9
vertex 2.23 2.94 8.61
vertex 2.3 2.89 8.62
endloop
endfacet
facet normal -0.08 -0.31 -0.95
outer loop
vertex 2.17 2.72 7.89
vertex 2.12 2.58 7.94
vertex 2.09 2.67 7.91
endloop
endfacet
facet normal 0.08 0.31 0.95
outer loop
vertex 2.23 2.94 8.61
vertex 2.17 2.9 8.63
vertex 2.19 2.82 8.65
endloop
endfacet
facet normal -0.08 -0.31 -0.95
outer loop
vertex 2.17 2.72 7.89
vertex 2.22 2.57 7.93
vertex 2.12 2.58 7.94
endloop
endfacet
facet normal 0.08 0.31 0.95
outer loop
vertex 2.23 2.94 8.61
vertex 2.19 2.82 8.65
vertex 2.27 2.82 8.65
endloop
endfacet
facet normal -0.08 -0.31 -0.95
outer loop
vertex 2.17 2.72 7.89
vertex 2.26 2.66 7.9
vertex 2.22 2.57 7.93
endloop
endfacet
facet normal 0.08 0.31 0.95
outer loop
vertex 2.23 2.94 8.61
vertex 2.27 2.82 8.65
vertex 2.3 2.89 8.62
endloop
endfacet
facet normal 0.91 0.31 -0.26
outer loop
vertex 2.3 2.86 8.63
vertex 2.27 2.92 8.6
vertex 2.3 3.1 8.93
endloop
endfacet
facet normal 0.91 0.31 -0.26
outer loop
vertex 2.3 2.86 8.63
vertex 2.3 3.1 8.93
vertex 2.31 3.08 8.95
endloop
endfacet
facet normal -0.09 0.88 -0.47
outer loop
vertex 2.27 2.92 8.6
vertex 2.19 2.92 8.61
vertex 2.27 3.1 8.94
endloop
endfacet
facet normal -0.09 0.88 -0.47
outer loop
vertex 2.27 2.92 8.6
vertex 2.27 3.1 8.94
vertex 2.3 3.1 8.93
endloop
endfacet
facet normal -0.95 0.29 0.07
outer loop
vertex 2.19 2.92 8.61
vertex 2.17 2.86 8.65
vertex 2.26 3.08 8.96
endloop
endfacet
facet normal -0.95 0.29 0.07
outer loop
vertex 2.19 2.92 8.61
vertex 2.26 3.08 8.96
vertex 2.27 3.1 8.94
endloop
endfacet
facet normal -0.48 -0.64 0.6
outer loop
vertex 2.17 2.86 8.65
vertex 2.24 2.82 8.67
vertex 2.29 3.06 8.96
endloop
endfacet
facet normal -0.48 -0.64 0.6
outer loop
vertex 2.17 2.86 8.65
vertex 2.29 3.06 8.96
vertex 2.26 3.08 8.96
endloop
endfacet
facet normal 0.67 -0.62 0.4
outer loop
vertex 2.24 2.82 8.67
vertex 2.3 2.86 8.63
vertex 2.31 3.08 8.95
endloop
endfacet
facet normal 0.67 -0.62 0.4
outer loop
vertex 2.24 2.82 8.67
vertex 2.31 3.08 8.95
vertex 2.29 3.06 8.96
endloop
endfacet
facet normal -0.14 -0.55 -0.83
outer loop
vertex 2.3 2.86 8.63
vertex 2.19 2.92 8.61
vertex 2.27 2.92 8.6
endloop
endfacet
facet normal 0.14 0.55 0.83
outer loop
vertex 2.31 3.08 8.95
vertex 2.3 3.1 8.93
vertex 2.27 3.1 8.94
endloop
endfacet
facet normal -0.14 -0.55 -0.83
outer loop
vertex 2.3 2.86 8.63
vertex 2.17 2.86 8.65
vertex 2.19 2.92 8.61
endloop
endfacet
facet normal 0.14 0.55 0.83
outer loop
vertex 2.31 3.08 8.95
vertex 2.27 3.1 8.94
vertex 2.26 3.08 8.96
endloop
endfacet
facet normal -0.14 -0.55 -0.83
outer loop
vertex 2.3 2.86 8.63
vertex 2.24 2.82 8.67
vertex 2.17 2.86 8.65
endloop
endfacet
facet normal 0.14 0.55 0.83
outer loop
vertex 2.31 3.08 8.95
vertex 2.26 3.08 8.96
vertex 2.29 3.06 8.96
endloop
endfacet
facet normal -0.58 0.8 -0.14
outer loop
vertex 2.37 2.66 7.88
vertex 2.29 2.6 7.9
vertex 2.4 2.79 8.56
endloop
endfacet
facet normal -0.58 0.8 -0.14
outer loop
vertex 2.37 2.66 7.88
vertex 2.4 2.79 8.56
vertex 2.46 2.83 8.54
endloop
endfacet
facet normal -0.94 -0.26 0.23
outer loop
vertex 2.29 2.6 7.9
vertex 2.32 2.51 7.93
vertex 2.42 2.72 8.58
endloop
endfacet
facet normal -0.94 -0.26 0.23
outer loop
vertex 2.29 2.6 7.9
vertex 2.42 2.72 8.58
vertex 2.4 2.79 8.56
endloop
endfacet
facet normal 0 -0.95 0.3
outer loop
vertex 2.32 2.51 7.93
vertex 2.42 2.51 7.91
vertex 2.5 2.72 8.57
endloop
endfacet
facet normal 0 -0.95 0.3
outer loop
vertex 2.32 2.51 7.93
vertex 2.5 2.72 8.57
vertex 2.42 2.72 8.58
endloop
endfacet
facet normal 0.95 -0.32 -0.01
outer loop
vertex 2.42 2.51 7.91
vertex 2.45 2.6 7.88
vertex 2.52 2.79 8.55
endloop
endfacet
facet normal 0.95 -0.32 -0.01
outer loop
vertex 2.42 2.51 7.91
vertex 2.52 2.79 8.55
vertex 2.5 2.72 8.57
endloop
endfacet
facet normal 0.59 0.76 -0.28
outer loop
vertex 2.45 2.6 7.88
vertex 2.37 2.66 7.88
vertex 2.46 2.83 8.54
endloop
endfacet
facet normal 0.59 0.76 -0.28
outer loop
vertex 2.45 2.6 7.88
vertex 2.46 2.83 8.54
vertex 2.52 2.79 8.55
endloop
endfacet
facet normal -0.13 -0.28 -0.95
outer loop
vertex 2.37 2.66 7.88
vertex 2.32 2.51 7.93
vertex 2.29 2.6 7.9
endloop
endfacet
facet normal 0.13 0.28 0.95
outer loop
vertex 2.46 2.83 8.54
vertex 2.4 2.79 8.56
vertex 2.42 2.72 8.58
endloop
endfacet
facet normal -0.13 -0.28 -0.95
outer loop
vertex 2.37 2.66 7.88
vertex 2.42 2.51 7.91
vertex 2.32 2.51 7.93
endloop
endfacet
facet normal 0.13 0.28 0.95
outer loop
vertex 2.46 2.83 8.54
vertex 2.42 2.72 8.58
vertex 2.5 2.72 8.57
endloop
endfacet
facet normal -0.13 -0.28 -0.95
outer loop
vertex 2.37 2.66 7.88
vertex 2.45 2.6 7.88
vertex 2.42 2.51 7.91
endloop
endfacet
facet normal 0.13 0.28 0.95
outer loop
vertex 2.46 2.83 8.54
vertex 2.5 2.72 8.57
vertex 2.52 2.79 8.55
endloop
endfacet
facet normal 0.96 0.12 -0.27
outer loop
vertex 2.52 2.74 8.56
vertex 2.5 2.81 8.52
vertex 2.56 2.96 8.8
endloop
endfacet
facet normal 0.96 0.12 -0.27
outer loop
vertex 2.52 2.74 8.56
vertex 2.56 2.96 8.8
vertex 2.57 2.93 8.82
endloop
endfacet
facet normal 0.08 0.87 -0.48
outer loop
vertex 2.5 2.81 8.52
vertex 2.43 2.82 8.54
vertex 2.53 2.96 8.81
endloop
endfacet
facet normal 0.08 0.87 -0.48
outer loop
vertex 2.5 2.81 8.52
vertex 2.53 2.96 8.81
vertex 2.56 2.96 8.8
endloop
endfacet
facet normal -0.87 0.49 0.08
outer loop
vertex 2.43 2.82 8.54
vertex 2.4 2.77 8.58
vertex 2.52 2.94 8.83
endloop
endfacet
facet normal -0.87 0.49 0.08
outer loop
vertex 2.43 2.82 8.54
vertex 2.52 2.94 8.83
vertex 2.53 2.96 8.81
endloop
endfacet
facet normal -0.59 -0.5 0.64
outer loop
vertex 2.4 2.77 8.58
vertex 2.46 2.72 8.6
vertex 2.54 2.92 8.83
endloop
endfacet
facet normal -0.59 -0.5 0.64
outer loop
vertex 2.4 2.77 8.58
vertex 2.54 2.92 8.83
vertex 2.52 2.94 8.83
endloop
endfacet
facet normal 0.54 -0.73 0.42
outer loop
vertex 2.46 2.72 8.6
vertex 2.52 2.74 8.56
vertex 2.57 2.93 8.82
endloop
endfacet
facet normal 0.54 -0.73 0.42
outer loop
vertex 2.46 2.72 8.6
vertex 2.57 2.93 8.82
vertex 2.54 2.92 8.83
endloop
endfacet
facet normal -0.26 -0.53 -0.81
outer loop
vertex 2.52 2.74 8.56
vertex 2.43 2.82 8.54
vertex 2.5 2.81 8.52
endloop
endfacet
facet normal 0.26 0.53 0.81
outer loop
vertex 2.57 2.93 8.82
vertex 2.56 2.96 8.8
vertex 2.53 2.96 8.81
endloop
endfacet
facet normal -0.26 -0.53 -0.81
outer loop
vertex 2.52 2.74 8.56
vertex 2.4 2.77 8.58
vertex 2.43 2.82 8.54
endloop
endfacet
facet normal 0.26 0.53 0.81
outer loop
vertex 2.57 2.93 8.82
vertex 2.53 2.96 8.81
vertex 2.52 2.94 8.83
endloop
endfacet
facet normal -0.26 -0.53 -0.81
outer loop
vertex 2.52 2.74 8.56
vertex 2.46 2.72 8.6
vertex 2.4 2.77 8.58
endloop
endfacet
facet normal 0.26 0.53 0.81
outer loop
vertex 2.57 2.93 8.82
vertex 2.52 2.94 8.83
vertex 2.54 2.92 8.83
endloop
endfacet
facet normal -0.56 0.82 -0.06
outer loop
vertex 2.48 2.54 7.8
vertex 2.4 2.49 7.84
vertex 2.57 2.65 8.38
endloop
endfacet
facet normal -0.56 0.82 -0.06
outer loop
vertex 2.48 2.54 7.8
vertex 2.57 2.65 8.38
vertex 2.63 2.68 8.36
endloop
endfacet
facet normal -0.91 -0.22 0.34
outer loop
vertex 2.4 2.49 7.84
vertex 2.43 2.4 7.86
vertex 2.59 2.57 8.4
endloop
endfacet
facet normal -0.91 -0.22 0.34
outer loop
vertex 2.4 2.49 7.84
vertex 2.59 2.57 8.4
vertex 2.57 2.65 8.38
endloop
endfacet
facet normal 0.01 -0.95 0.31
outer loop
vertex 2.43 2.4 7.86
vertex 2.53 2.39 7.83
vertex 2.67 2.57 8.38
endloop
endfacet
facet normal 0.01 -0.95 0.31
outer loop
vertex 2.43 2.4 7.86
vertex 2.67 2.57 8.38
vertex 2.59 2.57 8.4
endloop
endfacet
facet normal 0.93 -0.36 -0.12
outer loop
vertex 2.53 2.39 7.83
vertex 2.56 2.48 7.8
vertex 2.69 2.64 8.35
endloop
endfacet
facet normal 0.93 -0.36 -0.12
outer loop
vertex 2.53 2.39 7.83
vertex 2.69 2.64 8.35
vertex 2.67 2.57 8.38
endloop
endfacet
facet normal 0.58 0.74 -0.35
outer loop
vertex 2.56 2.48 7.8
vertex 2.48 2.54 7.8
vertex 2.63 2.68 8.36
endloop
endfacet
facet normal 0.58 0.74 -0.35
outer loop
vertex 2.56 2.48 7.8
vertex 2.63 2.68 8.36
vertex 2.69 2.64 8.35
endloop
endfacet
facet normal -0.25 -0.27 -0.93
outer loop
vertex 2.48 2.54 7.8
vertex 2.43 2.4 7.86
vertex 2.4 2.49 7.84
endloop
endfacet
facet normal 0.25 0.27 0.93
outer loop
vertex 2.63 2.68 8.36
vertex 2.57 2.65 8.38
vertex 2.59 2.57 8.4
endloop
endfacet
facet normal -0.25 -0.27 -0.93
outer loop
vertex 2.48 2.54 7.8
vertex 2.53 2.39 7.83
vertex 2.43 2.4 7.86
endloop
endfacet
facet normal 0.25 0.27 0.93
outer loop
vertex 2.63 2.68 8.36
vertex 2.59 2.57 8.4
vertex 2.67 2.57 8.38
endloop
endfacet
facet normal -0.25 -0.27 -0.93
outer loop
vertex 2.48 2.54 7.8
vertex 2.56 2.48 7.8
vertex 2.53 2.39 7.83
endloop
endfacet
facet normal 0.25 0.27 0.93
outer loop
vertex 2.63 2.68 8.36
vertex 2.67 2.57 8.38
vertex 2.69 2.64 8.35
endloop
endfacet
facet normal 0.88 -0.27 -0.39
outer loop
vertex 2.68 2.57 8.38
vertex 2.67 2.63 8.32
vertex 2.79 2.76 8.5
endloop
endfacet
facet normal 0.88 -0.27 -0.39
outer loop
vertex 2.68 2.57 8.38
vertex 2.79 2.76 8.5
vertex 2.79 2.74 8.52
endloop
endfacet
facet normal 0.27 0.68 -0.68
outer loop
vertex 2.67 2.63 8.32
vertex 2.61 2.68 8.34
vertex 2.76 2.78 8.51
endloop
endfacet
facet normal 0.27 0.68 -0.68
outer loop
vertex 2.67 2.63 8.32
vertex 2.76 2.78 8.51
vertex 2.79 2.76 8.5
endloop
endfacet
facet normal -0.61 0.79 0.07
outer loop
vertex 2.61 2.68 8.34
vertex 2.58 2.64 8.41
vertex 2.75 2.77 8.54
endloop
endfacet
facet normal -0.61 0.79 0.07
outer loop
vertex 2.61 2.68 8.34
vertex 2.75 2.77 8.54
vertex 2.76 2.78 8.51
endloop
endfacet
facet normal -0.55 -0.1 0.83
outer loop
vertex 2.58 2.64 8.41
vertex 2.62 2.58 8.43
vertex 2.77 2.74 8.54
endloop
endfacet
facet normal -0.55 -0.1 0.83
outer loop
vertex 2.58 2.64 8.41
vertex 2.77 2.74 8.54
vertex 2.75 2.77 8.54
endloop
endfacet
facet normal 0.37 -0.75 0.54
outer loop
vertex 2.62 2.58 8.43
vertex 2.68 2.57 8.38
vertex 2.79 2.74 8.52
endloop
endfacet
facet normal 0.37 -0.75 0.54
outer loop
vertex 2.62 2.58 8.43
vertex 2.79 2.74 8.52
vertex 2.77 2.74 8.54
endloop
endfacet
facet normal -0.58 -0.55 -0.6
outer loop
vertex 2.68 2.57 8.38
vertex 2.61 2.68 8.34
vertex 2.67 2.63 8.32
endloop
endfacet
facet normal 0.58 0.55 0.6
outer loop
vertex 2.79 2.74 8.52
vertex 2.79 2.76 8.5
vertex 2.76 2.78 8.51
endloop
endfacet
facet normal -0.58 -0.55 -0.6
outer loop
vertex 2.68 2.57 8.38
vertex 2.58 2.64 8.41
vertex 2.61 2.68 8.34
endloop
endfacet
facet normal 0.58 0.55 0.6
outer loop
vertex 2.79 2.74 8.52
vertex 2.76 2.78 8.51
vertex 2.75 2.77 8.54
endloop
endfacet
facet normal -0.58 -0.55 -0.6
outer loop
vertex 2.68 2.57 8.38
vertex 2.62 2.58 8.43
vertex 2.58 2.64 8.41
endloop
endfacet
facet normal 0.58 0.55 0.6
outer loop
vertex 2.79 2.74 8.52
vertex 2.75 2.77 8.54
vertex 2.77 2.74 8.54
endloop
endfacet
facet normal -0.58 0.8 0.14
outer loop
vertex -1.1 7.05 0.53
vertex -1.34 6.87 0.53
vertex -0.99 6.46 4.22
endloop
endfacet
facet normal -0.58 0.8 0.14
outer loop
vertex -1.1 7.05 0.53
vertex -0.99 6.46 4.22
vertex -0.8 6.6 4.22
endloop
endfacet
facet normal -0.95 -0.32 0.05
outer loop
vertex -1.34 6.87 0.53
vertex -1.25 6.6 0.49
vertex -0.92 6.24 4.19
endloop
endfacet
facet normal -0.95 -0.32 0.05
outer loop
vertex -1.34 6.87 0.53
vertex -0.92 6.24 4.19
vertex -0.99 6.46 4.22
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -1.25 6.6 0.49
vertex -0.95 6.6 0.47
vertex -0.68 6.24 4.17
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex -1.25 6.6 0.49
vertex -0.68 6.24 4.17
vertex -0.92 6.24 4.19
endloop
endfacet
facet normal 0.95 -0.3 -0.1
outer loop
vertex -0.95 6.6 0.47
vertex -0.86 6.88 0.49
vertex -0.61 6.46 4.19
endloop
endfacet
facet normal 0.95 -0.3 -0.1
outer loop
vertex -0.95 6.6 0.47
vertex -0.61 6.46 4.19
vertex -0.68 6.24 4.17
endloop
endfacet
facet normal 0.59 0.81 0.05
outer loop
vertex -0.86 6.88 0.49
vertex -1.1 7.05 0.53
vertex -0.8 6.6 4.22
endloop
endfacet
facet normal 0.59 0.81 0.05
outer loop
vertex -0.86 6.88 0.49
vertex -0.8 6.6 4.22
vertex -0.61 6.46 4.19
endloop
endfacet
facet normal -0.08 0.11 -0.99
outer loop
vertex -1.1 7.05 0.53
vertex -1.25 6.6 0.49
vertex -1.34 6.87 0.53
endloop
endfacet
facet normal 0.08 -0.11 0.99
outer loop
vertex -0.8 6.6 4.22
vertex -0.99 6.46 4.22
vertex -0.92 6.24 4.19
endloop
endfacet
facet normal -0.08 0.11 -0.99
outer loop
vertex -1.1 7.05 0.53
vertex -0.95 6.6 0.47
vertex -1.25 6.6 0.49
endloop
endfacet
facet normal 0.08 -0.11 0.99
outer loop
vertex -0.8 6.6 4.22
vertex -0.92 6.24 4.19
vertex -0.68 6.24 4.17
endloop
endfacet
facet normal -0.08 0.11 -0.99
outer loop
vertex -1.1 7.05 0.53
vertex -0.86 6.88 0.49
vertex -0.95 6.6 0.47
endloop
endfacet
facet normal 0.08 -0.11 0.99
outer loop
vertex -0.8 6.6 4.22
vertex -0.68 6.24 4.17
vertex -0.61 6.46 4.19
endloop
endfacet
facet normal -0.59 0.81 0.05
outer loop
vertex 1.1 7.05 0.53
vertex 0.86 6.88 0.49
vertex 0.61 6.46 4.19
endloop
endfacet
facet normal -0.59 0.81 0.05
outer loop
vertex 1.1 7.05 0.53
vertex 0.61 6.46 4.19
vertex 0.8 6.6 4.22
endloop
endfacet
facet normal -0.95 -0.3 -0.1
outer loop
vertex 0.86 6.88 0.49
vertex 0.95 6.6 0.47
vertex 0.68 6.24 4.17
endloop
endfacet
facet normal -0.95 -0.3 -0.1
outer loop
vertex 0.86 6.88 0.49
vertex 0.68 6.24 4.17
vertex 0.61 6.46 4.19
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex 0.95 6.6 0.47
vertex 1.25 6.6 0.49
vertex 0.92 6.24 4.19
endloop
endfacet
facet normal 0 -1 -0.1
outer loop
vertex 0.95 6.6 0.47
vertex 0.92 6.24 4.19
vertex 0.68 6.24 4.17
endloop
endfacet
facet normal 0.95 -0.32 0.05
outer loop
vertex 1.25 6.6 0.49
vertex 1.34 6.87 0.53
vertex 0.99 6.46 4.22
endloop
endfacet
facet normal 0.95 -0.32 0.05
outer loop
vertex 1.25 6.6 0.49
vertex 0.99 6.46 4.22
vertex 0.92 6.24 4.19
endloop
endfacet
facet normal 0.58 0.8 0.14
outer loop
vertex 1.34 6.87 0.53
vertex 1.1 7.05 0.53
vertex 0.8 6.6 4.22
endloop
endfacet
facet normal 0.58 0.8 0.14
outer loop
vertex 1.34 6.87 0.53
vertex 0.8 6.6 4.22
vertex 0.99 6.46 4.22
endloop
endfacet
facet normal 0.08 0.11 -0.99
outer loop
vertex 1.1 7.05 0.53
vertex 0.95 6.6 0.47
vertex 0.86 6.88 0.49
endloop
endfacet
facet normal -0.08 -0.11 0.99
outer loop
vertex 0.8 6.6 4.22
vertex 0.61 6.46 4.19
vertex 0.68 6.24 4.17
endloop
endfacet
facet normal 0.08 0.11 -0.99
outer loop
vertex 1.1 7.05 0.53
vertex 1.25 6.6 0.49
vertex 0.95 6.6 0.47
endloop
endfacet
facet normal -0.08 -0.11 0.99
outer loop
vertex 0.8 6.6 4.22
vertex 0.68 6.24 4.17
vertex 0.92 6.24 4.19
endloop
endfacet
facet normal 0.08 0.11 -0.99
outer loop
vertex 1.1 7.05 0.53
vertex 1.34 6.87 0.53
vertex 1.25 6.6 0.49
endloop
endfacet
facet normal -0.08 -0.11 0.99
outer loop
vertex 0.8 6.6 4.22
vertex 0.92 6.24 4.19
vertex 0.99 6.46 4.22
endloop
endfacet
facet normal 0.26 -0.9 -0.36
outer loop
vertex -0.88 6.06 4.2
vertex -0.55 6.23 4.02
vertex 0.32 5.98 5.27
endloop
endfacet
facet normal 0.26 -0.9 -0.36
outer loop
vertex -0.88 6.06 4.2
vertex 0.32 5.98 5.27
vertex -0.11 5.76 5.5
endloop
endfacet
facet normal 0.83 0.11 -0.55
outer loop
vertex -0.55 6.23 4.02
vertex -0.56 6.63 4.09
vertex 0.3 6.5 5.36
endloop
endfacet
facet normal 0.83 0.11 -0.55
outer loop
vertex -0.55 6.23 4.02
vertex 0.3 6.5 5.36
vertex 0.32 5.98 5.27
endloop
endfacet
facet normal 0.21 0.98 -0.04
outer loop
vertex -0.56 6.63 4.09
vertex -0.9 6.72 4.31
vertex -0.13 6.61 5.64
endloop
endfacet
facet normal 0.21 0.98 -0.04
outer loop
vertex -0.56 6.63 4.09
vertex -0.13 6.61 5.64
vertex 0.3 6.5 5.36
endloop
endfacet
facet normal -0.73 0.5 0.46
outer loop
vertex -0.9 6.72 4.31
vertex -1.1 6.36 4.38
vertex -0.38 6.15 5.73
endloop
endfacet
facet normal -0.73 0.5 0.46
outer loop
vertex -0.9 6.72 4.31
vertex -0.38 6.15 5.73
vertex -0.13 6.61 5.64
endloop
endfacet
facet normal -0.7 -0.66 0.27
outer loop
vertex -1.1 6.36 4.38
vertex -0.88 6.06 4.2
vertex -0.11 5.76 5.5
endloop
endfacet
facet normal -0.7 -0.66 0.27
outer loop
vertex -1.1 6.36 4.38
vertex -0.11 5.76 5.5
vertex -0.38 6.15 5.73
endloop
endfacet
facet normal -0.52 0.13 -0.84
outer loop
vertex -0.88 6.06 4.2
vertex -0.56 6.63 4.09
vertex -0.55 6.23 4.02
endloop
endfacet
facet normal 0.52 -0.13 0.84
outer loop
vertex -0.11 5.76 5.5
vertex 0.32 5.98 5.27
vertex 0.3 6.5 5.36
endloop
endfacet
facet normal -0.52 0.13 -0.84
outer loop
vertex -0.88 6.06 4.2
vertex -0.9 6.72 4.31
vertex -0.56 6.63 4.09
endloop
endfacet
facet normal 0.52 -0.13 0.84
outer loop
vertex -0.11 5.76 5.5
vertex 0.3 6.5 5.36
vertex -0.13 6.61 5.64
endloop
endfacet
facet normal -0.52 0.13 -0.84
outer loop
vertex -0.88 6.06 4.2
vertex -1.1 6.36 4.38
vertex -0.9 6.72 4.31
endloop
endfacet
facet normal 0.52 -0.13 0.84
outer loop
vertex -0.11 5.76 5.5
vertex -0.13 6.61 5.64
vertex -0.38 6.15 5.73
endloop
endfacet
facet normal -0.65 0.67 -0.36
outer loop
vertex 0.72 6.74 4.2
vertex 0.5 6.44 4.02
vertex -0.38 6.25 5.27
endloop
endfacet
facet normal -0.65 0.67 -0.36
outer loop
vertex 0.72 6.74 4.2
vertex -0.38 6.25 5.27
vertex -0.11 6.64 5.5
endloop
endfacet
facet normal -0.68 -0.49 -0.55
outer loop
vertex 0.5 6.44 4.02
vertex 0.7 6.08 4.09
vertex -0.13 5.79 5.36
endloop
endfacet
facet normal -0.68 -0.49 -0.55
outer loop
vertex 0.5 6.44 4.02
vertex -0.13 5.79 5.36
vertex -0.38 6.25 5.27
endloop
endfacet
facet normal 0.27 -0.96 -0.04
outer loop
vertex 0.7 6.08 4.09
vertex 1.04 6.17 4.31
vertex 0.3 5.9 5.64
endloop
endfacet
facet normal 0.27 -0.96 -0.04
outer loop
vertex 0.7 6.08 4.09
vertex 0.3 5.9 5.64
vertex -0.13 5.79 5.36
endloop
endfacet
facet normal 0.88 -0.1 0.46
outer loop
vertex 1.04 6.17 4.31
vertex 1.05 6.57 4.38
vertex 0.32 6.42 5.73
endloop
endfacet
facet normal 0.88 -0.1 0.46
outer loop
vertex 1.04 6.17 4.31
vertex 0.32 6.42 5.73
vertex 0.3 5.9 5.64
endloop
endfacet
facet normal 0.31 0.91 0.27
outer loop
vertex 1.05 6.57 4.38
vertex 0.72 6.74 4.2
vertex -0.11 6.64 5.5
endloop
endfacet
facet normal 0.31 0.91 0.27
outer loop
vertex 1.05 6.57 4.38
vertex -0.11 6.64 5.5
vertex 0.32 6.42 5.73
endloop
endfacet
facet normal 0.52 0.13 -0.84
outer loop
vertex 0.72 6.74 4.2
vertex 0.7 6.08 4.09
vertex 0.5 6.44 4.02
endloop
endfacet
facet normal -0.52 -0.13 0.84
outer loop
vertex -0.11 6.64 5.5
vertex -0.38 6.25 5.27
vertex -0.13 5.79 5.36
endloop
endfacet
facet normal 0.52 0.13 -0.84
outer loop
vertex 0.72 6.74 4.2
vertex 1.04 6.17 4.31
vertex 0.7 6.08 4.09
endloop
endfacet
facet normal -0.52 -0.13 0.84
outer loop
vertex -0.11 6.64 5.5
vertex -0.13 5.79 5.36
vertex 0.3 5.9 5.64
endloop
endfacet
facet normal 0.52 0.13 -0.84
outer loop
vertex 0.72 6.74 4.2
vertex 1.05 6.57 4.38
vertex 1.04 6.17 4.31
endloop
endfacet
facet normal -0.52 -0.13 0.84
outer loop
vertex -0.11 6.64 5.5
vertex 0.3 5.9 5.64
vertex 0.32 6.42 5.73
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex -0.42 5.3 7.45
vertex 0.81 5.3 7.1
vertex 0.89 6.42 7.37
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex -0.42 5.3 7.45
vertex 0.89 6.42 7.37
vertex -0.34 6.42 7.72
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex -0.49 6.55 7.21
vertex 0.74 6.55 6.86
vertex 0.66 5.44 6.59
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex -0.49 6.55 7.21
vertex 0.66 5.44 6.59
vertex -0.57 5.44 6.94
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex -0.57 5.44 6.94
vertex 0.66 5.44 6.59
vertex 0.81 5.3 7.1
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex -0.57 5.44 6.94
vertex 0.81 5.3 7.1
vertex -0.42 5.3 7.45
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex 0.74 6.55 6.86
vertex -0.49 6.55 7.21
vertex -0.34 6.42 7.72
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex 0.74 6.55 6.86
vertex -0.34 6.42 7.72
vertex 0.89 6.42 7.37
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -0.49 6.55 7.21
vertex -0.57 5.44 6.94
vertex -0.42 5.3 7.45
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -0.49 6.55 7.21
vertex -0.42 5.3 7.45
vertex -0.34 6.42 7.72
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex 0.66 5.44 6.59
vertex 0.74 6.55 6.86
vertex 0.89 6.42 7.37
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex 0.66 5.44 6.59
vertex 0.89 6.42 7.37
vertex 0.81 5.3 7.1
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex -0.43 5.88 7.27
vertex 0.72 5.88 6.94
vertex 0.76 6.46 7.08
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex -0.43 5.88 7.27
vertex 0.76 6.46 7.08
vertex -0.39 6.46 7.41
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex -0.68 6.73 6.38
vertex 0.46 6.73 6.05
vertex 0.42 6.15 5.91
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex -0.68 6.73 6.38
vertex 0.42 6.15 5.91
vertex -0.72 6.15 6.24
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex -0.72 6.15 6.24
vertex 0.42 6.15 5.91
vertex 0.72 5.88 6.94
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex -0.72 6.15 6.24
vertex 0.72 5.88 6.94
vertex -0.43 5.88 7.27
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex 0.46 6.73 6.05
vertex -0.68 6.73 6.38
vertex -0.39 6.46 7.41
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex 0.46 6.73 6.05
vertex -0.39 6.46 7.41
vertex 0.76 6.46 7.08
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -0.68 6.73 6.38
vertex -0.72 6.15 6.24
vertex -0.43 5.88 7.27
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -0.68 6.73 6.38
vertex -0.43 5.88 7.27
vertex -0.39 6.46 7.41
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex 0.42 6.15 5.91
vertex 0.46 6.73 6.05
vertex 0.76 6.46 7.08
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex 0.42 6.15 5.91
vertex 0.76 6.46 7.08
vertex 0.72 5.88 6.94
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex -0.52 5.41 7.12
vertex -0.29 5.41 7.06
vertex -0.24 6.15 7.24
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex -0.52 5.41 7.12
vertex -0.24 6.15 7.24
vertex -0.47 6.15 7.3
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex -0.7 6.37 6.51
vertex -0.47 6.37 6.45
vertex -0.52 5.62 6.27
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex -0.7 6.37 6.51
vertex -0.52 5.62 6.27
vertex -0.75 5.62 6.33
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex -0.75 5.62 6.33
vertex -0.52 5.62 6.27
vertex -0.29 5.41 7.06
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex -0.75 5.62 6.33
vertex -0.29 5.41 7.06
vertex -0.52 5.41 7.12
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex -0.47 6.37 6.45
vertex -0.7 6.37 6.51
vertex -0.47 6.15 7.3
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex -0.47 6.37 6.45
vertex -0.47 6.15 7.3
vertex -0.24 6.15 7.24
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -0.7 6.37 6.51
vertex -0.75 5.62 6.33
vertex -0.52 5.41 7.12
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -0.7 6.37 6.51
vertex -0.52 5.41 7.12
vertex -0.47 6.15 7.3
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex -0.52 5.62 6.27
vertex -0.47 6.37 6.45
vertex -0.24 6.15 7.24
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex -0.52 5.62 6.27
vertex -0.24 6.15 7.24
vertex -0.29 5.41 7.06
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex 0.49 5.41 6.83
vertex 0.72 5.41 6.77
vertex 0.77 6.15 6.95
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex 0.49 5.41 6.83
vertex 0.77 6.15 6.95
vertex 0.54 6.15 7.01
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex 0.32 6.37 6.22
vertex 0.54 6.37 6.16
vertex 0.49 5.62 5.97
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex 0.32 6.37 6.22
vertex 0.49 5.62 5.97
vertex 0.26 5.62 6.04
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex 0.26 5.62 6.04
vertex 0.49 5.62 5.97
vertex 0.72 5.41 6.77
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex 0.26 5.62 6.04
vertex 0.72 5.41 6.77
vertex 0.49 5.41 6.83
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex 0.54 6.37 6.16
vertex 0.32 6.37 6.22
vertex 0.54 6.15 7.01
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex 0.54 6.37 6.16
vertex 0.54 6.15 7.01
vertex 0.77 6.15 6.95
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex 0.32 6.37 6.22
vertex 0.26 5.62 6.04
vertex 0.49 5.41 6.83
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex 0.32 6.37 6.22
vertex 0.49 5.41 6.83
vertex 0.54 6.15 7.01
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex 0.49 5.62 5.97
vertex 0.54 6.37 6.16
vertex 0.77 6.15 6.95
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex 0.49 5.62 5.97
vertex 0.77 6.15 6.95
vertex 0.72 5.41 6.77
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex -0.01 5.34 6.89
vertex 0.17 5.34 6.84
vertex 0.21 5.96 6.99
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex -0.01 5.34 6.89
vertex 0.21 5.96 6.99
vertex 0.03 5.96 7.04
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex -0.12 6.1 6.53
vertex 0.06 6.1 6.48
vertex 0.02 5.48 6.32
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex -0.12 6.1 6.53
vertex 0.02 5.48 6.32
vertex -0.16 5.48 6.38
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex -0.16 5.48 6.38
vertex 0.02 5.48 6.32
vertex 0.17 5.34 6.84
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex -0.16 5.48 6.38
vertex 0.17 5.34 6.84
vertex -0.01 5.34 6.89
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex 0.06 6.1 6.48
vertex -0.12 6.1 6.53
vertex 0.03 5.96 7.04
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex 0.06 6.1 6.48
vertex 0.03 5.96 7.04
vertex 0.21 5.96 6.99
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -0.12 6.1 6.53
vertex -0.16 5.48 6.38
vertex -0.01 5.34 6.89
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -0.12 6.1 6.53
vertex -0.01 5.34 6.89
vertex 0.03 5.96 7.04
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex 0.02 5.48 6.32
vertex 0.06 6.1 6.48
vertex 0.21 5.96 6.99
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex 0.02 5.48 6.32
vertex 0.21 5.96 6.99
vertex 0.17 5.34 6.84
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex -0.62 5.53 6.59
vertex -0.17 5.53 6.46
vertex -0.14 5.9 6.55
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex -0.62 5.53 6.59
vertex -0.14 5.9 6.55
vertex -0.59 5.9 6.68
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex -0.65 5.95 6.49
vertex -0.2 5.95 6.36
vertex -0.22 5.58 6.27
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex -0.65 5.95 6.49
vertex -0.22 5.58 6.27
vertex -0.67 5.58 6.4
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex -0.67 5.58 6.4
vertex -0.22 5.58 6.27
vertex -0.17 5.53 6.46
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex -0.67 5.58 6.4
vertex -0.17 5.53 6.46
vertex -0.62 5.53 6.59
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex -0.2 5.95 6.36
vertex -0.65 5.95 6.49
vertex -0.59 5.9 6.68
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex -0.2 5.95 6.36
vertex -0.59 5.9 6.68
vertex -0.14 5.9 6.55
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -0.65 5.95 6.49
vertex -0.67 5.58 6.4
vertex -0.62 5.53 6.59
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -0.65 5.95 6.49
vertex -0.62 5.53 6.59
vertex -0.59 5.9 6.68
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex -0.22 5.58 6.27
vertex -0.2 5.95 6.36
vertex -0.14 5.9 6.55
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex -0.22 5.58 6.27
vertex -0.14 5.9 6.55
vertex -0.17 5.53 6.46
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex 0.07 5.53 6.39
vertex 0.52 5.53 6.26
vertex 0.54 5.9 6.35
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex 0.07 5.53 6.39
vertex 0.54 5.9 6.35
vertex 0.09 5.9 6.48
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex 0.04 5.95 6.29
vertex 0.49 5.95 6.16
vertex 0.46 5.58 6.07
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex 0.04 5.95 6.29
vertex 0.46 5.58 6.07
vertex 0.01 5.58 6.2
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex 0.01 5.58 6.2
vertex 0.46 5.58 6.07
vertex 0.52 5.53 6.26
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex 0.01 5.58 6.2
vertex 0.52 5.53 6.26
vertex 0.07 5.53 6.39
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex 0.49 5.95 6.16
vertex 0.04 5.95 6.29
vertex 0.09 5.9 6.48
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex 0.49 5.95 6.16
vertex 0.09 5.9 6.48
vertex 0.54 5.9 6.35
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex 0.04 5.95 6.29
vertex 0.01 5.58 6.2
vertex 0.07 5.53 6.39
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex 0.04 5.95 6.29
vertex 0.07 5.53 6.39
vertex 0.09 5.9 6.48
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex 0.46 5.58 6.07
vertex 0.49 5.95 6.16
vertex 0.54 5.9 6.35
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex 0.46 5.58 6.07
vertex 0.54 5.9 6.35
vertex 0.52 5.53 6.26
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex -0.29 5.84 6.86
vertex -0.17 5.84 6.83
vertex -0.17 5.95 6.85
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex -0.29 5.84 6.86
vertex -0.17 5.95 6.85
vertex -0.28 5.95 6.89
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex -0.31 5.98 6.78
vertex -0.2 5.98 6.74
vertex -0.21 5.87 6.71
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex -0.31 5.98 6.78
vertex -0.21 5.87 6.71
vertex -0.32 5.87 6.75
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex -0.32 5.87 6.75
vertex -0.21 5.87 6.71
vertex -0.17 5.84 6.83
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex -0.32 5.87 6.75
vertex -0.17 5.84 6.83
vertex -0.29 5.84 6.86
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex -0.2 5.98 6.74
vertex -0.31 5.98 6.78
vertex -0.28 5.95 6.89
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex -0.2 5.98 6.74
vertex -0.28 5.95 6.89
vertex -0.17 5.95 6.85
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -0.31 5.98 6.78
vertex -0.32 5.87 6.75
vertex -0.29 5.84 6.86
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -0.31 5.98 6.78
vertex -0.29 5.84 6.86
vertex -0.28 5.95 6.89
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex -0.21 5.87 6.71
vertex -0.2 5.98 6.74
vertex -0.17 5.95 6.85
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex -0.21 5.87 6.71
vertex -0.17 5.95 6.85
vertex -0.17 5.84 6.83
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex 0.27 5.84 6.7
vertex 0.38 5.84 6.67
vertex 0.39 5.95 6.69
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex 0.27 5.84 6.7
vertex 0.39 5.95 6.69
vertex 0.28 5.95 6.73
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex 0.24 5.98 6.62
vertex 0.36 5.98 6.58
vertex 0.35 5.87 6.56
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex 0.24 5.98 6.62
vertex 0.35 5.87 6.56
vertex 0.24 5.87 6.59
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex 0.24 5.87 6.59
vertex 0.35 5.87 6.56
vertex 0.38 5.84 6.67
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex 0.24 5.87 6.59
vertex 0.38 5.84 6.67
vertex 0.27 5.84 6.7
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex 0.36 5.98 6.58
vertex 0.24 5.98 6.62
vertex 0.28 5.95 6.73
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex 0.36 5.98 6.58
vertex 0.28 5.95 6.73
vertex 0.39 5.95 6.69
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex 0.24 5.98 6.62
vertex 0.24 5.87 6.59
vertex 0.27 5.84 6.7
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex 0.24 5.98 6.62
vertex 0.27 5.84 6.7
vertex 0.28 5.95 6.73
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex 0.35 5.87 6.56
vertex 0.36 5.98 6.58
vertex 0.39 5.95 6.69
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex 0.35 5.87 6.56
vertex 0.39 5.95 6.69
vertex 0.38 5.84 6.67
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex -0.62 5.57 6.06
vertex 0.24 5.57 5.81
vertex 0.29 6.27 5.99
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex -0.62 5.57 6.06
vertex 0.29 6.27 5.99
vertex -0.57 6.27 6.23
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex -0.63 6.33 6.03
vertex 0.23 6.33 5.78
vertex 0.18 5.63 5.61
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex -0.63 6.33 6.03
vertex 0.18 5.63 5.61
vertex -0.68 5.63 5.86
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex -0.68 5.63 5.86
vertex 0.18 5.63 5.61
vertex 0.24 5.57 5.81
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex -0.68 5.63 5.86
vertex 0.24 5.57 5.81
vertex -0.62 5.57 6.06
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex 0.23 6.33 5.78
vertex -0.63 6.33 6.03
vertex -0.57 6.27 6.23
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex 0.23 6.33 5.78
vertex -0.57 6.27 6.23
vertex 0.29 6.27 5.99
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -0.63 6.33 6.03
vertex -0.68 5.63 5.86
vertex -0.62 5.57 6.06
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -0.63 6.33 6.03
vertex -0.62 5.57 6.06
vertex -0.57 6.27 6.23
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex 0.18 5.63 5.61
vertex 0.23 6.33 5.78
vertex 0.29 6.27 5.99
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex 0.18 5.63 5.61
vertex 0.29 6.27 5.99
vertex 0.24 5.57 5.81
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex -0.53 5.77 6.47
vertex -0.37 5.77 6.42
vertex -0.34 6.23 6.53
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex -0.53 5.77 6.47
vertex -0.34 6.23 6.53
vertex -0.5 6.23 6.58
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex -0.63 6.34 6.14
vertex -0.46 6.34 6.1
vertex -0.49 5.89 5.99
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex -0.63 6.34 6.14
vertex -0.49 5.89 5.99
vertex -0.66 5.89 6.03
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex -0.66 5.89 6.03
vertex -0.49 5.89 5.99
vertex -0.37 5.77 6.42
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex -0.66 5.89 6.03
vertex -0.37 5.77 6.42
vertex -0.53 5.77 6.47
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex -0.46 6.34 6.1
vertex -0.63 6.34 6.14
vertex -0.5 6.23 6.58
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex -0.46 6.34 6.1
vertex -0.5 6.23 6.58
vertex -0.34 6.23 6.53
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -0.63 6.34 6.14
vertex -0.66 5.89 6.03
vertex -0.53 5.77 6.47
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -0.63 6.34 6.14
vertex -0.53 5.77 6.47
vertex -0.5 6.23 6.58
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex -0.49 5.89 5.99
vertex -0.46 6.34 6.1
vertex -0.34 6.23 6.53
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex -0.49 5.89 5.99
vertex -0.34 6.23 6.53
vertex -0.37 5.77 6.42
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex 0.22 5.77 6.25
vertex 0.38 5.77 6.21
vertex 0.41 6.23 6.32
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex 0.22 5.77 6.25
vertex 0.41 6.23 6.32
vertex 0.25 6.23 6.36
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex 0.13 6.34 5.93
vertex 0.29 6.34 5.88
vertex 0.26 5.89 5.77
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex 0.13 6.34 5.93
vertex 0.26 5.89 5.77
vertex 0.09 5.89 5.82
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex 0.09 5.89 5.82
vertex 0.26 5.89 5.77
vertex 0.38 5.77 6.21
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex 0.09 5.89 5.82
vertex 0.38 5.77 6.21
vertex 0.22 5.77 6.25
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex 0.29 6.34 5.88
vertex 0.13 6.34 5.93
vertex 0.25 6.23 6.36
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex 0.29 6.34 5.88
vertex 0.25 6.23 6.36
vertex 0.41 6.23 6.32
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex 0.13 6.34 5.93
vertex 0.09 5.89 5.82
vertex 0.22 5.77 6.25
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex 0.13 6.34 5.93
vertex 0.22 5.77 6.25
vertex 0.25 6.23 6.36
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex 0.26 5.89 5.77
vertex 0.29 6.34 5.88
vertex 0.41 6.23 6.32
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex 0.26 5.89 5.77
vertex 0.41 6.23 6.32
vertex 0.38 5.77 6.21
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex -0.4 5.63 6.39
vertex -0.33 5.63 6.38
vertex -0.32 5.73 6.4
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex -0.4 5.63 6.39
vertex -0.32 5.73 6.4
vertex -0.39 5.73 6.42
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex -0.43 5.76 6.28
vertex -0.36 5.76 6.26
vertex -0.37 5.67 6.23
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex -0.43 5.76 6.28
vertex -0.37 5.67 6.23
vertex -0.44 5.67 6.25
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex -0.44 5.67 6.25
vertex -0.37 5.67 6.23
vertex -0.33 5.63 6.38
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex -0.44 5.67 6.25
vertex -0.33 5.63 6.38
vertex -0.4 5.63 6.39
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex -0.36 5.76 6.26
vertex -0.43 5.76 6.28
vertex -0.39 5.73 6.42
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex -0.36 5.76 6.26
vertex -0.39 5.73 6.42
vertex -0.32 5.73 6.4
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -0.43 5.76 6.28
vertex -0.44 5.67 6.25
vertex -0.4 5.63 6.39
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -0.43 5.76 6.28
vertex -0.4 5.63 6.39
vertex -0.39 5.73 6.42
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex -0.37 5.67 6.23
vertex -0.36 5.76 6.26
vertex -0.32 5.73 6.4
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex -0.37 5.67 6.23
vertex -0.32 5.73 6.4
vertex -0.33 5.63 6.38
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex -0.43 5.71 6.14
vertex -0.37 5.71 6.13
vertex -0.36 5.81 6.15
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex -0.43 5.71 6.14
vertex -0.36 5.81 6.15
vertex -0.42 5.81 6.17
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex -0.46 5.84 6.04
vertex -0.4 5.84 6.02
vertex -0.4 5.74 6
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex -0.46 5.84 6.04
vertex -0.4 5.74 6
vertex -0.47 5.74 6.02
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex -0.47 5.74 6.02
vertex -0.4 5.74 6
vertex -0.37 5.71 6.13
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex -0.47 5.74 6.02
vertex -0.37 5.71 6.13
vertex -0.43 5.71 6.14
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex -0.4 5.84 6.02
vertex -0.46 5.84 6.04
vertex -0.42 5.81 6.17
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex -0.4 5.84 6.02
vertex -0.42 5.81 6.17
vertex -0.36 5.81 6.15
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -0.46 5.84 6.04
vertex -0.47 5.74 6.02
vertex -0.43 5.71 6.14
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -0.46 5.84 6.04
vertex -0.43 5.71 6.14
vertex -0.42 5.81 6.17
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex -0.4 5.74 6
vertex -0.4 5.84 6.02
vertex -0.36 5.81 6.15
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex -0.4 5.74 6
vertex -0.36 5.81 6.15
vertex -0.37 5.71 6.13
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex -0.26 5.63 6.35
vertex -0.19 5.63 6.34
vertex -0.18 5.73 6.36
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex -0.26 5.63 6.35
vertex -0.18 5.73 6.36
vertex -0.25 5.73 6.38
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex -0.29 5.76 6.24
vertex -0.22 5.76 6.22
vertex -0.23 5.67 6.19
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex -0.29 5.76 6.24
vertex -0.23 5.67 6.19
vertex -0.3 5.67 6.21
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex -0.3 5.67 6.21
vertex -0.23 5.67 6.19
vertex -0.19 5.63 6.34
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex -0.3 5.67 6.21
vertex -0.19 5.63 6.34
vertex -0.26 5.63 6.35
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex -0.22 5.76 6.22
vertex -0.29 5.76 6.24
vertex -0.25 5.73 6.38
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex -0.22 5.76 6.22
vertex -0.25 5.73 6.38
vertex -0.18 5.73 6.36
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -0.29 5.76 6.24
vertex -0.3 5.67 6.21
vertex -0.26 5.63 6.35
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -0.29 5.76 6.24
vertex -0.26 5.63 6.35
vertex -0.25 5.73 6.38
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex -0.23 5.67 6.19
vertex -0.22 5.76 6.22
vertex -0.18 5.73 6.36
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex -0.23 5.67 6.19
vertex -0.18 5.73 6.36
vertex -0.19 5.63 6.34
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex -0.29 5.71 6.1
vertex -0.23 5.71 6.09
vertex -0.22 5.81 6.11
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex -0.29 5.71 6.1
vertex -0.22 5.81 6.11
vertex -0.29 5.81 6.13
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex -0.32 5.84 6
vertex -0.26 5.84 5.98
vertex -0.26 5.74 5.96
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex -0.32 5.84 6
vertex -0.26 5.74 5.96
vertex -0.33 5.74 5.98
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex -0.33 5.74 5.98
vertex -0.26 5.74 5.96
vertex -0.23 5.71 6.09
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex -0.33 5.74 5.98
vertex -0.23 5.71 6.09
vertex -0.29 5.71 6.1
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex -0.26 5.84 5.98
vertex -0.32 5.84 6
vertex -0.29 5.81 6.13
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex -0.26 5.84 5.98
vertex -0.29 5.81 6.13
vertex -0.22 5.81 6.11
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -0.32 5.84 6
vertex -0.33 5.74 5.98
vertex -0.29 5.71 6.1
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -0.32 5.84 6
vertex -0.29 5.71 6.1
vertex -0.29 5.81 6.13
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex -0.26 5.74 5.96
vertex -0.26 5.84 5.98
vertex -0.22 5.81 6.11
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex -0.26 5.74 5.96
vertex -0.22 5.81 6.11
vertex -0.23 5.71 6.09
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex -0.12 5.63 6.31
vertex -0.05 5.63 6.3
vertex -0.05 5.73 6.32
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex -0.12 5.63 6.31
vertex -0.05 5.73 6.32
vertex -0.11 5.73 6.34
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex -0.15 5.76 6.2
vertex -0.09 5.76 6.18
vertex -0.09 5.67 6.15
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex -0.15 5.76 6.2
vertex -0.09 5.67 6.15
vertex -0.16 5.67 6.17
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex -0.16 5.67 6.17
vertex -0.09 5.67 6.15
vertex -0.05 5.63 6.3
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex -0.16 5.67 6.17
vertex -0.05 5.63 6.3
vertex -0.12 5.63 6.31
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex -0.09 5.76 6.18
vertex -0.15 5.76 6.2
vertex -0.11 5.73 6.34
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex -0.09 5.76 6.18
vertex -0.11 5.73 6.34
vertex -0.05 5.73 6.32
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -0.15 5.76 6.2
vertex -0.16 5.67 6.17
vertex -0.12 5.63 6.31
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -0.15 5.76 6.2
vertex -0.12 5.63 6.31
vertex -0.11 5.73 6.34
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex -0.09 5.67 6.15
vertex -0.09 5.76 6.18
vertex -0.05 5.73 6.32
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex -0.09 5.67 6.15
vertex -0.05 5.73 6.32
vertex -0.05 5.63 6.3
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex -0.15 5.71 6.06
vertex -0.09 5.71 6.05
vertex -0.08 5.81 6.07
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex -0.15 5.71 6.06
vertex -0.08 5.81 6.07
vertex -0.15 5.81 6.09
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex -0.18 5.84 5.96
vertex -0.12 5.84 5.94
vertex -0.13 5.74 5.92
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex -0.18 5.84 5.96
vertex -0.13 5.74 5.92
vertex -0.19 5.74 5.94
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex -0.19 5.74 5.94
vertex -0.13 5.74 5.92
vertex -0.09 5.71 6.05
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex -0.19 5.74 5.94
vertex -0.09 5.71 6.05
vertex -0.15 5.71 6.06
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex -0.12 5.84 5.94
vertex -0.18 5.84 5.96
vertex -0.15 5.81 6.09
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex -0.12 5.84 5.94
vertex -0.15 5.81 6.09
vertex -0.08 5.81 6.07
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -0.18 5.84 5.96
vertex -0.19 5.74 5.94
vertex -0.15 5.71 6.06
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -0.18 5.84 5.96
vertex -0.15 5.71 6.06
vertex -0.15 5.81 6.09
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex -0.13 5.74 5.92
vertex -0.12 5.84 5.94
vertex -0.08 5.81 6.07
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex -0.13 5.74 5.92
vertex -0.08 5.81 6.07
vertex -0.09 5.71 6.05
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex 0.02 5.63 6.27
vertex 0.09 5.63 6.26
vertex 0.09 5.73 6.28
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex 0.02 5.63 6.27
vertex 0.09 5.73 6.28
vertex 0.03 5.73 6.3
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex -0.01 5.76 6.16
vertex 0.05 5.76 6.14
vertex 0.05 5.67 6.11
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex -0.01 5.76 6.16
vertex 0.05 5.67 6.11
vertex -0.02 5.67 6.13
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex -0.02 5.67 6.13
vertex 0.05 5.67 6.11
vertex 0.09 5.63 6.26
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex -0.02 5.67 6.13
vertex 0.09 5.63 6.26
vertex 0.02 5.63 6.27
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex 0.05 5.76 6.14
vertex -0.01 5.76 6.16
vertex 0.03 5.73 6.3
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex 0.05 5.76 6.14
vertex 0.03 5.73 6.3
vertex 0.09 5.73 6.28
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -0.01 5.76 6.16
vertex -0.02 5.67 6.13
vertex 0.02 5.63 6.27
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -0.01 5.76 6.16
vertex 0.02 5.63 6.27
vertex 0.03 5.73 6.3
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex 0.05 5.67 6.11
vertex 0.05 5.76 6.14
vertex 0.09 5.73 6.28
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex 0.05 5.67 6.11
vertex 0.09 5.73 6.28
vertex 0.09 5.63 6.26
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex -0.02 5.71 6.02
vertex 0.05 5.71 6.01
vertex 0.06 5.81 6.03
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex -0.02 5.71 6.02
vertex 0.06 5.81 6.03
vertex -0.01 5.81 6.05
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex -0.04 5.84 5.92
vertex 0.02 5.84 5.9
vertex 0.01 5.74 5.88
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex -0.04 5.84 5.92
vertex 0.01 5.74 5.88
vertex -0.05 5.74 5.9
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex -0.05 5.74 5.9
vertex 0.01 5.74 5.88
vertex 0.05 5.71 6.01
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex -0.05 5.74 5.9
vertex 0.05 5.71 6.01
vertex -0.02 5.71 6.02
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex 0.02 5.84 5.9
vertex -0.04 5.84 5.92
vertex -0.01 5.81 6.05
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex 0.02 5.84 5.9
vertex -0.01 5.81 6.05
vertex 0.06 5.81 6.03
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -0.04 5.84 5.92
vertex -0.05 5.74 5.9
vertex -0.02 5.71 6.02
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -0.04 5.84 5.92
vertex -0.02 5.71 6.02
vertex -0.01 5.81 6.05
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex 0.01 5.74 5.88
vertex 0.02 5.84 5.9
vertex 0.06 5.81 6.03
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex 0.01 5.74 5.88
vertex 0.06 5.81 6.03
vertex 0.05 5.71 6.01
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex 0.16 5.63 6.23
vertex 0.23 5.63 6.22
vertex 0.23 5.73 6.24
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex 0.16 5.63 6.23
vertex 0.23 5.73 6.24
vertex 0.17 5.73 6.26
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex 0.13 5.76 6.12
vertex 0.19 5.76 6.1
vertex 0.18 5.67 6.07
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex 0.13 5.76 6.12
vertex 0.18 5.67 6.07
vertex 0.12 5.67 6.09
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex 0.12 5.67 6.09
vertex 0.18 5.67 6.07
vertex 0.23 5.63 6.22
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex 0.12 5.67 6.09
vertex 0.23 5.63 6.22
vertex 0.16 5.63 6.23
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex 0.19 5.76 6.1
vertex 0.13 5.76 6.12
vertex 0.17 5.73 6.26
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex 0.19 5.76 6.1
vertex 0.17 5.73 6.26
vertex 0.23 5.73 6.24
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex 0.13 5.76 6.12
vertex 0.12 5.67 6.09
vertex 0.16 5.63 6.23
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex 0.13 5.76 6.12
vertex 0.16 5.63 6.23
vertex 0.17 5.73 6.26
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex 0.18 5.67 6.07
vertex 0.19 5.76 6.1
vertex 0.23 5.73 6.24
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex 0.18 5.67 6.07
vertex 0.23 5.73 6.24
vertex 0.23 5.63 6.22
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex 0.12 5.71 5.98
vertex 0.19 5.71 5.97
vertex 0.2 5.81 5.99
endloop
endfacet
facet normal 0.27 -0.25 0.93
outer loop
vertex 0.12 5.71 5.98
vertex 0.2 5.81 5.99
vertex 0.13 5.81 6.01
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex 0.09 5.84 5.88
vertex 0.16 5.84 5.86
vertex 0.15 5.74 5.84
endloop
endfacet
facet normal -0.27 0.25 -0.93
outer loop
vertex 0.09 5.84 5.88
vertex 0.15 5.74 5.84
vertex 0.09 5.74 5.86
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex 0.09 5.74 5.86
vertex 0.15 5.74 5.84
vertex 0.19 5.71 5.97
endloop
endfacet
facet normal -0.07 -0.97 -0.24
outer loop
vertex 0.09 5.74 5.86
vertex 0.19 5.71 5.97
vertex 0.12 5.71 5.98
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex 0.16 5.84 5.86
vertex 0.09 5.84 5.88
vertex 0.13 5.81 6.01
endloop
endfacet
facet normal 0.07 0.97 0.24
outer loop
vertex 0.16 5.84 5.86
vertex 0.13 5.81 6.01
vertex 0.2 5.81 5.99
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex 0.09 5.84 5.88
vertex 0.09 5.74 5.86
vertex 0.12 5.71 5.98
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex 0.09 5.84 5.88
vertex 0.12 5.71 5.98
vertex 0.13 5.81 6.01
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex 0.15 5.74 5.84
vertex 0.16 5.84 5.86
vertex 0.2 5.81 5.99
endloop
endfacet
facet normal 0.96 0 -0.28
outer loop
vertex 0.15 5.74 5.84
vertex 0.2 5.81 5.99
vertex 0.19 5.71 5.97
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -7.2 -1 0
vertex -6.89 -1 0
vertex -6.89 -0.69 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -7.2 -1 0
vertex -6.89 -0.69 0
vertex -7.2 -0.69 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -7.2 -0.69 -0.35
vertex -6.89 -0.69 -0.35
vertex -6.89 -1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -7.2 -0.69 -0.35
vertex -6.89 -1 -0.35
vertex -7.2 -1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -7.2 -1 -0.35
vertex -6.89 -1 -0.35
vertex -6.89 -1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -7.2 -1 -0.35
vertex -6.89 -1 0
vertex -7.2 -1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -6.89 -0.69 -0.35
vertex -7.2 -0.69 -0.35
vertex -7.2 -0.69 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -6.89 -0.69 -0.35
vertex -7.2 -0.69 0
vertex -6.89 -0.69 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -7.2 -0.69 -0.35
vertex -7.2 -1 -0.35
vertex -7.2 -1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -7.2 -0.69 -0.35
vertex -7.2 -1 0
vertex -7.2 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -6.89 -1 -0.35
vertex -6.89 -0.69 -0.35
vertex -6.89 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -6.89 -1 -0.35
vertex -6.89 -0.69 0
vertex -6.89 -1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -7.2 -0.66 0
vertex -6.89 -0.66 0
vertex -6.89 -0.35 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -7.2 -0.66 0
vertex -6.89 -0.35 0
vertex -7.2 -0.35 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -7.2 -0.35 -0.35
vertex -6.89 -0.35 -0.35
vertex -6.89 -0.66 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -7.2 -0.35 -0.35
vertex -6.89 -0.66 -0.35
vertex -7.2 -0.66 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -7.2 -0.66 -0.35
vertex -6.89 -0.66 -0.35
vertex -6.89 -0.66 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -7.2 -0.66 -0.35
vertex -6.89 -0.66 0
vertex -7.2 -0.66 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -6.89 -0.35 -0.35
vertex -7.2 -0.35 -0.35
vertex -7.2 -0.35 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -6.89 -0.35 -0.35
vertex -7.2 -0.35 0
vertex -6.89 -0.35 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -7.2 -0.35 -0.35
vertex -7.2 -0.66 -0.35
vertex -7.2 -0.66 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -7.2 -0.35 -0.35
vertex -7.2 -0.66 0
vertex -7.2 -0.35 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -6.89 -0.66 -0.35
vertex -6.89 -0.35 -0.35
vertex -6.89 -0.35 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -6.89 -0.66 -0.35
vertex -6.89 -0.35 0
vertex -6.89 -0.66 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -7.2 -0.32 0
vertex -6.89 -0.32 0
vertex -6.89 -0.01 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -7.2 -0.32 0
vertex -6.89 -0.01 0
vertex -7.2 -0.01 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -7.2 -0.01 -0.35
vertex -6.89 -0.01 -0.35
vertex -6.89 -0.32 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -7.2 -0.01 -0.35
vertex -6.89 -0.32 -0.35
vertex -7.2 -0.32 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -7.2 -0.32 -0.35
vertex -6.89 -0.32 -0.35
vertex -6.89 -0.32 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -7.2 -0.32 -0.35
vertex -6.89 -0.32 0
vertex -7.2 -0.32 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -6.89 -0.01 -0.35
vertex -7.2 -0.01 -0.35
vertex -7.2 -0.01 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -6.89 -0.01 -0.35
vertex -7.2 -0.01 0
vertex -6.89 -0.01 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -7.2 -0.01 -0.35
vertex -7.2 -0.32 -0.35
vertex -7.2 -0.32 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -7.2 -0.01 -0.35
vertex -7.2 -0.32 0
vertex -7.2 -0.01 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -6.89 -0.32 -0.35
vertex -6.89 -0.01 -0.35
vertex -6.89 -0.01 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -6.89 -0.32 -0.35
vertex -6.89 -0.01 0
vertex -6.89 -0.32 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -7.2 0.02 0
vertex -6.89 0.02 0
vertex -6.89 0.33 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -7.2 0.02 0
vertex -6.89 0.33 0
vertex -7.2 0.33 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -7.2 0.33 -0.35
vertex -6.89 0.33 -0.35
vertex -6.89 0.02 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -7.2 0.33 -0.35
vertex -6.89 0.02 -0.35
vertex -7.2 0.02 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -7.2 0.02 -0.35
vertex -6.89 0.02 -0.35
vertex -6.89 0.02 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -7.2 0.02 -0.35
vertex -6.89 0.02 0
vertex -7.2 0.02 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -6.89 0.33 -0.35
vertex -7.2 0.33 -0.35
vertex -7.2 0.33 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -6.89 0.33 -0.35
vertex -7.2 0.33 0
vertex -6.89 0.33 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -7.2 0.33 -0.35
vertex -7.2 0.02 -0.35
vertex -7.2 0.02 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -7.2 0.33 -0.35
vertex -7.2 0.02 0
vertex -7.2 0.33 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -6.89 0.02 -0.35
vertex -6.89 0.33 -0.35
vertex -6.89 0.33 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -6.89 0.02 -0.35
vertex -6.89 0.33 0
vertex -6.89 0.02 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -7.2 0.36 0
vertex -6.89 0.36 0
vertex -6.89 0.67 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -7.2 0.36 0
vertex -6.89 0.67 0
vertex -7.2 0.67 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -7.2 0.67 -0.35
vertex -6.89 0.67 -0.35
vertex -6.89 0.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -7.2 0.67 -0.35
vertex -6.89 0.36 -0.35
vertex -7.2 0.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -7.2 0.36 -0.35
vertex -6.89 0.36 -0.35
vertex -6.89 0.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -7.2 0.36 -0.35
vertex -6.89 0.36 0
vertex -7.2 0.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -6.89 0.67 -0.35
vertex -7.2 0.67 -0.35
vertex -7.2 0.67 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -6.89 0.67 -0.35
vertex -7.2 0.67 0
vertex -6.89 0.67 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -7.2 0.67 -0.35
vertex -7.2 0.36 -0.35
vertex -7.2 0.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -7.2 0.67 -0.35
vertex -7.2 0.36 0
vertex -7.2 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -6.89 0.36 -0.35
vertex -6.89 0.67 -0.35
vertex -6.89 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -6.89 0.36 -0.35
vertex -6.89 0.67 0
vertex -6.89 0.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -6.86 0.36 0
vertex -6.55 0.36 0
vertex -6.55 0.67 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -6.86 0.36 0
vertex -6.55 0.67 0
vertex -6.86 0.67 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.86 0.67 -0.35
vertex -6.55 0.67 -0.35
vertex -6.55 0.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.86 0.67 -0.35
vertex -6.55 0.36 -0.35
vertex -6.86 0.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -6.86 0.36 -0.35
vertex -6.55 0.36 -0.35
vertex -6.55 0.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -6.86 0.36 -0.35
vertex -6.55 0.36 0
vertex -6.86 0.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -6.55 0.67 -0.35
vertex -6.86 0.67 -0.35
vertex -6.86 0.67 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -6.55 0.67 -0.35
vertex -6.86 0.67 0
vertex -6.55 0.67 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -6.86 0.67 -0.35
vertex -6.86 0.36 -0.35
vertex -6.86 0.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -6.86 0.67 -0.35
vertex -6.86 0.36 0
vertex -6.86 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -6.55 0.36 -0.35
vertex -6.55 0.67 -0.35
vertex -6.55 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -6.55 0.36 -0.35
vertex -6.55 0.67 0
vertex -6.55 0.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -6.52 0.36 0
vertex -6.21 0.36 0
vertex -6.21 0.67 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -6.52 0.36 0
vertex -6.21 0.67 0
vertex -6.52 0.67 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.52 0.67 -0.35
vertex -6.21 0.67 -0.35
vertex -6.21 0.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.52 0.67 -0.35
vertex -6.21 0.36 -0.35
vertex -6.52 0.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -6.52 0.36 -0.35
vertex -6.21 0.36 -0.35
vertex -6.21 0.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -6.52 0.36 -0.35
vertex -6.21 0.36 0
vertex -6.52 0.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -6.21 0.67 -0.35
vertex -6.52 0.67 -0.35
vertex -6.52 0.67 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -6.21 0.67 -0.35
vertex -6.52 0.67 0
vertex -6.21 0.67 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -6.52 0.67 -0.35
vertex -6.52 0.36 -0.35
vertex -6.52 0.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -6.52 0.67 -0.35
vertex -6.52 0.36 0
vertex -6.52 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -6.21 0.36 -0.35
vertex -6.21 0.67 -0.35
vertex -6.21 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -6.21 0.36 -0.35
vertex -6.21 0.67 0
vertex -6.21 0.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.84 -1 0
vertex -5.53 -1 0
vertex -5.53 -0.69 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.84 -1 0
vertex -5.53 -0.69 0
vertex -5.84 -0.69 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.84 -0.69 -0.35
vertex -5.53 -0.69 -0.35
vertex -5.53 -1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.84 -0.69 -0.35
vertex -5.53 -1 -0.35
vertex -5.84 -1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.84 -1 -0.35
vertex -5.53 -1 -0.35
vertex -5.53 -1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.84 -1 -0.35
vertex -5.53 -1 0
vertex -5.84 -1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -5.53 -0.69 -0.35
vertex -5.84 -0.69 -0.35
vertex -5.84 -0.69 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -5.53 -0.69 -0.35
vertex -5.84 -0.69 0
vertex -5.53 -0.69 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.84 -0.69 -0.35
vertex -5.84 -1 -0.35
vertex -5.84 -1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.84 -0.69 -0.35
vertex -5.84 -1 0
vertex -5.84 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -5.53 -1 -0.35
vertex -5.53 -0.69 -0.35
vertex -5.53 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -5.53 -1 -0.35
vertex -5.53 -0.69 0
vertex -5.53 -1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.5 -1 0
vertex -5.19 -1 0
vertex -5.19 -0.69 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.5 -1 0
vertex -5.19 -0.69 0
vertex -5.5 -0.69 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.5 -0.69 -0.35
vertex -5.19 -0.69 -0.35
vertex -5.19 -1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.5 -0.69 -0.35
vertex -5.19 -1 -0.35
vertex -5.5 -1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.5 -1 -0.35
vertex -5.19 -1 -0.35
vertex -5.19 -1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.5 -1 -0.35
vertex -5.19 -1 0
vertex -5.5 -1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -5.19 -0.69 -0.35
vertex -5.5 -0.69 -0.35
vertex -5.5 -0.69 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -5.19 -0.69 -0.35
vertex -5.5 -0.69 0
vertex -5.19 -0.69 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.5 -0.69 -0.35
vertex -5.5 -1 -0.35
vertex -5.5 -1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.5 -0.69 -0.35
vertex -5.5 -1 0
vertex -5.5 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -5.19 -1 -0.35
vertex -5.19 -0.69 -0.35
vertex -5.19 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -5.19 -1 -0.35
vertex -5.19 -0.69 0
vertex -5.19 -1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.16 -1 0
vertex -4.85 -1 0
vertex -4.85 -0.69 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.16 -1 0
vertex -4.85 -0.69 0
vertex -5.16 -0.69 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.16 -0.69 -0.35
vertex -4.85 -0.69 -0.35
vertex -4.85 -1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.16 -0.69 -0.35
vertex -4.85 -1 -0.35
vertex -5.16 -1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.16 -1 -0.35
vertex -4.85 -1 -0.35
vertex -4.85 -1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.16 -1 -0.35
vertex -4.85 -1 0
vertex -5.16 -1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.85 -0.69 -0.35
vertex -5.16 -0.69 -0.35
vertex -5.16 -0.69 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.85 -0.69 -0.35
vertex -5.16 -0.69 0
vertex -4.85 -0.69 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.16 -0.69 -0.35
vertex -5.16 -1 -0.35
vertex -5.16 -1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.16 -0.69 -0.35
vertex -5.16 -1 0
vertex -5.16 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.85 -1 -0.35
vertex -4.85 -0.69 -0.35
vertex -4.85 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.85 -1 -0.35
vertex -4.85 -0.69 0
vertex -4.85 -1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.84 -0.66 0
vertex -5.53 -0.66 0
vertex -5.53 -0.35 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.84 -0.66 0
vertex -5.53 -0.35 0
vertex -5.84 -0.35 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.84 -0.35 -0.35
vertex -5.53 -0.35 -0.35
vertex -5.53 -0.66 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.84 -0.35 -0.35
vertex -5.53 -0.66 -0.35
vertex -5.84 -0.66 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.84 -0.66 -0.35
vertex -5.53 -0.66 -0.35
vertex -5.53 -0.66 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.84 -0.66 -0.35
vertex -5.53 -0.66 0
vertex -5.84 -0.66 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -5.53 -0.35 -0.35
vertex -5.84 -0.35 -0.35
vertex -5.84 -0.35 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -5.53 -0.35 -0.35
vertex -5.84 -0.35 0
vertex -5.53 -0.35 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.84 -0.35 -0.35
vertex -5.84 -0.66 -0.35
vertex -5.84 -0.66 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.84 -0.35 -0.35
vertex -5.84 -0.66 0
vertex -5.84 -0.35 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -5.53 -0.66 -0.35
vertex -5.53 -0.35 -0.35
vertex -5.53 -0.35 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -5.53 -0.66 -0.35
vertex -5.53 -0.35 0
vertex -5.53 -0.66 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.16 -0.66 0
vertex -4.85 -0.66 0
vertex -4.85 -0.35 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.16 -0.66 0
vertex -4.85 -0.35 0
vertex -5.16 -0.35 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.16 -0.35 -0.35
vertex -4.85 -0.35 -0.35
vertex -4.85 -0.66 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.16 -0.35 -0.35
vertex -4.85 -0.66 -0.35
vertex -5.16 -0.66 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.16 -0.66 -0.35
vertex -4.85 -0.66 -0.35
vertex -4.85 -0.66 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.16 -0.66 -0.35
vertex -4.85 -0.66 0
vertex -5.16 -0.66 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.85 -0.35 -0.35
vertex -5.16 -0.35 -0.35
vertex -5.16 -0.35 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.85 -0.35 -0.35
vertex -5.16 -0.35 0
vertex -4.85 -0.35 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.16 -0.35 -0.35
vertex -5.16 -0.66 -0.35
vertex -5.16 -0.66 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.16 -0.35 -0.35
vertex -5.16 -0.66 0
vertex -5.16 -0.35 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.85 -0.66 -0.35
vertex -4.85 -0.35 -0.35
vertex -4.85 -0.35 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.85 -0.66 -0.35
vertex -4.85 -0.35 0
vertex -4.85 -0.66 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.84 -0.32 0
vertex -5.53 -0.32 0
vertex -5.53 -0.01 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.84 -0.32 0
vertex -5.53 -0.01 0
vertex -5.84 -0.01 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.84 -0.01 -0.35
vertex -5.53 -0.01 -0.35
vertex -5.53 -0.32 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.84 -0.01 -0.35
vertex -5.53 -0.32 -0.35
vertex -5.84 -0.32 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.84 -0.32 -0.35
vertex -5.53 -0.32 -0.35
vertex -5.53 -0.32 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.84 -0.32 -0.35
vertex -5.53 -0.32 0
vertex -5.84 -0.32 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -5.53 -0.01 -0.35
vertex -5.84 -0.01 -0.35
vertex -5.84 -0.01 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -5.53 -0.01 -0.35
vertex -5.84 -0.01 0
vertex -5.53 -0.01 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.84 -0.01 -0.35
vertex -5.84 -0.32 -0.35
vertex -5.84 -0.32 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.84 -0.01 -0.35
vertex -5.84 -0.32 0
vertex -5.84 -0.01 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -5.53 -0.32 -0.35
vertex -5.53 -0.01 -0.35
vertex -5.53 -0.01 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -5.53 -0.32 -0.35
vertex -5.53 -0.01 0
vertex -5.53 -0.32 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.16 -0.32 0
vertex -4.85 -0.32 0
vertex -4.85 -0.01 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.16 -0.32 0
vertex -4.85 -0.01 0
vertex -5.16 -0.01 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.16 -0.01 -0.35
vertex -4.85 -0.01 -0.35
vertex -4.85 -0.32 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.16 -0.01 -0.35
vertex -4.85 -0.32 -0.35
vertex -5.16 -0.32 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.16 -0.32 -0.35
vertex -4.85 -0.32 -0.35
vertex -4.85 -0.32 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.16 -0.32 -0.35
vertex -4.85 -0.32 0
vertex -5.16 -0.32 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.85 -0.01 -0.35
vertex -5.16 -0.01 -0.35
vertex -5.16 -0.01 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.85 -0.01 -0.35
vertex -5.16 -0.01 0
vertex -4.85 -0.01 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.16 -0.01 -0.35
vertex -5.16 -0.32 -0.35
vertex -5.16 -0.32 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.16 -0.01 -0.35
vertex -5.16 -0.32 0
vertex -5.16 -0.01 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.85 -0.32 -0.35
vertex -4.85 -0.01 -0.35
vertex -4.85 -0.01 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.85 -0.32 -0.35
vertex -4.85 -0.01 0
vertex -4.85 -0.32 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.84 0.02 0
vertex -5.53 0.02 0
vertex -5.53 0.33 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.84 0.02 0
vertex -5.53 0.33 0
vertex -5.84 0.33 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.84 0.33 -0.35
vertex -5.53 0.33 -0.35
vertex -5.53 0.02 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.84 0.33 -0.35
vertex -5.53 0.02 -0.35
vertex -5.84 0.02 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.84 0.02 -0.35
vertex -5.53 0.02 -0.35
vertex -5.53 0.02 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.84 0.02 -0.35
vertex -5.53 0.02 0
vertex -5.84 0.02 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -5.53 0.33 -0.35
vertex -5.84 0.33 -0.35
vertex -5.84 0.33 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -5.53 0.33 -0.35
vertex -5.84 0.33 0
vertex -5.53 0.33 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.84 0.33 -0.35
vertex -5.84 0.02 -0.35
vertex -5.84 0.02 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.84 0.33 -0.35
vertex -5.84 0.02 0
vertex -5.84 0.33 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -5.53 0.02 -0.35
vertex -5.53 0.33 -0.35
vertex -5.53 0.33 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -5.53 0.02 -0.35
vertex -5.53 0.33 0
vertex -5.53 0.02 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.16 0.02 0
vertex -4.85 0.02 0
vertex -4.85 0.33 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.16 0.02 0
vertex -4.85 0.33 0
vertex -5.16 0.33 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.16 0.33 -0.35
vertex -4.85 0.33 -0.35
vertex -4.85 0.02 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.16 0.33 -0.35
vertex -4.85 0.02 -0.35
vertex -5.16 0.02 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.16 0.02 -0.35
vertex -4.85 0.02 -0.35
vertex -4.85 0.02 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.16 0.02 -0.35
vertex -4.85 0.02 0
vertex -5.16 0.02 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.85 0.33 -0.35
vertex -5.16 0.33 -0.35
vertex -5.16 0.33 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.85 0.33 -0.35
vertex -5.16 0.33 0
vertex -4.85 0.33 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.16 0.33 -0.35
vertex -5.16 0.02 -0.35
vertex -5.16 0.02 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.16 0.33 -0.35
vertex -5.16 0.02 0
vertex -5.16 0.33 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.85 0.02 -0.35
vertex -4.85 0.33 -0.35
vertex -4.85 0.33 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.85 0.02 -0.35
vertex -4.85 0.33 0
vertex -4.85 0.02 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.84 0.36 0
vertex -5.53 0.36 0
vertex -5.53 0.67 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.84 0.36 0
vertex -5.53 0.67 0
vertex -5.84 0.67 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.84 0.67 -0.35
vertex -5.53 0.67 -0.35
vertex -5.53 0.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.84 0.67 -0.35
vertex -5.53 0.36 -0.35
vertex -5.84 0.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.84 0.36 -0.35
vertex -5.53 0.36 -0.35
vertex -5.53 0.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.84 0.36 -0.35
vertex -5.53 0.36 0
vertex -5.84 0.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -5.53 0.67 -0.35
vertex -5.84 0.67 -0.35
vertex -5.84 0.67 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -5.53 0.67 -0.35
vertex -5.84 0.67 0
vertex -5.53 0.67 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.84 0.67 -0.35
vertex -5.84 0.36 -0.35
vertex -5.84 0.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.84 0.67 -0.35
vertex -5.84 0.36 0
vertex -5.84 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -5.53 0.36 -0.35
vertex -5.53 0.67 -0.35
vertex -5.53 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -5.53 0.36 -0.35
vertex -5.53 0.67 0
vertex -5.53 0.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.5 0.36 0
vertex -5.19 0.36 0
vertex -5.19 0.67 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.5 0.36 0
vertex -5.19 0.67 0
vertex -5.5 0.67 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.5 0.67 -0.35
vertex -5.19 0.67 -0.35
vertex -5.19 0.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.5 0.67 -0.35
vertex -5.19 0.36 -0.35
vertex -5.5 0.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.5 0.36 -0.35
vertex -5.19 0.36 -0.35
vertex -5.19 0.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.5 0.36 -0.35
vertex -5.19 0.36 0
vertex -5.5 0.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -5.19 0.67 -0.35
vertex -5.5 0.67 -0.35
vertex -5.5 0.67 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -5.19 0.67 -0.35
vertex -5.5 0.67 0
vertex -5.19 0.67 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.5 0.67 -0.35
vertex -5.5 0.36 -0.35
vertex -5.5 0.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.5 0.67 -0.35
vertex -5.5 0.36 0
vertex -5.5 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -5.19 0.36 -0.35
vertex -5.19 0.67 -0.35
vertex -5.19 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -5.19 0.36 -0.35
vertex -5.19 0.67 0
vertex -5.19 0.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.16 0.36 0
vertex -4.85 0.36 0
vertex -4.85 0.67 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.16 0.36 0
vertex -4.85 0.67 0
vertex -5.16 0.67 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.16 0.67 -0.35
vertex -4.85 0.67 -0.35
vertex -4.85 0.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.16 0.67 -0.35
vertex -4.85 0.36 -0.35
vertex -5.16 0.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.16 0.36 -0.35
vertex -4.85 0.36 -0.35
vertex -4.85 0.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.16 0.36 -0.35
vertex -4.85 0.36 0
vertex -5.16 0.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.85 0.67 -0.35
vertex -5.16 0.67 -0.35
vertex -5.16 0.67 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.85 0.67 -0.35
vertex -5.16 0.67 0
vertex -4.85 0.67 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.16 0.67 -0.35
vertex -5.16 0.36 -0.35
vertex -5.16 0.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.16 0.67 -0.35
vertex -5.16 0.36 0
vertex -5.16 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.85 0.36 -0.35
vertex -4.85 0.67 -0.35
vertex -4.85 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.85 0.36 -0.35
vertex -4.85 0.67 0
vertex -4.85 0.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.48 -1 0
vertex -4.17 -1 0
vertex -4.17 -0.69 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.48 -1 0
vertex -4.17 -0.69 0
vertex -4.48 -0.69 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.48 -0.69 -0.35
vertex -4.17 -0.69 -0.35
vertex -4.17 -1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.48 -0.69 -0.35
vertex -4.17 -1 -0.35
vertex -4.48 -1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.48 -1 -0.35
vertex -4.17 -1 -0.35
vertex -4.17 -1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.48 -1 -0.35
vertex -4.17 -1 0
vertex -4.48 -1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.17 -0.69 -0.35
vertex -4.48 -0.69 -0.35
vertex -4.48 -0.69 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.17 -0.69 -0.35
vertex -4.48 -0.69 0
vertex -4.17 -0.69 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.48 -0.69 -0.35
vertex -4.48 -1 -0.35
vertex -4.48 -1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.48 -0.69 -0.35
vertex -4.48 -1 0
vertex -4.48 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.17 -1 -0.35
vertex -4.17 -0.69 -0.35
vertex -4.17 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.17 -1 -0.35
vertex -4.17 -0.69 0
vertex -4.17 -1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.14 -1 0
vertex -3.83 -1 0
vertex -3.83 -0.69 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.14 -1 0
vertex -3.83 -0.69 0
vertex -4.14 -0.69 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.14 -0.69 -0.35
vertex -3.83 -0.69 -0.35
vertex -3.83 -1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.14 -0.69 -0.35
vertex -3.83 -1 -0.35
vertex -4.14 -1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.14 -1 -0.35
vertex -3.83 -1 -0.35
vertex -3.83 -1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.14 -1 -0.35
vertex -3.83 -1 0
vertex -4.14 -1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.83 -0.69 -0.35
vertex -4.14 -0.69 -0.35
vertex -4.14 -0.69 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.83 -0.69 -0.35
vertex -4.14 -0.69 0
vertex -3.83 -0.69 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.14 -0.69 -0.35
vertex -4.14 -1 -0.35
vertex -4.14 -1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.14 -0.69 -0.35
vertex -4.14 -1 0
vertex -4.14 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.83 -1 -0.35
vertex -3.83 -0.69 -0.35
vertex -3.83 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.83 -1 -0.35
vertex -3.83 -0.69 0
vertex -3.83 -1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.8 -1 0
vertex -3.49 -1 0
vertex -3.49 -0.69 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.8 -1 0
vertex -3.49 -0.69 0
vertex -3.8 -0.69 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.8 -0.69 -0.35
vertex -3.49 -0.69 -0.35
vertex -3.49 -1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.8 -0.69 -0.35
vertex -3.49 -1 -0.35
vertex -3.8 -1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.8 -1 -0.35
vertex -3.49 -1 -0.35
vertex -3.49 -1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.8 -1 -0.35
vertex -3.49 -1 0
vertex -3.8 -1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.49 -0.69 -0.35
vertex -3.8 -0.69 -0.35
vertex -3.8 -0.69 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.49 -0.69 -0.35
vertex -3.8 -0.69 0
vertex -3.49 -0.69 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.8 -0.69 -0.35
vertex -3.8 -1 -0.35
vertex -3.8 -1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.8 -0.69 -0.35
vertex -3.8 -1 0
vertex -3.8 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.49 -1 -0.35
vertex -3.49 -0.69 -0.35
vertex -3.49 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.49 -1 -0.35
vertex -3.49 -0.69 0
vertex -3.49 -1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.48 -0.66 0
vertex -4.17 -0.66 0
vertex -4.17 -0.35 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.48 -0.66 0
vertex -4.17 -0.35 0
vertex -4.48 -0.35 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.48 -0.35 -0.35
vertex -4.17 -0.35 -0.35
vertex -4.17 -0.66 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.48 -0.35 -0.35
vertex -4.17 -0.66 -0.35
vertex -4.48 -0.66 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.48 -0.66 -0.35
vertex -4.17 -0.66 -0.35
vertex -4.17 -0.66 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.48 -0.66 -0.35
vertex -4.17 -0.66 0
vertex -4.48 -0.66 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.17 -0.35 -0.35
vertex -4.48 -0.35 -0.35
vertex -4.48 -0.35 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.17 -0.35 -0.35
vertex -4.48 -0.35 0
vertex -4.17 -0.35 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.48 -0.35 -0.35
vertex -4.48 -0.66 -0.35
vertex -4.48 -0.66 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.48 -0.35 -0.35
vertex -4.48 -0.66 0
vertex -4.48 -0.35 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.17 -0.66 -0.35
vertex -4.17 -0.35 -0.35
vertex -4.17 -0.35 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.17 -0.66 -0.35
vertex -4.17 -0.35 0
vertex -4.17 -0.66 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.8 -0.66 0
vertex -3.49 -0.66 0
vertex -3.49 -0.35 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.8 -0.66 0
vertex -3.49 -0.35 0
vertex -3.8 -0.35 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.8 -0.35 -0.35
vertex -3.49 -0.35 -0.35
vertex -3.49 -0.66 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.8 -0.35 -0.35
vertex -3.49 -0.66 -0.35
vertex -3.8 -0.66 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.8 -0.66 -0.35
vertex -3.49 -0.66 -0.35
vertex -3.49 -0.66 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.8 -0.66 -0.35
vertex -3.49 -0.66 0
vertex -3.8 -0.66 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.49 -0.35 -0.35
vertex -3.8 -0.35 -0.35
vertex -3.8 -0.35 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.49 -0.35 -0.35
vertex -3.8 -0.35 0
vertex -3.49 -0.35 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.8 -0.35 -0.35
vertex -3.8 -0.66 -0.35
vertex -3.8 -0.66 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.8 -0.35 -0.35
vertex -3.8 -0.66 0
vertex -3.8 -0.35 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.49 -0.66 -0.35
vertex -3.49 -0.35 -0.35
vertex -3.49 -0.35 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.49 -0.66 -0.35
vertex -3.49 -0.35 0
vertex -3.49 -0.66 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.48 -0.32 0
vertex -4.17 -0.32 0
vertex -4.17 -0.01 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.48 -0.32 0
vertex -4.17 -0.01 0
vertex -4.48 -0.01 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.48 -0.01 -0.35
vertex -4.17 -0.01 -0.35
vertex -4.17 -0.32 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.48 -0.01 -0.35
vertex -4.17 -0.32 -0.35
vertex -4.48 -0.32 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.48 -0.32 -0.35
vertex -4.17 -0.32 -0.35
vertex -4.17 -0.32 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.48 -0.32 -0.35
vertex -4.17 -0.32 0
vertex -4.48 -0.32 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.17 -0.01 -0.35
vertex -4.48 -0.01 -0.35
vertex -4.48 -0.01 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.17 -0.01 -0.35
vertex -4.48 -0.01 0
vertex -4.17 -0.01 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.48 -0.01 -0.35
vertex -4.48 -0.32 -0.35
vertex -4.48 -0.32 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.48 -0.01 -0.35
vertex -4.48 -0.32 0
vertex -4.48 -0.01 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.17 -0.32 -0.35
vertex -4.17 -0.01 -0.35
vertex -4.17 -0.01 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.17 -0.32 -0.35
vertex -4.17 -0.01 0
vertex -4.17 -0.32 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.8 -0.32 0
vertex -3.49 -0.32 0
vertex -3.49 -0.01 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.8 -0.32 0
vertex -3.49 -0.01 0
vertex -3.8 -0.01 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.8 -0.01 -0.35
vertex -3.49 -0.01 -0.35
vertex -3.49 -0.32 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.8 -0.01 -0.35
vertex -3.49 -0.32 -0.35
vertex -3.8 -0.32 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.8 -0.32 -0.35
vertex -3.49 -0.32 -0.35
vertex -3.49 -0.32 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.8 -0.32 -0.35
vertex -3.49 -0.32 0
vertex -3.8 -0.32 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.49 -0.01 -0.35
vertex -3.8 -0.01 -0.35
vertex -3.8 -0.01 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.49 -0.01 -0.35
vertex -3.8 -0.01 0
vertex -3.49 -0.01 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.8 -0.01 -0.35
vertex -3.8 -0.32 -0.35
vertex -3.8 -0.32 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.8 -0.01 -0.35
vertex -3.8 -0.32 0
vertex -3.8 -0.01 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.49 -0.32 -0.35
vertex -3.49 -0.01 -0.35
vertex -3.49 -0.01 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.49 -0.32 -0.35
vertex -3.49 -0.01 0
vertex -3.49 -0.32 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.48 0.02 0
vertex -4.17 0.02 0
vertex -4.17 0.33 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.48 0.02 0
vertex -4.17 0.33 0
vertex -4.48 0.33 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.48 0.33 -0.35
vertex -4.17 0.33 -0.35
vertex -4.17 0.02 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.48 0.33 -0.35
vertex -4.17 0.02 -0.35
vertex -4.48 0.02 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.48 0.02 -0.35
vertex -4.17 0.02 -0.35
vertex -4.17 0.02 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.48 0.02 -0.35
vertex -4.17 0.02 0
vertex -4.48 0.02 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.17 0.33 -0.35
vertex -4.48 0.33 -0.35
vertex -4.48 0.33 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.17 0.33 -0.35
vertex -4.48 0.33 0
vertex -4.17 0.33 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.48 0.33 -0.35
vertex -4.48 0.02 -0.35
vertex -4.48 0.02 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.48 0.33 -0.35
vertex -4.48 0.02 0
vertex -4.48 0.33 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.17 0.02 -0.35
vertex -4.17 0.33 -0.35
vertex -4.17 0.33 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.17 0.02 -0.35
vertex -4.17 0.33 0
vertex -4.17 0.02 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.8 0.02 0
vertex -3.49 0.02 0
vertex -3.49 0.33 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.8 0.02 0
vertex -3.49 0.33 0
vertex -3.8 0.33 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.8 0.33 -0.35
vertex -3.49 0.33 -0.35
vertex -3.49 0.02 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.8 0.33 -0.35
vertex -3.49 0.02 -0.35
vertex -3.8 0.02 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.8 0.02 -0.35
vertex -3.49 0.02 -0.35
vertex -3.49 0.02 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.8 0.02 -0.35
vertex -3.49 0.02 0
vertex -3.8 0.02 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.49 0.33 -0.35
vertex -3.8 0.33 -0.35
vertex -3.8 0.33 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.49 0.33 -0.35
vertex -3.8 0.33 0
vertex -3.49 0.33 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.8 0.33 -0.35
vertex -3.8 0.02 -0.35
vertex -3.8 0.02 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.8 0.33 -0.35
vertex -3.8 0.02 0
vertex -3.8 0.33 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.49 0.02 -0.35
vertex -3.49 0.33 -0.35
vertex -3.49 0.33 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.49 0.02 -0.35
vertex -3.49 0.33 0
vertex -3.49 0.02 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.48 0.36 0
vertex -4.17 0.36 0
vertex -4.17 0.67 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.48 0.36 0
vertex -4.17 0.67 0
vertex -4.48 0.67 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.48 0.67 -0.35
vertex -4.17 0.67 -0.35
vertex -4.17 0.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.48 0.67 -0.35
vertex -4.17 0.36 -0.35
vertex -4.48 0.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.48 0.36 -0.35
vertex -4.17 0.36 -0.35
vertex -4.17 0.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.48 0.36 -0.35
vertex -4.17 0.36 0
vertex -4.48 0.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.17 0.67 -0.35
vertex -4.48 0.67 -0.35
vertex -4.48 0.67 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.17 0.67 -0.35
vertex -4.48 0.67 0
vertex -4.17 0.67 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.48 0.67 -0.35
vertex -4.48 0.36 -0.35
vertex -4.48 0.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.48 0.67 -0.35
vertex -4.48 0.36 0
vertex -4.48 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.17 0.36 -0.35
vertex -4.17 0.67 -0.35
vertex -4.17 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.17 0.36 -0.35
vertex -4.17 0.67 0
vertex -4.17 0.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.14 0.36 0
vertex -3.83 0.36 0
vertex -3.83 0.67 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.14 0.36 0
vertex -3.83 0.67 0
vertex -4.14 0.67 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.14 0.67 -0.35
vertex -3.83 0.67 -0.35
vertex -3.83 0.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.14 0.67 -0.35
vertex -3.83 0.36 -0.35
vertex -4.14 0.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.14 0.36 -0.35
vertex -3.83 0.36 -0.35
vertex -3.83 0.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.14 0.36 -0.35
vertex -3.83 0.36 0
vertex -4.14 0.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.83 0.67 -0.35
vertex -4.14 0.67 -0.35
vertex -4.14 0.67 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.83 0.67 -0.35
vertex -4.14 0.67 0
vertex -3.83 0.67 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.14 0.67 -0.35
vertex -4.14 0.36 -0.35
vertex -4.14 0.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.14 0.67 -0.35
vertex -4.14 0.36 0
vertex -4.14 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.83 0.36 -0.35
vertex -3.83 0.67 -0.35
vertex -3.83 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.83 0.36 -0.35
vertex -3.83 0.67 0
vertex -3.83 0.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.8 0.36 0
vertex -3.49 0.36 0
vertex -3.49 0.67 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.8 0.36 0
vertex -3.49 0.67 0
vertex -3.8 0.67 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.8 0.67 -0.35
vertex -3.49 0.67 -0.35
vertex -3.49 0.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.8 0.67 -0.35
vertex -3.49 0.36 -0.35
vertex -3.8 0.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.8 0.36 -0.35
vertex -3.49 0.36 -0.35
vertex -3.49 0.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.8 0.36 -0.35
vertex -3.49 0.36 0
vertex -3.8 0.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.49 0.67 -0.35
vertex -3.8 0.67 -0.35
vertex -3.8 0.67 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.49 0.67 -0.35
vertex -3.8 0.67 0
vertex -3.49 0.67 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.8 0.67 -0.35
vertex -3.8 0.36 -0.35
vertex -3.8 0.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.8 0.67 -0.35
vertex -3.8 0.36 0
vertex -3.8 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.49 0.36 -0.35
vertex -3.49 0.67 -0.35
vertex -3.49 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.49 0.36 -0.35
vertex -3.49 0.67 0
vertex -3.49 0.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.12 -1 0
vertex -2.81 -1 0
vertex -2.81 -0.69 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.12 -1 0
vertex -2.81 -0.69 0
vertex -3.12 -0.69 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.12 -0.69 -0.35
vertex -2.81 -0.69 -0.35
vertex -2.81 -1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.12 -0.69 -0.35
vertex -2.81 -1 -0.35
vertex -3.12 -1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.12 -1 -0.35
vertex -2.81 -1 -0.35
vertex -2.81 -1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.12 -1 -0.35
vertex -2.81 -1 0
vertex -3.12 -1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.81 -0.69 -0.35
vertex -3.12 -0.69 -0.35
vertex -3.12 -0.69 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.81 -0.69 -0.35
vertex -3.12 -0.69 0
vertex -2.81 -0.69 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.12 -0.69 -0.35
vertex -3.12 -1 -0.35
vertex -3.12 -1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.12 -0.69 -0.35
vertex -3.12 -1 0
vertex -3.12 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.81 -1 -0.35
vertex -2.81 -0.69 -0.35
vertex -2.81 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.81 -1 -0.35
vertex -2.81 -0.69 0
vertex -2.81 -1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.44 -1 0
vertex -2.13 -1 0
vertex -2.13 -0.69 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.44 -1 0
vertex -2.13 -0.69 0
vertex -2.44 -0.69 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.44 -0.69 -0.35
vertex -2.13 -0.69 -0.35
vertex -2.13 -1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.44 -0.69 -0.35
vertex -2.13 -1 -0.35
vertex -2.44 -1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.44 -1 -0.35
vertex -2.13 -1 -0.35
vertex -2.13 -1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.44 -1 -0.35
vertex -2.13 -1 0
vertex -2.44 -1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.13 -0.69 -0.35
vertex -2.44 -0.69 -0.35
vertex -2.44 -0.69 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.13 -0.69 -0.35
vertex -2.44 -0.69 0
vertex -2.13 -0.69 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.44 -0.69 -0.35
vertex -2.44 -1 -0.35
vertex -2.44 -1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.44 -0.69 -0.35
vertex -2.44 -1 0
vertex -2.44 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.13 -1 -0.35
vertex -2.13 -0.69 -0.35
vertex -2.13 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.13 -1 -0.35
vertex -2.13 -0.69 0
vertex -2.13 -1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.12 -0.66 0
vertex -2.81 -0.66 0
vertex -2.81 -0.35 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.12 -0.66 0
vertex -2.81 -0.35 0
vertex -3.12 -0.35 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.12 -0.35 -0.35
vertex -2.81 -0.35 -0.35
vertex -2.81 -0.66 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.12 -0.35 -0.35
vertex -2.81 -0.66 -0.35
vertex -3.12 -0.66 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.12 -0.66 -0.35
vertex -2.81 -0.66 -0.35
vertex -2.81 -0.66 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.12 -0.66 -0.35
vertex -2.81 -0.66 0
vertex -3.12 -0.66 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.81 -0.35 -0.35
vertex -3.12 -0.35 -0.35
vertex -3.12 -0.35 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.81 -0.35 -0.35
vertex -3.12 -0.35 0
vertex -2.81 -0.35 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.12 -0.35 -0.35
vertex -3.12 -0.66 -0.35
vertex -3.12 -0.66 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.12 -0.35 -0.35
vertex -3.12 -0.66 0
vertex -3.12 -0.35 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.81 -0.66 -0.35
vertex -2.81 -0.35 -0.35
vertex -2.81 -0.35 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.81 -0.66 -0.35
vertex -2.81 -0.35 0
vertex -2.81 -0.66 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.44 -0.66 0
vertex -2.13 -0.66 0
vertex -2.13 -0.35 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.44 -0.66 0
vertex -2.13 -0.35 0
vertex -2.44 -0.35 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.44 -0.35 -0.35
vertex -2.13 -0.35 -0.35
vertex -2.13 -0.66 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.44 -0.35 -0.35
vertex -2.13 -0.66 -0.35
vertex -2.44 -0.66 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.44 -0.66 -0.35
vertex -2.13 -0.66 -0.35
vertex -2.13 -0.66 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.44 -0.66 -0.35
vertex -2.13 -0.66 0
vertex -2.44 -0.66 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.13 -0.35 -0.35
vertex -2.44 -0.35 -0.35
vertex -2.44 -0.35 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.13 -0.35 -0.35
vertex -2.44 -0.35 0
vertex -2.13 -0.35 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.44 -0.35 -0.35
vertex -2.44 -0.66 -0.35
vertex -2.44 -0.66 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.44 -0.35 -0.35
vertex -2.44 -0.66 0
vertex -2.44 -0.35 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.13 -0.66 -0.35
vertex -2.13 -0.35 -0.35
vertex -2.13 -0.35 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.13 -0.66 -0.35
vertex -2.13 -0.35 0
vertex -2.13 -0.66 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.12 -0.32 0
vertex -2.81 -0.32 0
vertex -2.81 -0.01 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.12 -0.32 0
vertex -2.81 -0.01 0
vertex -3.12 -0.01 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.12 -0.01 -0.35
vertex -2.81 -0.01 -0.35
vertex -2.81 -0.32 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.12 -0.01 -0.35
vertex -2.81 -0.32 -0.35
vertex -3.12 -0.32 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.12 -0.32 -0.35
vertex -2.81 -0.32 -0.35
vertex -2.81 -0.32 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.12 -0.32 -0.35
vertex -2.81 -0.32 0
vertex -3.12 -0.32 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.81 -0.01 -0.35
vertex -3.12 -0.01 -0.35
vertex -3.12 -0.01 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.81 -0.01 -0.35
vertex -3.12 -0.01 0
vertex -2.81 -0.01 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.12 -0.01 -0.35
vertex -3.12 -0.32 -0.35
vertex -3.12 -0.32 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.12 -0.01 -0.35
vertex -3.12 -0.32 0
vertex -3.12 -0.01 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.81 -0.32 -0.35
vertex -2.81 -0.01 -0.35
vertex -2.81 -0.01 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.81 -0.32 -0.35
vertex -2.81 -0.01 0
vertex -2.81 -0.32 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.78 -0.32 0
vertex -2.47 -0.32 0
vertex -2.47 -0.01 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.78 -0.32 0
vertex -2.47 -0.01 0
vertex -2.78 -0.01 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.78 -0.01 -0.35
vertex -2.47 -0.01 -0.35
vertex -2.47 -0.32 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.78 -0.01 -0.35
vertex -2.47 -0.32 -0.35
vertex -2.78 -0.32 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.78 -0.32 -0.35
vertex -2.47 -0.32 -0.35
vertex -2.47 -0.32 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.78 -0.32 -0.35
vertex -2.47 -0.32 0
vertex -2.78 -0.32 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.47 -0.01 -0.35
vertex -2.78 -0.01 -0.35
vertex -2.78 -0.01 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.47 -0.01 -0.35
vertex -2.78 -0.01 0
vertex -2.47 -0.01 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.78 -0.01 -0.35
vertex -2.78 -0.32 -0.35
vertex -2.78 -0.32 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.78 -0.01 -0.35
vertex -2.78 -0.32 0
vertex -2.78 -0.01 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.47 -0.32 -0.35
vertex -2.47 -0.01 -0.35
vertex -2.47 -0.01 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.47 -0.32 -0.35
vertex -2.47 -0.01 0
vertex -2.47 -0.32 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.12 0.02 0
vertex -2.81 0.02 0
vertex -2.81 0.33 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.12 0.02 0
vertex -2.81 0.33 0
vertex -3.12 0.33 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.12 0.33 -0.35
vertex -2.81 0.33 -0.35
vertex -2.81 0.02 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.12 0.33 -0.35
vertex -2.81 0.02 -0.35
vertex -3.12 0.02 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.12 0.02 -0.35
vertex -2.81 0.02 -0.35
vertex -2.81 0.02 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.12 0.02 -0.35
vertex -2.81 0.02 0
vertex -3.12 0.02 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.81 0.33 -0.35
vertex -3.12 0.33 -0.35
vertex -3.12 0.33 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.81 0.33 -0.35
vertex -3.12 0.33 0
vertex -2.81 0.33 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.12 0.33 -0.35
vertex -3.12 0.02 -0.35
vertex -3.12 0.02 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.12 0.33 -0.35
vertex -3.12 0.02 0
vertex -3.12 0.33 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.81 0.02 -0.35
vertex -2.81 0.33 -0.35
vertex -2.81 0.33 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.81 0.02 -0.35
vertex -2.81 0.33 0
vertex -2.81 0.02 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.44 0.02 0
vertex -2.13 0.02 0
vertex -2.13 0.33 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.44 0.02 0
vertex -2.13 0.33 0
vertex -2.44 0.33 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.44 0.33 -0.35
vertex -2.13 0.33 -0.35
vertex -2.13 0.02 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.44 0.33 -0.35
vertex -2.13 0.02 -0.35
vertex -2.44 0.02 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.44 0.02 -0.35
vertex -2.13 0.02 -0.35
vertex -2.13 0.02 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.44 0.02 -0.35
vertex -2.13 0.02 0
vertex -2.44 0.02 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.13 0.33 -0.35
vertex -2.44 0.33 -0.35
vertex -2.44 0.33 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.13 0.33 -0.35
vertex -2.44 0.33 0
vertex -2.13 0.33 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.44 0.33 -0.35
vertex -2.44 0.02 -0.35
vertex -2.44 0.02 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.44 0.33 -0.35
vertex -2.44 0.02 0
vertex -2.44 0.33 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.13 0.02 -0.35
vertex -2.13 0.33 -0.35
vertex -2.13 0.33 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.13 0.02 -0.35
vertex -2.13 0.33 0
vertex -2.13 0.02 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.12 0.36 0
vertex -2.81 0.36 0
vertex -2.81 0.67 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.12 0.36 0
vertex -2.81 0.67 0
vertex -3.12 0.67 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.12 0.67 -0.35
vertex -2.81 0.67 -0.35
vertex -2.81 0.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.12 0.67 -0.35
vertex -2.81 0.36 -0.35
vertex -3.12 0.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.12 0.36 -0.35
vertex -2.81 0.36 -0.35
vertex -2.81 0.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.12 0.36 -0.35
vertex -2.81 0.36 0
vertex -3.12 0.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.81 0.67 -0.35
vertex -3.12 0.67 -0.35
vertex -3.12 0.67 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.81 0.67 -0.35
vertex -3.12 0.67 0
vertex -2.81 0.67 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.12 0.67 -0.35
vertex -3.12 0.36 -0.35
vertex -3.12 0.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.12 0.67 -0.35
vertex -3.12 0.36 0
vertex -3.12 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.81 0.36 -0.35
vertex -2.81 0.67 -0.35
vertex -2.81 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.81 0.36 -0.35
vertex -2.81 0.67 0
vertex -2.81 0.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.44 0.36 0
vertex -2.13 0.36 0
vertex -2.13 0.67 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.44 0.36 0
vertex -2.13 0.67 0
vertex -2.44 0.67 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.44 0.67 -0.35
vertex -2.13 0.67 -0.35
vertex -2.13 0.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.44 0.67 -0.35
vertex -2.13 0.36 -0.35
vertex -2.44 0.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.44 0.36 -0.35
vertex -2.13 0.36 -0.35
vertex -2.13 0.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.44 0.36 -0.35
vertex -2.13 0.36 0
vertex -2.44 0.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.13 0.67 -0.35
vertex -2.44 0.67 -0.35
vertex -2.44 0.67 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.13 0.67 -0.35
vertex -2.44 0.67 0
vertex -2.13 0.67 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.44 0.67 -0.35
vertex -2.44 0.36 -0.35
vertex -2.44 0.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.44 0.67 -0.35
vertex -2.44 0.36 0
vertex -2.44 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.13 0.36 -0.35
vertex -2.13 0.67 -0.35
vertex -2.13 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.13 0.36 -0.35
vertex -2.13 0.67 0
vertex -2.13 0.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.4 -1 0
vertex -0.09 -1 0
vertex -0.09 -0.69 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.4 -1 0
vertex -0.09 -0.69 0
vertex -0.4 -0.69 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.4 -0.69 -0.35
vertex -0.09 -0.69 -0.35
vertex -0.09 -1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.4 -0.69 -0.35
vertex -0.09 -1 -0.35
vertex -0.4 -1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.4 -1 -0.35
vertex -0.09 -1 -0.35
vertex -0.09 -1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.4 -1 -0.35
vertex -0.09 -1 0
vertex -0.4 -1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.09 -0.69 -0.35
vertex -0.4 -0.69 -0.35
vertex -0.4 -0.69 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.09 -0.69 -0.35
vertex -0.4 -0.69 0
vertex -0.09 -0.69 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.4 -0.69 -0.35
vertex -0.4 -1 -0.35
vertex -0.4 -1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.4 -0.69 -0.35
vertex -0.4 -1 0
vertex -0.4 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -0.09 -1 -0.35
vertex -0.09 -0.69 -0.35
vertex -0.09 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -0.09 -1 -0.35
vertex -0.09 -0.69 0
vertex -0.09 -1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.06 -1 0
vertex 0.25 -1 0
vertex 0.25 -0.69 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.06 -1 0
vertex 0.25 -0.69 0
vertex -0.06 -0.69 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.06 -0.69 -0.35
vertex 0.25 -0.69 -0.35
vertex 0.25 -1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.06 -0.69 -0.35
vertex 0.25 -1 -0.35
vertex -0.06 -1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.06 -1 -0.35
vertex 0.25 -1 -0.35
vertex 0.25 -1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.06 -1 -0.35
vertex 0.25 -1 0
vertex -0.06 -1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.25 -0.69 -0.35
vertex -0.06 -0.69 -0.35
vertex -0.06 -0.69 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.25 -0.69 -0.35
vertex -0.06 -0.69 0
vertex 0.25 -0.69 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.06 -0.69 -0.35
vertex -0.06 -1 -0.35
vertex -0.06 -1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.06 -0.69 -0.35
vertex -0.06 -1 0
vertex -0.06 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.25 -1 -0.35
vertex 0.25 -0.69 -0.35
vertex 0.25 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.25 -1 -0.35
vertex 0.25 -0.69 0
vertex 0.25 -1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.28 -1 0
vertex 0.59 -1 0
vertex 0.59 -0.69 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.28 -1 0
vertex 0.59 -0.69 0
vertex 0.28 -0.69 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.28 -0.69 -0.35
vertex 0.59 -0.69 -0.35
vertex 0.59 -1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.28 -0.69 -0.35
vertex 0.59 -1 -0.35
vertex 0.28 -1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.28 -1 -0.35
vertex 0.59 -1 -0.35
vertex 0.59 -1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.28 -1 -0.35
vertex 0.59 -1 0
vertex 0.28 -1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.59 -0.69 -0.35
vertex 0.28 -0.69 -0.35
vertex 0.28 -0.69 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.59 -0.69 -0.35
vertex 0.28 -0.69 0
vertex 0.59 -0.69 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.28 -0.69 -0.35
vertex 0.28 -1 -0.35
vertex 0.28 -1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.28 -0.69 -0.35
vertex 0.28 -1 0
vertex 0.28 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.59 -1 -0.35
vertex 0.59 -0.69 -0.35
vertex 0.59 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.59 -1 -0.35
vertex 0.59 -0.69 0
vertex 0.59 -1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.06 -0.66 0
vertex 0.25 -0.66 0
vertex 0.25 -0.35 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.06 -0.66 0
vertex 0.25 -0.35 0
vertex -0.06 -0.35 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.06 -0.35 -0.35
vertex 0.25 -0.35 -0.35
vertex 0.25 -0.66 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.06 -0.35 -0.35
vertex 0.25 -0.66 -0.35
vertex -0.06 -0.66 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.06 -0.66 -0.35
vertex 0.25 -0.66 -0.35
vertex 0.25 -0.66 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.06 -0.66 -0.35
vertex 0.25 -0.66 0
vertex -0.06 -0.66 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.25 -0.35 -0.35
vertex -0.06 -0.35 -0.35
vertex -0.06 -0.35 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.25 -0.35 -0.35
vertex -0.06 -0.35 0
vertex 0.25 -0.35 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.06 -0.35 -0.35
vertex -0.06 -0.66 -0.35
vertex -0.06 -0.66 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.06 -0.35 -0.35
vertex -0.06 -0.66 0
vertex -0.06 -0.35 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.25 -0.66 -0.35
vertex 0.25 -0.35 -0.35
vertex 0.25 -0.35 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.25 -0.66 -0.35
vertex 0.25 -0.35 0
vertex 0.25 -0.66 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.06 -0.32 0
vertex 0.25 -0.32 0
vertex 0.25 -0.01 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.06 -0.32 0
vertex 0.25 -0.01 0
vertex -0.06 -0.01 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.06 -0.01 -0.35
vertex 0.25 -0.01 -0.35
vertex 0.25 -0.32 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.06 -0.01 -0.35
vertex 0.25 -0.32 -0.35
vertex -0.06 -0.32 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.06 -0.32 -0.35
vertex 0.25 -0.32 -0.35
vertex 0.25 -0.32 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.06 -0.32 -0.35
vertex 0.25 -0.32 0
vertex -0.06 -0.32 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.25 -0.01 -0.35
vertex -0.06 -0.01 -0.35
vertex -0.06 -0.01 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.25 -0.01 -0.35
vertex -0.06 -0.01 0
vertex 0.25 -0.01 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.06 -0.01 -0.35
vertex -0.06 -0.32 -0.35
vertex -0.06 -0.32 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.06 -0.01 -0.35
vertex -0.06 -0.32 0
vertex -0.06 -0.01 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.25 -0.32 -0.35
vertex 0.25 -0.01 -0.35
vertex 0.25 -0.01 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.25 -0.32 -0.35
vertex 0.25 -0.01 0
vertex 0.25 -0.32 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.06 0.02 0
vertex 0.25 0.02 0
vertex 0.25 0.33 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.06 0.02 0
vertex 0.25 0.33 0
vertex -0.06 0.33 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.06 0.33 -0.35
vertex 0.25 0.33 -0.35
vertex 0.25 0.02 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.06 0.33 -0.35
vertex 0.25 0.02 -0.35
vertex -0.06 0.02 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.06 0.02 -0.35
vertex 0.25 0.02 -0.35
vertex 0.25 0.02 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.06 0.02 -0.35
vertex 0.25 0.02 0
vertex -0.06 0.02 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.25 0.33 -0.35
vertex -0.06 0.33 -0.35
vertex -0.06 0.33 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.25 0.33 -0.35
vertex -0.06 0.33 0
vertex 0.25 0.33 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.06 0.33 -0.35
vertex -0.06 0.02 -0.35
vertex -0.06 0.02 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.06 0.33 -0.35
vertex -0.06 0.02 0
vertex -0.06 0.33 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.25 0.02 -0.35
vertex 0.25 0.33 -0.35
vertex 0.25 0.33 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.25 0.02 -0.35
vertex 0.25 0.33 0
vertex 0.25 0.02 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.4 0.36 0
vertex -0.09 0.36 0
vertex -0.09 0.67 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.4 0.36 0
vertex -0.09 0.67 0
vertex -0.4 0.67 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.4 0.67 -0.35
vertex -0.09 0.67 -0.35
vertex -0.09 0.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.4 0.67 -0.35
vertex -0.09 0.36 -0.35
vertex -0.4 0.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.4 0.36 -0.35
vertex -0.09 0.36 -0.35
vertex -0.09 0.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.4 0.36 -0.35
vertex -0.09 0.36 0
vertex -0.4 0.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.09 0.67 -0.35
vertex -0.4 0.67 -0.35
vertex -0.4 0.67 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.09 0.67 -0.35
vertex -0.4 0.67 0
vertex -0.09 0.67 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.4 0.67 -0.35
vertex -0.4 0.36 -0.35
vertex -0.4 0.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.4 0.67 -0.35
vertex -0.4 0.36 0
vertex -0.4 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -0.09 0.36 -0.35
vertex -0.09 0.67 -0.35
vertex -0.09 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -0.09 0.36 -0.35
vertex -0.09 0.67 0
vertex -0.09 0.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.06 0.36 0
vertex 0.25 0.36 0
vertex 0.25 0.67 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.06 0.36 0
vertex 0.25 0.67 0
vertex -0.06 0.67 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.06 0.67 -0.35
vertex 0.25 0.67 -0.35
vertex 0.25 0.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.06 0.67 -0.35
vertex 0.25 0.36 -0.35
vertex -0.06 0.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.06 0.36 -0.35
vertex 0.25 0.36 -0.35
vertex 0.25 0.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.06 0.36 -0.35
vertex 0.25 0.36 0
vertex -0.06 0.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.25 0.67 -0.35
vertex -0.06 0.67 -0.35
vertex -0.06 0.67 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.25 0.67 -0.35
vertex -0.06 0.67 0
vertex 0.25 0.67 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.06 0.67 -0.35
vertex -0.06 0.36 -0.35
vertex -0.06 0.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.06 0.67 -0.35
vertex -0.06 0.36 0
vertex -0.06 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.25 0.36 -0.35
vertex 0.25 0.67 -0.35
vertex 0.25 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.25 0.36 -0.35
vertex 0.25 0.67 0
vertex 0.25 0.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.28 0.36 0
vertex 0.59 0.36 0
vertex 0.59 0.67 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.28 0.36 0
vertex 0.59 0.67 0
vertex 0.28 0.67 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.28 0.67 -0.35
vertex 0.59 0.67 -0.35
vertex 0.59 0.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.28 0.67 -0.35
vertex 0.59 0.36 -0.35
vertex 0.28 0.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.28 0.36 -0.35
vertex 0.59 0.36 -0.35
vertex 0.59 0.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.28 0.36 -0.35
vertex 0.59 0.36 0
vertex 0.28 0.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.59 0.67 -0.35
vertex 0.28 0.67 -0.35
vertex 0.28 0.67 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.59 0.67 -0.35
vertex 0.28 0.67 0
vertex 0.59 0.67 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.28 0.67 -0.35
vertex 0.28 0.36 -0.35
vertex 0.28 0.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.28 0.67 -0.35
vertex 0.28 0.36 0
vertex 0.28 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.59 0.36 -0.35
vertex 0.59 0.67 -0.35
vertex 0.59 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.59 0.36 -0.35
vertex 0.59 0.67 0
vertex 0.59 0.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.96 -1 0
vertex 1.27 -1 0
vertex 1.27 -0.69 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.96 -1 0
vertex 1.27 -0.69 0
vertex 0.96 -0.69 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.96 -0.69 -0.35
vertex 1.27 -0.69 -0.35
vertex 1.27 -1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.96 -0.69 -0.35
vertex 1.27 -1 -0.35
vertex 0.96 -1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.96 -1 -0.35
vertex 1.27 -1 -0.35
vertex 1.27 -1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.96 -1 -0.35
vertex 1.27 -1 0
vertex 0.96 -1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.27 -0.69 -0.35
vertex 0.96 -0.69 -0.35
vertex 0.96 -0.69 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.27 -0.69 -0.35
vertex 0.96 -0.69 0
vertex 1.27 -0.69 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.96 -0.69 -0.35
vertex 0.96 -1 -0.35
vertex 0.96 -1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.96 -0.69 -0.35
vertex 0.96 -1 0
vertex 0.96 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.27 -1 -0.35
vertex 1.27 -0.69 -0.35
vertex 1.27 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.27 -1 -0.35
vertex 1.27 -0.69 0
vertex 1.27 -1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.64 -1 0
vertex 1.95 -1 0
vertex 1.95 -0.69 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.64 -1 0
vertex 1.95 -0.69 0
vertex 1.64 -0.69 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.64 -0.69 -0.35
vertex 1.95 -0.69 -0.35
vertex 1.95 -1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.64 -0.69 -0.35
vertex 1.95 -1 -0.35
vertex 1.64 -1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.64 -1 -0.35
vertex 1.95 -1 -0.35
vertex 1.95 -1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.64 -1 -0.35
vertex 1.95 -1 0
vertex 1.64 -1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.95 -0.69 -0.35
vertex 1.64 -0.69 -0.35
vertex 1.64 -0.69 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.95 -0.69 -0.35
vertex 1.64 -0.69 0
vertex 1.95 -0.69 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.64 -0.69 -0.35
vertex 1.64 -1 -0.35
vertex 1.64 -1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.64 -0.69 -0.35
vertex 1.64 -1 0
vertex 1.64 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.95 -1 -0.35
vertex 1.95 -0.69 -0.35
vertex 1.95 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.95 -1 -0.35
vertex 1.95 -0.69 0
vertex 1.95 -1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.96 -0.66 0
vertex 1.27 -0.66 0
vertex 1.27 -0.35 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.96 -0.66 0
vertex 1.27 -0.35 0
vertex 0.96 -0.35 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.96 -0.35 -0.35
vertex 1.27 -0.35 -0.35
vertex 1.27 -0.66 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.96 -0.35 -0.35
vertex 1.27 -0.66 -0.35
vertex 0.96 -0.66 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.96 -0.66 -0.35
vertex 1.27 -0.66 -0.35
vertex 1.27 -0.66 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.96 -0.66 -0.35
vertex 1.27 -0.66 0
vertex 0.96 -0.66 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.27 -0.35 -0.35
vertex 0.96 -0.35 -0.35
vertex 0.96 -0.35 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.27 -0.35 -0.35
vertex 0.96 -0.35 0
vertex 1.27 -0.35 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.96 -0.35 -0.35
vertex 0.96 -0.66 -0.35
vertex 0.96 -0.66 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.96 -0.35 -0.35
vertex 0.96 -0.66 0
vertex 0.96 -0.35 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.27 -0.66 -0.35
vertex 1.27 -0.35 -0.35
vertex 1.27 -0.35 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.27 -0.66 -0.35
vertex 1.27 -0.35 0
vertex 1.27 -0.66 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.3 -0.66 0
vertex 1.61 -0.66 0
vertex 1.61 -0.35 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.3 -0.66 0
vertex 1.61 -0.35 0
vertex 1.3 -0.35 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.3 -0.35 -0.35
vertex 1.61 -0.35 -0.35
vertex 1.61 -0.66 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.3 -0.35 -0.35
vertex 1.61 -0.66 -0.35
vertex 1.3 -0.66 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.3 -0.66 -0.35
vertex 1.61 -0.66 -0.35
vertex 1.61 -0.66 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.3 -0.66 -0.35
vertex 1.61 -0.66 0
vertex 1.3 -0.66 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.61 -0.35 -0.35
vertex 1.3 -0.35 -0.35
vertex 1.3 -0.35 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.61 -0.35 -0.35
vertex 1.3 -0.35 0
vertex 1.61 -0.35 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.3 -0.35 -0.35
vertex 1.3 -0.66 -0.35
vertex 1.3 -0.66 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.3 -0.35 -0.35
vertex 1.3 -0.66 0
vertex 1.3 -0.35 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.61 -0.66 -0.35
vertex 1.61 -0.35 -0.35
vertex 1.61 -0.35 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.61 -0.66 -0.35
vertex 1.61 -0.35 0
vertex 1.61 -0.66 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.64 -0.66 0
vertex 1.95 -0.66 0
vertex 1.95 -0.35 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.64 -0.66 0
vertex 1.95 -0.35 0
vertex 1.64 -0.35 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.64 -0.35 -0.35
vertex 1.95 -0.35 -0.35
vertex 1.95 -0.66 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.64 -0.35 -0.35
vertex 1.95 -0.66 -0.35
vertex 1.64 -0.66 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.64 -0.66 -0.35
vertex 1.95 -0.66 -0.35
vertex 1.95 -0.66 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.64 -0.66 -0.35
vertex 1.95 -0.66 0
vertex 1.64 -0.66 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.95 -0.35 -0.35
vertex 1.64 -0.35 -0.35
vertex 1.64 -0.35 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.95 -0.35 -0.35
vertex 1.64 -0.35 0
vertex 1.95 -0.35 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.64 -0.35 -0.35
vertex 1.64 -0.66 -0.35
vertex 1.64 -0.66 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.64 -0.35 -0.35
vertex 1.64 -0.66 0
vertex 1.64 -0.35 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.95 -0.66 -0.35
vertex 1.95 -0.35 -0.35
vertex 1.95 -0.35 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.95 -0.66 -0.35
vertex 1.95 -0.35 0
vertex 1.95 -0.66 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.96 -0.32 0
vertex 1.27 -0.32 0
vertex 1.27 -0.01 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.96 -0.32 0
vertex 1.27 -0.01 0
vertex 0.96 -0.01 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.96 -0.01 -0.35
vertex 1.27 -0.01 -0.35
vertex 1.27 -0.32 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.96 -0.01 -0.35
vertex 1.27 -0.32 -0.35
vertex 0.96 -0.32 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.96 -0.32 -0.35
vertex 1.27 -0.32 -0.35
vertex 1.27 -0.32 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.96 -0.32 -0.35
vertex 1.27 -0.32 0
vertex 0.96 -0.32 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.27 -0.01 -0.35
vertex 0.96 -0.01 -0.35
vertex 0.96 -0.01 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.27 -0.01 -0.35
vertex 0.96 -0.01 0
vertex 1.27 -0.01 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.96 -0.01 -0.35
vertex 0.96 -0.32 -0.35
vertex 0.96 -0.32 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.96 -0.01 -0.35
vertex 0.96 -0.32 0
vertex 0.96 -0.01 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.27 -0.32 -0.35
vertex 1.27 -0.01 -0.35
vertex 1.27 -0.01 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.27 -0.32 -0.35
vertex 1.27 -0.01 0
vertex 1.27 -0.32 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.3 -0.32 0
vertex 1.61 -0.32 0
vertex 1.61 -0.01 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.3 -0.32 0
vertex 1.61 -0.01 0
vertex 1.3 -0.01 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.3 -0.01 -0.35
vertex 1.61 -0.01 -0.35
vertex 1.61 -0.32 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.3 -0.01 -0.35
vertex 1.61 -0.32 -0.35
vertex 1.3 -0.32 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.3 -0.32 -0.35
vertex 1.61 -0.32 -0.35
vertex 1.61 -0.32 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.3 -0.32 -0.35
vertex 1.61 -0.32 0
vertex 1.3 -0.32 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.61 -0.01 -0.35
vertex 1.3 -0.01 -0.35
vertex 1.3 -0.01 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.61 -0.01 -0.35
vertex 1.3 -0.01 0
vertex 1.61 -0.01 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.3 -0.01 -0.35
vertex 1.3 -0.32 -0.35
vertex 1.3 -0.32 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.3 -0.01 -0.35
vertex 1.3 -0.32 0
vertex 1.3 -0.01 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.61 -0.32 -0.35
vertex 1.61 -0.01 -0.35
vertex 1.61 -0.01 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.61 -0.32 -0.35
vertex 1.61 -0.01 0
vertex 1.61 -0.32 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.64 -0.32 0
vertex 1.95 -0.32 0
vertex 1.95 -0.01 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.64 -0.32 0
vertex 1.95 -0.01 0
vertex 1.64 -0.01 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.64 -0.01 -0.35
vertex 1.95 -0.01 -0.35
vertex 1.95 -0.32 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.64 -0.01 -0.35
vertex 1.95 -0.32 -0.35
vertex 1.64 -0.32 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.64 -0.32 -0.35
vertex 1.95 -0.32 -0.35
vertex 1.95 -0.32 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.64 -0.32 -0.35
vertex 1.95 -0.32 0
vertex 1.64 -0.32 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.95 -0.01 -0.35
vertex 1.64 -0.01 -0.35
vertex 1.64 -0.01 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.95 -0.01 -0.35
vertex 1.64 -0.01 0
vertex 1.95 -0.01 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.64 -0.01 -0.35
vertex 1.64 -0.32 -0.35
vertex 1.64 -0.32 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.64 -0.01 -0.35
vertex 1.64 -0.32 0
vertex 1.64 -0.01 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.95 -0.32 -0.35
vertex 1.95 -0.01 -0.35
vertex 1.95 -0.01 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.95 -0.32 -0.35
vertex 1.95 -0.01 0
vertex 1.95 -0.32 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.96 0.02 0
vertex 1.27 0.02 0
vertex 1.27 0.33 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.96 0.02 0
vertex 1.27 0.33 0
vertex 0.96 0.33 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.96 0.33 -0.35
vertex 1.27 0.33 -0.35
vertex 1.27 0.02 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.96 0.33 -0.35
vertex 1.27 0.02 -0.35
vertex 0.96 0.02 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.96 0.02 -0.35
vertex 1.27 0.02 -0.35
vertex 1.27 0.02 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.96 0.02 -0.35
vertex 1.27 0.02 0
vertex 0.96 0.02 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.27 0.33 -0.35
vertex 0.96 0.33 -0.35
vertex 0.96 0.33 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.27 0.33 -0.35
vertex 0.96 0.33 0
vertex 1.27 0.33 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.96 0.33 -0.35
vertex 0.96 0.02 -0.35
vertex 0.96 0.02 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.96 0.33 -0.35
vertex 0.96 0.02 0
vertex 0.96 0.33 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.27 0.02 -0.35
vertex 1.27 0.33 -0.35
vertex 1.27 0.33 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.27 0.02 -0.35
vertex 1.27 0.33 0
vertex 1.27 0.02 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.64 0.02 0
vertex 1.95 0.02 0
vertex 1.95 0.33 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.64 0.02 0
vertex 1.95 0.33 0
vertex 1.64 0.33 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.64 0.33 -0.35
vertex 1.95 0.33 -0.35
vertex 1.95 0.02 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.64 0.33 -0.35
vertex 1.95 0.02 -0.35
vertex 1.64 0.02 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.64 0.02 -0.35
vertex 1.95 0.02 -0.35
vertex 1.95 0.02 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.64 0.02 -0.35
vertex 1.95 0.02 0
vertex 1.64 0.02 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.95 0.33 -0.35
vertex 1.64 0.33 -0.35
vertex 1.64 0.33 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.95 0.33 -0.35
vertex 1.64 0.33 0
vertex 1.95 0.33 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.64 0.33 -0.35
vertex 1.64 0.02 -0.35
vertex 1.64 0.02 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.64 0.33 -0.35
vertex 1.64 0.02 0
vertex 1.64 0.33 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.95 0.02 -0.35
vertex 1.95 0.33 -0.35
vertex 1.95 0.33 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.95 0.02 -0.35
vertex 1.95 0.33 0
vertex 1.95 0.02 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.96 0.36 0
vertex 1.27 0.36 0
vertex 1.27 0.67 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.96 0.36 0
vertex 1.27 0.67 0
vertex 0.96 0.67 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.96 0.67 -0.35
vertex 1.27 0.67 -0.35
vertex 1.27 0.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.96 0.67 -0.35
vertex 1.27 0.36 -0.35
vertex 0.96 0.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.96 0.36 -0.35
vertex 1.27 0.36 -0.35
vertex 1.27 0.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.96 0.36 -0.35
vertex 1.27 0.36 0
vertex 0.96 0.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.27 0.67 -0.35
vertex 0.96 0.67 -0.35
vertex 0.96 0.67 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.27 0.67 -0.35
vertex 0.96 0.67 0
vertex 1.27 0.67 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.96 0.67 -0.35
vertex 0.96 0.36 -0.35
vertex 0.96 0.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.96 0.67 -0.35
vertex 0.96 0.36 0
vertex 0.96 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.27 0.36 -0.35
vertex 1.27 0.67 -0.35
vertex 1.27 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.27 0.36 -0.35
vertex 1.27 0.67 0
vertex 1.27 0.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.64 0.36 0
vertex 1.95 0.36 0
vertex 1.95 0.67 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.64 0.36 0
vertex 1.95 0.67 0
vertex 1.64 0.67 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.64 0.67 -0.35
vertex 1.95 0.67 -0.35
vertex 1.95 0.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.64 0.67 -0.35
vertex 1.95 0.36 -0.35
vertex 1.64 0.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.64 0.36 -0.35
vertex 1.95 0.36 -0.35
vertex 1.95 0.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.64 0.36 -0.35
vertex 1.95 0.36 0
vertex 1.64 0.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.95 0.67 -0.35
vertex 1.64 0.67 -0.35
vertex 1.64 0.67 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.95 0.67 -0.35
vertex 1.64 0.67 0
vertex 1.95 0.67 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.64 0.67 -0.35
vertex 1.64 0.36 -0.35
vertex 1.64 0.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.64 0.67 -0.35
vertex 1.64 0.36 0
vertex 1.64 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.95 0.36 -0.35
vertex 1.95 0.67 -0.35
vertex 1.95 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.95 0.36 -0.35
vertex 1.95 0.67 0
vertex 1.95 0.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.66 -1 0
vertex 2.97 -1 0
vertex 2.97 -0.69 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.66 -1 0
vertex 2.97 -0.69 0
vertex 2.66 -0.69 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.66 -0.69 -0.35
vertex 2.97 -0.69 -0.35
vertex 2.97 -1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.66 -0.69 -0.35
vertex 2.97 -1 -0.35
vertex 2.66 -1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.66 -1 -0.35
vertex 2.97 -1 -0.35
vertex 2.97 -1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.66 -1 -0.35
vertex 2.97 -1 0
vertex 2.66 -1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.97 -0.69 -0.35
vertex 2.66 -0.69 -0.35
vertex 2.66 -0.69 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.97 -0.69 -0.35
vertex 2.66 -0.69 0
vertex 2.97 -0.69 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.66 -0.69 -0.35
vertex 2.66 -1 -0.35
vertex 2.66 -1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.66 -0.69 -0.35
vertex 2.66 -1 0
vertex 2.66 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.97 -1 -0.35
vertex 2.97 -0.69 -0.35
vertex 2.97 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.97 -1 -0.35
vertex 2.97 -0.69 0
vertex 2.97 -1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3 -1 0
vertex 3.31 -1 0
vertex 3.31 -0.69 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3 -1 0
vertex 3.31 -0.69 0
vertex 3 -0.69 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3 -0.69 -0.35
vertex 3.31 -0.69 -0.35
vertex 3.31 -1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3 -0.69 -0.35
vertex 3.31 -1 -0.35
vertex 3 -1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3 -1 -0.35
vertex 3.31 -1 -0.35
vertex 3.31 -1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3 -1 -0.35
vertex 3.31 -1 0
vertex 3 -1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.31 -0.69 -0.35
vertex 3 -0.69 -0.35
vertex 3 -0.69 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.31 -0.69 -0.35
vertex 3 -0.69 0
vertex 3.31 -0.69 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3 -0.69 -0.35
vertex 3 -1 -0.35
vertex 3 -1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3 -0.69 -0.35
vertex 3 -1 0
vertex 3 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.31 -1 -0.35
vertex 3.31 -0.69 -0.35
vertex 3.31 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.31 -1 -0.35
vertex 3.31 -0.69 0
vertex 3.31 -1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.32 -0.66 0
vertex 2.63 -0.66 0
vertex 2.63 -0.35 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.32 -0.66 0
vertex 2.63 -0.35 0
vertex 2.32 -0.35 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.32 -0.35 -0.35
vertex 2.63 -0.35 -0.35
vertex 2.63 -0.66 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.32 -0.35 -0.35
vertex 2.63 -0.66 -0.35
vertex 2.32 -0.66 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.32 -0.66 -0.35
vertex 2.63 -0.66 -0.35
vertex 2.63 -0.66 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.32 -0.66 -0.35
vertex 2.63 -0.66 0
vertex 2.32 -0.66 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.63 -0.35 -0.35
vertex 2.32 -0.35 -0.35
vertex 2.32 -0.35 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.63 -0.35 -0.35
vertex 2.32 -0.35 0
vertex 2.63 -0.35 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.32 -0.35 -0.35
vertex 2.32 -0.66 -0.35
vertex 2.32 -0.66 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.32 -0.35 -0.35
vertex 2.32 -0.66 0
vertex 2.32 -0.35 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.63 -0.66 -0.35
vertex 2.63 -0.35 -0.35
vertex 2.63 -0.35 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.63 -0.66 -0.35
vertex 2.63 -0.35 0
vertex 2.63 -0.66 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.66 -0.32 0
vertex 2.97 -0.32 0
vertex 2.97 -0.01 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.66 -0.32 0
vertex 2.97 -0.01 0
vertex 2.66 -0.01 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.66 -0.01 -0.35
vertex 2.97 -0.01 -0.35
vertex 2.97 -0.32 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.66 -0.01 -0.35
vertex 2.97 -0.32 -0.35
vertex 2.66 -0.32 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.66 -0.32 -0.35
vertex 2.97 -0.32 -0.35
vertex 2.97 -0.32 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.66 -0.32 -0.35
vertex 2.97 -0.32 0
vertex 2.66 -0.32 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.97 -0.01 -0.35
vertex 2.66 -0.01 -0.35
vertex 2.66 -0.01 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.97 -0.01 -0.35
vertex 2.66 -0.01 0
vertex 2.97 -0.01 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.66 -0.01 -0.35
vertex 2.66 -0.32 -0.35
vertex 2.66 -0.32 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.66 -0.01 -0.35
vertex 2.66 -0.32 0
vertex 2.66 -0.01 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.97 -0.32 -0.35
vertex 2.97 -0.01 -0.35
vertex 2.97 -0.01 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.97 -0.32 -0.35
vertex 2.97 -0.01 0
vertex 2.97 -0.32 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3 0.02 0
vertex 3.31 0.02 0
vertex 3.31 0.33 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3 0.02 0
vertex 3.31 0.33 0
vertex 3 0.33 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3 0.33 -0.35
vertex 3.31 0.33 -0.35
vertex 3.31 0.02 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3 0.33 -0.35
vertex 3.31 0.02 -0.35
vertex 3 0.02 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3 0.02 -0.35
vertex 3.31 0.02 -0.35
vertex 3.31 0.02 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3 0.02 -0.35
vertex 3.31 0.02 0
vertex 3 0.02 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.31 0.33 -0.35
vertex 3 0.33 -0.35
vertex 3 0.33 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.31 0.33 -0.35
vertex 3 0.33 0
vertex 3.31 0.33 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3 0.33 -0.35
vertex 3 0.02 -0.35
vertex 3 0.02 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3 0.33 -0.35
vertex 3 0.02 0
vertex 3 0.33 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.31 0.02 -0.35
vertex 3.31 0.33 -0.35
vertex 3.31 0.33 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.31 0.02 -0.35
vertex 3.31 0.33 0
vertex 3.31 0.02 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.32 0.36 0
vertex 2.63 0.36 0
vertex 2.63 0.67 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.32 0.36 0
vertex 2.63 0.67 0
vertex 2.32 0.67 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.32 0.67 -0.35
vertex 2.63 0.67 -0.35
vertex 2.63 0.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.32 0.67 -0.35
vertex 2.63 0.36 -0.35
vertex 2.32 0.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.32 0.36 -0.35
vertex 2.63 0.36 -0.35
vertex 2.63 0.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.32 0.36 -0.35
vertex 2.63 0.36 0
vertex 2.32 0.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.63 0.67 -0.35
vertex 2.32 0.67 -0.35
vertex 2.32 0.67 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.63 0.67 -0.35
vertex 2.32 0.67 0
vertex 2.63 0.67 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.32 0.67 -0.35
vertex 2.32 0.36 -0.35
vertex 2.32 0.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.32 0.67 -0.35
vertex 2.32 0.36 0
vertex 2.32 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.63 0.36 -0.35
vertex 2.63 0.67 -0.35
vertex 2.63 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.63 0.36 -0.35
vertex 2.63 0.67 0
vertex 2.63 0.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.66 0.36 0
vertex 2.97 0.36 0
vertex 2.97 0.67 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.66 0.36 0
vertex 2.97 0.67 0
vertex 2.66 0.67 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.66 0.67 -0.35
vertex 2.97 0.67 -0.35
vertex 2.97 0.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.66 0.67 -0.35
vertex 2.97 0.36 -0.35
vertex 2.66 0.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.66 0.36 -0.35
vertex 2.97 0.36 -0.35
vertex 2.97 0.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.66 0.36 -0.35
vertex 2.97 0.36 0
vertex 2.66 0.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.97 0.67 -0.35
vertex 2.66 0.67 -0.35
vertex 2.66 0.67 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.97 0.67 -0.35
vertex 2.66 0.67 0
vertex 2.97 0.67 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.66 0.67 -0.35
vertex 2.66 0.36 -0.35
vertex 2.66 0.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.66 0.67 -0.35
vertex 2.66 0.36 0
vertex 2.66 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.97 0.36 -0.35
vertex 2.97 0.67 -0.35
vertex 2.97 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.97 0.36 -0.35
vertex 2.97 0.67 0
vertex 2.97 0.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.68 -1 0
vertex 3.99 -1 0
vertex 3.99 -0.69 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.68 -1 0
vertex 3.99 -0.69 0
vertex 3.68 -0.69 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.68 -0.69 -0.35
vertex 3.99 -0.69 -0.35
vertex 3.99 -1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.68 -0.69 -0.35
vertex 3.99 -1 -0.35
vertex 3.68 -1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.68 -1 -0.35
vertex 3.99 -1 -0.35
vertex 3.99 -1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.68 -1 -0.35
vertex 3.99 -1 0
vertex 3.68 -1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.99 -0.69 -0.35
vertex 3.68 -0.69 -0.35
vertex 3.68 -0.69 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.99 -0.69 -0.35
vertex 3.68 -0.69 0
vertex 3.99 -0.69 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3.68 -0.69 -0.35
vertex 3.68 -1 -0.35
vertex 3.68 -1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3.68 -0.69 -0.35
vertex 3.68 -1 0
vertex 3.68 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.99 -1 -0.35
vertex 3.99 -0.69 -0.35
vertex 3.99 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.99 -1 -0.35
vertex 3.99 -0.69 0
vertex 3.99 -1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.02 -1 0
vertex 4.33 -1 0
vertex 4.33 -0.69 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.02 -1 0
vertex 4.33 -0.69 0
vertex 4.02 -0.69 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.02 -0.69 -0.35
vertex 4.33 -0.69 -0.35
vertex 4.33 -1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.02 -0.69 -0.35
vertex 4.33 -1 -0.35
vertex 4.02 -1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4.02 -1 -0.35
vertex 4.33 -1 -0.35
vertex 4.33 -1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4.02 -1 -0.35
vertex 4.33 -1 0
vertex 4.02 -1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4.33 -0.69 -0.35
vertex 4.02 -0.69 -0.35
vertex 4.02 -0.69 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4.33 -0.69 -0.35
vertex 4.02 -0.69 0
vertex 4.33 -0.69 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4.02 -0.69 -0.35
vertex 4.02 -1 -0.35
vertex 4.02 -1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4.02 -0.69 -0.35
vertex 4.02 -1 0
vertex 4.02 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 4.33 -1 -0.35
vertex 4.33 -0.69 -0.35
vertex 4.33 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 4.33 -1 -0.35
vertex 4.33 -0.69 0
vertex 4.33 -1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.36 -1 0
vertex 4.67 -1 0
vertex 4.67 -0.69 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.36 -1 0
vertex 4.67 -0.69 0
vertex 4.36 -0.69 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.36 -0.69 -0.35
vertex 4.67 -0.69 -0.35
vertex 4.67 -1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.36 -0.69 -0.35
vertex 4.67 -1 -0.35
vertex 4.36 -1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4.36 -1 -0.35
vertex 4.67 -1 -0.35
vertex 4.67 -1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4.36 -1 -0.35
vertex 4.67 -1 0
vertex 4.36 -1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4.67 -0.69 -0.35
vertex 4.36 -0.69 -0.35
vertex 4.36 -0.69 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4.67 -0.69 -0.35
vertex 4.36 -0.69 0
vertex 4.67 -0.69 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4.36 -0.69 -0.35
vertex 4.36 -1 -0.35
vertex 4.36 -1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4.36 -0.69 -0.35
vertex 4.36 -1 0
vertex 4.36 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 4.67 -1 -0.35
vertex 4.67 -0.69 -0.35
vertex 4.67 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 4.67 -1 -0.35
vertex 4.67 -0.69 0
vertex 4.67 -1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.02 -0.66 0
vertex 4.33 -0.66 0
vertex 4.33 -0.35 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.02 -0.66 0
vertex 4.33 -0.35 0
vertex 4.02 -0.35 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.02 -0.35 -0.35
vertex 4.33 -0.35 -0.35
vertex 4.33 -0.66 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.02 -0.35 -0.35
vertex 4.33 -0.66 -0.35
vertex 4.02 -0.66 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4.02 -0.66 -0.35
vertex 4.33 -0.66 -0.35
vertex 4.33 -0.66 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4.02 -0.66 -0.35
vertex 4.33 -0.66 0
vertex 4.02 -0.66 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4.33 -0.35 -0.35
vertex 4.02 -0.35 -0.35
vertex 4.02 -0.35 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4.33 -0.35 -0.35
vertex 4.02 -0.35 0
vertex 4.33 -0.35 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4.02 -0.35 -0.35
vertex 4.02 -0.66 -0.35
vertex 4.02 -0.66 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4.02 -0.35 -0.35
vertex 4.02 -0.66 0
vertex 4.02 -0.35 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 4.33 -0.66 -0.35
vertex 4.33 -0.35 -0.35
vertex 4.33 -0.35 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 4.33 -0.66 -0.35
vertex 4.33 -0.35 0
vertex 4.33 -0.66 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.02 -0.32 0
vertex 4.33 -0.32 0
vertex 4.33 -0.01 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.02 -0.32 0
vertex 4.33 -0.01 0
vertex 4.02 -0.01 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.02 -0.01 -0.35
vertex 4.33 -0.01 -0.35
vertex 4.33 -0.32 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.02 -0.01 -0.35
vertex 4.33 -0.32 -0.35
vertex 4.02 -0.32 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4.02 -0.32 -0.35
vertex 4.33 -0.32 -0.35
vertex 4.33 -0.32 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4.02 -0.32 -0.35
vertex 4.33 -0.32 0
vertex 4.02 -0.32 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4.33 -0.01 -0.35
vertex 4.02 -0.01 -0.35
vertex 4.02 -0.01 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4.33 -0.01 -0.35
vertex 4.02 -0.01 0
vertex 4.33 -0.01 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4.02 -0.01 -0.35
vertex 4.02 -0.32 -0.35
vertex 4.02 -0.32 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4.02 -0.01 -0.35
vertex 4.02 -0.32 0
vertex 4.02 -0.01 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 4.33 -0.32 -0.35
vertex 4.33 -0.01 -0.35
vertex 4.33 -0.01 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 4.33 -0.32 -0.35
vertex 4.33 -0.01 0
vertex 4.33 -0.32 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.02 0.02 0
vertex 4.33 0.02 0
vertex 4.33 0.33 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.02 0.02 0
vertex 4.33 0.33 0
vertex 4.02 0.33 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.02 0.33 -0.35
vertex 4.33 0.33 -0.35
vertex 4.33 0.02 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.02 0.33 -0.35
vertex 4.33 0.02 -0.35
vertex 4.02 0.02 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4.02 0.02 -0.35
vertex 4.33 0.02 -0.35
vertex 4.33 0.02 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4.02 0.02 -0.35
vertex 4.33 0.02 0
vertex 4.02 0.02 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4.33 0.33 -0.35
vertex 4.02 0.33 -0.35
vertex 4.02 0.33 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4.33 0.33 -0.35
vertex 4.02 0.33 0
vertex 4.33 0.33 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4.02 0.33 -0.35
vertex 4.02 0.02 -0.35
vertex 4.02 0.02 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4.02 0.33 -0.35
vertex 4.02 0.02 0
vertex 4.02 0.33 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 4.33 0.02 -0.35
vertex 4.33 0.33 -0.35
vertex 4.33 0.33 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 4.33 0.02 -0.35
vertex 4.33 0.33 0
vertex 4.33 0.02 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.68 0.36 0
vertex 3.99 0.36 0
vertex 3.99 0.67 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.68 0.36 0
vertex 3.99 0.67 0
vertex 3.68 0.67 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.68 0.67 -0.35
vertex 3.99 0.67 -0.35
vertex 3.99 0.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.68 0.67 -0.35
vertex 3.99 0.36 -0.35
vertex 3.68 0.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.68 0.36 -0.35
vertex 3.99 0.36 -0.35
vertex 3.99 0.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.68 0.36 -0.35
vertex 3.99 0.36 0
vertex 3.68 0.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.99 0.67 -0.35
vertex 3.68 0.67 -0.35
vertex 3.68 0.67 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.99 0.67 -0.35
vertex 3.68 0.67 0
vertex 3.99 0.67 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3.68 0.67 -0.35
vertex 3.68 0.36 -0.35
vertex 3.68 0.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3.68 0.67 -0.35
vertex 3.68 0.36 0
vertex 3.68 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.99 0.36 -0.35
vertex 3.99 0.67 -0.35
vertex 3.99 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.99 0.36 -0.35
vertex 3.99 0.67 0
vertex 3.99 0.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.02 0.36 0
vertex 4.33 0.36 0
vertex 4.33 0.67 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.02 0.36 0
vertex 4.33 0.67 0
vertex 4.02 0.67 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.02 0.67 -0.35
vertex 4.33 0.67 -0.35
vertex 4.33 0.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.02 0.67 -0.35
vertex 4.33 0.36 -0.35
vertex 4.02 0.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4.02 0.36 -0.35
vertex 4.33 0.36 -0.35
vertex 4.33 0.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4.02 0.36 -0.35
vertex 4.33 0.36 0
vertex 4.02 0.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4.33 0.67 -0.35
vertex 4.02 0.67 -0.35
vertex 4.02 0.67 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4.33 0.67 -0.35
vertex 4.02 0.67 0
vertex 4.33 0.67 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4.02 0.67 -0.35
vertex 4.02 0.36 -0.35
vertex 4.02 0.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4.02 0.67 -0.35
vertex 4.02 0.36 0
vertex 4.02 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 4.33 0.36 -0.35
vertex 4.33 0.67 -0.35
vertex 4.33 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 4.33 0.36 -0.35
vertex 4.33 0.67 0
vertex 4.33 0.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.36 0.36 0
vertex 4.67 0.36 0
vertex 4.67 0.67 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.36 0.36 0
vertex 4.67 0.67 0
vertex 4.36 0.67 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.36 0.67 -0.35
vertex 4.67 0.67 -0.35
vertex 4.67 0.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.36 0.67 -0.35
vertex 4.67 0.36 -0.35
vertex 4.36 0.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4.36 0.36 -0.35
vertex 4.67 0.36 -0.35
vertex 4.67 0.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4.36 0.36 -0.35
vertex 4.67 0.36 0
vertex 4.36 0.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4.67 0.67 -0.35
vertex 4.36 0.67 -0.35
vertex 4.36 0.67 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4.67 0.67 -0.35
vertex 4.36 0.67 0
vertex 4.67 0.67 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4.36 0.67 -0.35
vertex 4.36 0.36 -0.35
vertex 4.36 0.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4.36 0.67 -0.35
vertex 4.36 0.36 0
vertex 4.36 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 4.67 0.36 -0.35
vertex 4.67 0.67 -0.35
vertex 4.67 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 4.67 0.36 -0.35
vertex 4.67 0.67 0
vertex 4.67 0.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.04 -1 0
vertex 5.35 -1 0
vertex 5.35 -0.69 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.04 -1 0
vertex 5.35 -0.69 0
vertex 5.04 -0.69 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.04 -0.69 -0.35
vertex 5.35 -0.69 -0.35
vertex 5.35 -1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.04 -0.69 -0.35
vertex 5.35 -1 -0.35
vertex 5.04 -1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.04 -1 -0.35
vertex 5.35 -1 -0.35
vertex 5.35 -1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.04 -1 -0.35
vertex 5.35 -1 0
vertex 5.04 -1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.35 -0.69 -0.35
vertex 5.04 -0.69 -0.35
vertex 5.04 -0.69 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.35 -0.69 -0.35
vertex 5.04 -0.69 0
vertex 5.35 -0.69 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.04 -0.69 -0.35
vertex 5.04 -1 -0.35
vertex 5.04 -1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.04 -0.69 -0.35
vertex 5.04 -1 0
vertex 5.04 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5.35 -1 -0.35
vertex 5.35 -0.69 -0.35
vertex 5.35 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5.35 -1 -0.35
vertex 5.35 -0.69 0
vertex 5.35 -1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.38 -1 0
vertex 5.69 -1 0
vertex 5.69 -0.69 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.38 -1 0
vertex 5.69 -0.69 0
vertex 5.38 -0.69 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.38 -0.69 -0.35
vertex 5.69 -0.69 -0.35
vertex 5.69 -1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.38 -0.69 -0.35
vertex 5.69 -1 -0.35
vertex 5.38 -1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.38 -1 -0.35
vertex 5.69 -1 -0.35
vertex 5.69 -1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.38 -1 -0.35
vertex 5.69 -1 0
vertex 5.38 -1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.69 -0.69 -0.35
vertex 5.38 -0.69 -0.35
vertex 5.38 -0.69 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.69 -0.69 -0.35
vertex 5.38 -0.69 0
vertex 5.69 -0.69 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.38 -0.69 -0.35
vertex 5.38 -1 -0.35
vertex 5.38 -1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.38 -0.69 -0.35
vertex 5.38 -1 0
vertex 5.38 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5.69 -1 -0.35
vertex 5.69 -0.69 -0.35
vertex 5.69 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5.69 -1 -0.35
vertex 5.69 -0.69 0
vertex 5.69 -1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.04 -0.66 0
vertex 5.35 -0.66 0
vertex 5.35 -0.35 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.04 -0.66 0
vertex 5.35 -0.35 0
vertex 5.04 -0.35 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.04 -0.35 -0.35
vertex 5.35 -0.35 -0.35
vertex 5.35 -0.66 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.04 -0.35 -0.35
vertex 5.35 -0.66 -0.35
vertex 5.04 -0.66 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.04 -0.66 -0.35
vertex 5.35 -0.66 -0.35
vertex 5.35 -0.66 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.04 -0.66 -0.35
vertex 5.35 -0.66 0
vertex 5.04 -0.66 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.35 -0.35 -0.35
vertex 5.04 -0.35 -0.35
vertex 5.04 -0.35 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.35 -0.35 -0.35
vertex 5.04 -0.35 0
vertex 5.35 -0.35 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.04 -0.35 -0.35
vertex 5.04 -0.66 -0.35
vertex 5.04 -0.66 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.04 -0.35 -0.35
vertex 5.04 -0.66 0
vertex 5.04 -0.35 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5.35 -0.66 -0.35
vertex 5.35 -0.35 -0.35
vertex 5.35 -0.35 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5.35 -0.66 -0.35
vertex 5.35 -0.35 0
vertex 5.35 -0.66 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.72 -0.66 0
vertex 6.03 -0.66 0
vertex 6.03 -0.35 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.72 -0.66 0
vertex 6.03 -0.35 0
vertex 5.72 -0.35 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.72 -0.35 -0.35
vertex 6.03 -0.35 -0.35
vertex 6.03 -0.66 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.72 -0.35 -0.35
vertex 6.03 -0.66 -0.35
vertex 5.72 -0.66 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.72 -0.66 -0.35
vertex 6.03 -0.66 -0.35
vertex 6.03 -0.66 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.72 -0.66 -0.35
vertex 6.03 -0.66 0
vertex 5.72 -0.66 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6.03 -0.35 -0.35
vertex 5.72 -0.35 -0.35
vertex 5.72 -0.35 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6.03 -0.35 -0.35
vertex 5.72 -0.35 0
vertex 6.03 -0.35 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.72 -0.35 -0.35
vertex 5.72 -0.66 -0.35
vertex 5.72 -0.66 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.72 -0.35 -0.35
vertex 5.72 -0.66 0
vertex 5.72 -0.35 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 6.03 -0.66 -0.35
vertex 6.03 -0.35 -0.35
vertex 6.03 -0.35 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 6.03 -0.66 -0.35
vertex 6.03 -0.35 0
vertex 6.03 -0.66 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.04 -0.32 0
vertex 5.35 -0.32 0
vertex 5.35 -0.01 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.04 -0.32 0
vertex 5.35 -0.01 0
vertex 5.04 -0.01 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.04 -0.01 -0.35
vertex 5.35 -0.01 -0.35
vertex 5.35 -0.32 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.04 -0.01 -0.35
vertex 5.35 -0.32 -0.35
vertex 5.04 -0.32 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.04 -0.32 -0.35
vertex 5.35 -0.32 -0.35
vertex 5.35 -0.32 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.04 -0.32 -0.35
vertex 5.35 -0.32 0
vertex 5.04 -0.32 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.35 -0.01 -0.35
vertex 5.04 -0.01 -0.35
vertex 5.04 -0.01 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.35 -0.01 -0.35
vertex 5.04 -0.01 0
vertex 5.35 -0.01 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.04 -0.01 -0.35
vertex 5.04 -0.32 -0.35
vertex 5.04 -0.32 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.04 -0.01 -0.35
vertex 5.04 -0.32 0
vertex 5.04 -0.01 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5.35 -0.32 -0.35
vertex 5.35 -0.01 -0.35
vertex 5.35 -0.01 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5.35 -0.32 -0.35
vertex 5.35 -0.01 0
vertex 5.35 -0.32 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.72 -0.32 0
vertex 6.03 -0.32 0
vertex 6.03 -0.01 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.72 -0.32 0
vertex 6.03 -0.01 0
vertex 5.72 -0.01 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.72 -0.01 -0.35
vertex 6.03 -0.01 -0.35
vertex 6.03 -0.32 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.72 -0.01 -0.35
vertex 6.03 -0.32 -0.35
vertex 5.72 -0.32 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.72 -0.32 -0.35
vertex 6.03 -0.32 -0.35
vertex 6.03 -0.32 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.72 -0.32 -0.35
vertex 6.03 -0.32 0
vertex 5.72 -0.32 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6.03 -0.01 -0.35
vertex 5.72 -0.01 -0.35
vertex 5.72 -0.01 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6.03 -0.01 -0.35
vertex 5.72 -0.01 0
vertex 6.03 -0.01 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.72 -0.01 -0.35
vertex 5.72 -0.32 -0.35
vertex 5.72 -0.32 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.72 -0.01 -0.35
vertex 5.72 -0.32 0
vertex 5.72 -0.01 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 6.03 -0.32 -0.35
vertex 6.03 -0.01 -0.35
vertex 6.03 -0.01 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 6.03 -0.32 -0.35
vertex 6.03 -0.01 0
vertex 6.03 -0.32 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.04 0.02 0
vertex 5.35 0.02 0
vertex 5.35 0.33 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.04 0.02 0
vertex 5.35 0.33 0
vertex 5.04 0.33 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.04 0.33 -0.35
vertex 5.35 0.33 -0.35
vertex 5.35 0.02 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.04 0.33 -0.35
vertex 5.35 0.02 -0.35
vertex 5.04 0.02 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.04 0.02 -0.35
vertex 5.35 0.02 -0.35
vertex 5.35 0.02 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.04 0.02 -0.35
vertex 5.35 0.02 0
vertex 5.04 0.02 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.35 0.33 -0.35
vertex 5.04 0.33 -0.35
vertex 5.04 0.33 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.35 0.33 -0.35
vertex 5.04 0.33 0
vertex 5.35 0.33 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.04 0.33 -0.35
vertex 5.04 0.02 -0.35
vertex 5.04 0.02 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.04 0.33 -0.35
vertex 5.04 0.02 0
vertex 5.04 0.33 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5.35 0.02 -0.35
vertex 5.35 0.33 -0.35
vertex 5.35 0.33 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5.35 0.02 -0.35
vertex 5.35 0.33 0
vertex 5.35 0.02 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.72 0.02 0
vertex 6.03 0.02 0
vertex 6.03 0.33 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.72 0.02 0
vertex 6.03 0.33 0
vertex 5.72 0.33 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.72 0.33 -0.35
vertex 6.03 0.33 -0.35
vertex 6.03 0.02 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.72 0.33 -0.35
vertex 6.03 0.02 -0.35
vertex 5.72 0.02 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.72 0.02 -0.35
vertex 6.03 0.02 -0.35
vertex 6.03 0.02 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.72 0.02 -0.35
vertex 6.03 0.02 0
vertex 5.72 0.02 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6.03 0.33 -0.35
vertex 5.72 0.33 -0.35
vertex 5.72 0.33 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6.03 0.33 -0.35
vertex 5.72 0.33 0
vertex 6.03 0.33 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.72 0.33 -0.35
vertex 5.72 0.02 -0.35
vertex 5.72 0.02 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.72 0.33 -0.35
vertex 5.72 0.02 0
vertex 5.72 0.33 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 6.03 0.02 -0.35
vertex 6.03 0.33 -0.35
vertex 6.03 0.33 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 6.03 0.02 -0.35
vertex 6.03 0.33 0
vertex 6.03 0.02 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.04 0.36 0
vertex 5.35 0.36 0
vertex 5.35 0.67 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.04 0.36 0
vertex 5.35 0.67 0
vertex 5.04 0.67 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.04 0.67 -0.35
vertex 5.35 0.67 -0.35
vertex 5.35 0.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.04 0.67 -0.35
vertex 5.35 0.36 -0.35
vertex 5.04 0.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.04 0.36 -0.35
vertex 5.35 0.36 -0.35
vertex 5.35 0.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.04 0.36 -0.35
vertex 5.35 0.36 0
vertex 5.04 0.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.35 0.67 -0.35
vertex 5.04 0.67 -0.35
vertex 5.04 0.67 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.35 0.67 -0.35
vertex 5.04 0.67 0
vertex 5.35 0.67 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.04 0.67 -0.35
vertex 5.04 0.36 -0.35
vertex 5.04 0.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.04 0.67 -0.35
vertex 5.04 0.36 0
vertex 5.04 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5.35 0.36 -0.35
vertex 5.35 0.67 -0.35
vertex 5.35 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5.35 0.36 -0.35
vertex 5.35 0.67 0
vertex 5.35 0.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.38 0.36 0
vertex 5.69 0.36 0
vertex 5.69 0.67 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.38 0.36 0
vertex 5.69 0.67 0
vertex 5.38 0.67 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.38 0.67 -0.35
vertex 5.69 0.67 -0.35
vertex 5.69 0.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.38 0.67 -0.35
vertex 5.69 0.36 -0.35
vertex 5.38 0.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.38 0.36 -0.35
vertex 5.69 0.36 -0.35
vertex 5.69 0.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.38 0.36 -0.35
vertex 5.69 0.36 0
vertex 5.38 0.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.69 0.67 -0.35
vertex 5.38 0.67 -0.35
vertex 5.38 0.67 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.69 0.67 -0.35
vertex 5.38 0.67 0
vertex 5.69 0.67 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.38 0.67 -0.35
vertex 5.38 0.36 -0.35
vertex 5.38 0.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.38 0.67 -0.35
vertex 5.38 0.36 0
vertex 5.38 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5.69 0.36 -0.35
vertex 5.69 0.67 -0.35
vertex 5.69 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5.69 0.36 -0.35
vertex 5.69 0.67 0
vertex 5.69 0.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6.4 -1 0
vertex 6.71 -1 0
vertex 6.71 -0.69 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6.4 -1 0
vertex 6.71 -0.69 0
vertex 6.4 -0.69 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 6.4 -0.69 -0.35
vertex 6.71 -0.69 -0.35
vertex 6.71 -1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 6.4 -0.69 -0.35
vertex 6.71 -1 -0.35
vertex 6.4 -1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6.4 -1 -0.35
vertex 6.71 -1 -0.35
vertex 6.71 -1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6.4 -1 -0.35
vertex 6.71 -1 0
vertex 6.4 -1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6.71 -0.69 -0.35
vertex 6.4 -0.69 -0.35
vertex 6.4 -0.69 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6.71 -0.69 -0.35
vertex 6.4 -0.69 0
vertex 6.71 -0.69 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 6.4 -0.69 -0.35
vertex 6.4 -1 -0.35
vertex 6.4 -1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 6.4 -0.69 -0.35
vertex 6.4 -1 0
vertex 6.4 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 6.71 -1 -0.35
vertex 6.71 -0.69 -0.35
vertex 6.71 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 6.71 -1 -0.35
vertex 6.71 -0.69 0
vertex 6.71 -1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6.74 -1 0
vertex 7.05 -1 0
vertex 7.05 -0.69 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6.74 -1 0
vertex 7.05 -0.69 0
vertex 6.74 -0.69 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 6.74 -0.69 -0.35
vertex 7.05 -0.69 -0.35
vertex 7.05 -1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 6.74 -0.69 -0.35
vertex 7.05 -1 -0.35
vertex 6.74 -1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6.74 -1 -0.35
vertex 7.05 -1 -0.35
vertex 7.05 -1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6.74 -1 -0.35
vertex 7.05 -1 0
vertex 6.74 -1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7.05 -0.69 -0.35
vertex 6.74 -0.69 -0.35
vertex 6.74 -0.69 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7.05 -0.69 -0.35
vertex 6.74 -0.69 0
vertex 7.05 -0.69 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 6.74 -0.69 -0.35
vertex 6.74 -1 -0.35
vertex 6.74 -1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 6.74 -0.69 -0.35
vertex 6.74 -1 0
vertex 6.74 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 7.05 -1 -0.35
vertex 7.05 -0.69 -0.35
vertex 7.05 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 7.05 -1 -0.35
vertex 7.05 -0.69 0
vertex 7.05 -1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 7.08 -1 0
vertex 7.39 -1 0
vertex 7.39 -0.69 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 7.08 -1 0
vertex 7.39 -0.69 0
vertex 7.08 -0.69 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 7.08 -0.69 -0.35
vertex 7.39 -0.69 -0.35
vertex 7.39 -1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 7.08 -0.69 -0.35
vertex 7.39 -1 -0.35
vertex 7.08 -1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 7.08 -1 -0.35
vertex 7.39 -1 -0.35
vertex 7.39 -1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 7.08 -1 -0.35
vertex 7.39 -1 0
vertex 7.08 -1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7.39 -0.69 -0.35
vertex 7.08 -0.69 -0.35
vertex 7.08 -0.69 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7.39 -0.69 -0.35
vertex 7.08 -0.69 0
vertex 7.39 -0.69 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 7.08 -0.69 -0.35
vertex 7.08 -1 -0.35
vertex 7.08 -1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 7.08 -0.69 -0.35
vertex 7.08 -1 0
vertex 7.08 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 7.39 -1 -0.35
vertex 7.39 -0.69 -0.35
vertex 7.39 -0.69 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 7.39 -1 -0.35
vertex 7.39 -0.69 0
vertex 7.39 -1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6.4 -0.66 0
vertex 6.71 -0.66 0
vertex 6.71 -0.35 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6.4 -0.66 0
vertex 6.71 -0.35 0
vertex 6.4 -0.35 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 6.4 -0.35 -0.35
vertex 6.71 -0.35 -0.35
vertex 6.71 -0.66 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 6.4 -0.35 -0.35
vertex 6.71 -0.66 -0.35
vertex 6.4 -0.66 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6.4 -0.66 -0.35
vertex 6.71 -0.66 -0.35
vertex 6.71 -0.66 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6.4 -0.66 -0.35
vertex 6.71 -0.66 0
vertex 6.4 -0.66 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6.71 -0.35 -0.35
vertex 6.4 -0.35 -0.35
vertex 6.4 -0.35 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6.71 -0.35 -0.35
vertex 6.4 -0.35 0
vertex 6.71 -0.35 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 6.4 -0.35 -0.35
vertex 6.4 -0.66 -0.35
vertex 6.4 -0.66 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 6.4 -0.35 -0.35
vertex 6.4 -0.66 0
vertex 6.4 -0.35 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 6.71 -0.66 -0.35
vertex 6.71 -0.35 -0.35
vertex 6.71 -0.35 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 6.71 -0.66 -0.35
vertex 6.71 -0.35 0
vertex 6.71 -0.66 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6.4 -0.32 0
vertex 6.71 -0.32 0
vertex 6.71 -0.01 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6.4 -0.32 0
vertex 6.71 -0.01 0
vertex 6.4 -0.01 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 6.4 -0.01 -0.35
vertex 6.71 -0.01 -0.35
vertex 6.71 -0.32 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 6.4 -0.01 -0.35
vertex 6.71 -0.32 -0.35
vertex 6.4 -0.32 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6.4 -0.32 -0.35
vertex 6.71 -0.32 -0.35
vertex 6.71 -0.32 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6.4 -0.32 -0.35
vertex 6.71 -0.32 0
vertex 6.4 -0.32 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6.71 -0.01 -0.35
vertex 6.4 -0.01 -0.35
vertex 6.4 -0.01 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6.71 -0.01 -0.35
vertex 6.4 -0.01 0
vertex 6.71 -0.01 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 6.4 -0.01 -0.35
vertex 6.4 -0.32 -0.35
vertex 6.4 -0.32 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 6.4 -0.01 -0.35
vertex 6.4 -0.32 0
vertex 6.4 -0.01 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 6.71 -0.32 -0.35
vertex 6.71 -0.01 -0.35
vertex 6.71 -0.01 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 6.71 -0.32 -0.35
vertex 6.71 -0.01 0
vertex 6.71 -0.32 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6.74 -0.32 0
vertex 7.05 -0.32 0
vertex 7.05 -0.01 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6.74 -0.32 0
vertex 7.05 -0.01 0
vertex 6.74 -0.01 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 6.74 -0.01 -0.35
vertex 7.05 -0.01 -0.35
vertex 7.05 -0.32 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 6.74 -0.01 -0.35
vertex 7.05 -0.32 -0.35
vertex 6.74 -0.32 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6.74 -0.32 -0.35
vertex 7.05 -0.32 -0.35
vertex 7.05 -0.32 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6.74 -0.32 -0.35
vertex 7.05 -0.32 0
vertex 6.74 -0.32 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7.05 -0.01 -0.35
vertex 6.74 -0.01 -0.35
vertex 6.74 -0.01 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7.05 -0.01 -0.35
vertex 6.74 -0.01 0
vertex 7.05 -0.01 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 6.74 -0.01 -0.35
vertex 6.74 -0.32 -0.35
vertex 6.74 -0.32 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 6.74 -0.01 -0.35
vertex 6.74 -0.32 0
vertex 6.74 -0.01 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 7.05 -0.32 -0.35
vertex 7.05 -0.01 -0.35
vertex 7.05 -0.01 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 7.05 -0.32 -0.35
vertex 7.05 -0.01 0
vertex 7.05 -0.32 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6.4 0.02 0
vertex 6.71 0.02 0
vertex 6.71 0.33 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6.4 0.02 0
vertex 6.71 0.33 0
vertex 6.4 0.33 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 6.4 0.33 -0.35
vertex 6.71 0.33 -0.35
vertex 6.71 0.02 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 6.4 0.33 -0.35
vertex 6.71 0.02 -0.35
vertex 6.4 0.02 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6.4 0.02 -0.35
vertex 6.71 0.02 -0.35
vertex 6.71 0.02 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6.4 0.02 -0.35
vertex 6.71 0.02 0
vertex 6.4 0.02 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6.71 0.33 -0.35
vertex 6.4 0.33 -0.35
vertex 6.4 0.33 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6.71 0.33 -0.35
vertex 6.4 0.33 0
vertex 6.71 0.33 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 6.4 0.33 -0.35
vertex 6.4 0.02 -0.35
vertex 6.4 0.02 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 6.4 0.33 -0.35
vertex 6.4 0.02 0
vertex 6.4 0.33 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 6.71 0.02 -0.35
vertex 6.71 0.33 -0.35
vertex 6.71 0.33 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 6.71 0.02 -0.35
vertex 6.71 0.33 0
vertex 6.71 0.02 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6.4 0.36 0
vertex 6.71 0.36 0
vertex 6.71 0.67 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6.4 0.36 0
vertex 6.71 0.67 0
vertex 6.4 0.67 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 6.4 0.67 -0.35
vertex 6.71 0.67 -0.35
vertex 6.71 0.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 6.4 0.67 -0.35
vertex 6.71 0.36 -0.35
vertex 6.4 0.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6.4 0.36 -0.35
vertex 6.71 0.36 -0.35
vertex 6.71 0.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6.4 0.36 -0.35
vertex 6.71 0.36 0
vertex 6.4 0.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6.71 0.67 -0.35
vertex 6.4 0.67 -0.35
vertex 6.4 0.67 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6.71 0.67 -0.35
vertex 6.4 0.67 0
vertex 6.71 0.67 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 6.4 0.67 -0.35
vertex 6.4 0.36 -0.35
vertex 6.4 0.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 6.4 0.67 -0.35
vertex 6.4 0.36 0
vertex 6.4 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 6.71 0.36 -0.35
vertex 6.71 0.67 -0.35
vertex 6.71 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 6.71 0.36 -0.35
vertex 6.71 0.67 0
vertex 6.71 0.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6.74 0.36 0
vertex 7.05 0.36 0
vertex 7.05 0.67 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6.74 0.36 0
vertex 7.05 0.67 0
vertex 6.74 0.67 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 6.74 0.67 -0.35
vertex 7.05 0.67 -0.35
vertex 7.05 0.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 6.74 0.67 -0.35
vertex 7.05 0.36 -0.35
vertex 6.74 0.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6.74 0.36 -0.35
vertex 7.05 0.36 -0.35
vertex 7.05 0.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6.74 0.36 -0.35
vertex 7.05 0.36 0
vertex 6.74 0.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7.05 0.67 -0.35
vertex 6.74 0.67 -0.35
vertex 6.74 0.67 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7.05 0.67 -0.35
vertex 6.74 0.67 0
vertex 7.05 0.67 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 6.74 0.67 -0.35
vertex 6.74 0.36 -0.35
vertex 6.74 0.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 6.74 0.67 -0.35
vertex 6.74 0.36 0
vertex 6.74 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 7.05 0.36 -0.35
vertex 7.05 0.67 -0.35
vertex 7.05 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 7.05 0.36 -0.35
vertex 7.05 0.67 0
vertex 7.05 0.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 7.08 0.36 0
vertex 7.39 0.36 0
vertex 7.39 0.67 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 7.08 0.36 0
vertex 7.39 0.67 0
vertex 7.08 0.67 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 7.08 0.67 -0.35
vertex 7.39 0.67 -0.35
vertex 7.39 0.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 7.08 0.67 -0.35
vertex 7.39 0.36 -0.35
vertex 7.08 0.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 7.08 0.36 -0.35
vertex 7.39 0.36 -0.35
vertex 7.39 0.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 7.08 0.36 -0.35
vertex 7.39 0.36 0
vertex 7.08 0.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7.39 0.67 -0.35
vertex 7.08 0.67 -0.35
vertex 7.08 0.67 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7.39 0.67 -0.35
vertex 7.08 0.67 0
vertex 7.39 0.67 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 7.08 0.67 -0.35
vertex 7.08 0.36 -0.35
vertex 7.08 0.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 7.08 0.67 -0.35
vertex 7.08 0.36 0
vertex 7.08 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 7.39 0.36 -0.35
vertex 7.39 0.67 -0.35
vertex 7.39 0.67 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 7.39 0.36 -0.35
vertex 7.39 0.67 0
vertex 7.39 0.36 0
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
vertex -8 -7 0.5
vertex 8 -7 0.5
vertex 8 7 0.5
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -8 -7 0.5
vertex 8 7 0.5
vertex -8 7 0.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -8 7 0
vertex 8 7 0
vertex 8 -7 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -8 7 0
vertex 8 -7 0
vertex -8 -7 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -8 -7 0
vertex 8 -7 0
vertex 8 -7 0.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -8 -7 0
vertex 8 -7 0.5
vertex -8 -7 0.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 8 7 0
vertex -8 7 0
vertex -8 7 0.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 8 7 0
vertex -8 7 0.5
vertex 8 7 0.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -8 7 0
vertex -8 -7 0
vertex -8 -7 0.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -8 7 0
vertex -8 -7 0.5
vertex -8 7 0.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 8 -7 0
vertex 8 7 0
vertex 8 7 0.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 8 -7 0
vertex 8 7 0.5
vertex 8 -7 0.5
endloop
endfacet
facet normal 0.63 -0.44 0.64
outer loop
vertex -6.41 -0.34 2.25
vertex -2.45 2.37 0.22
vertex -2.94 4.56 2.21
endloop
endfacet
facet normal 0.63 -0.44 0.64
outer loop
vertex -6.41 -0.34 2.25
vertex -2.94 4.56 2.21
vertex -6.89 1.86 4.23
endloop
endfacet
facet normal -0.63 0.44 -0.64
outer loop
vertex -7.15 2.03 3.98
vertex -3.19 4.74 1.95
vertex -2.71 2.54 -0.03
endloop
endfacet
facet normal -0.63 0.44 -0.64
outer loop
vertex -7.15 2.03 3.98
vertex -2.71 2.54 -0.03
vertex -6.66 -0.16 1.99
endloop
endfacet
facet normal 0.16 -0.73 -0.66
outer loop
vertex -6.66 -0.16 1.99
vertex -2.71 2.54 -0.03
vertex -2.45 2.37 0.22
endloop
endfacet
facet normal 0.16 -0.73 -0.66
outer loop
vertex -6.66 -0.16 1.99
vertex -2.45 2.37 0.22
vertex -6.41 -0.34 2.25
endloop
endfacet
facet normal -0.16 0.73 0.66
outer loop
vertex -3.19 4.74 1.95
vertex -7.15 2.03 3.98
vertex -6.89 1.86 4.23
endloop
endfacet
facet normal -0.16 0.73 0.66
outer loop
vertex -3.19 4.74 1.95
vertex -6.89 1.86 4.23
vertex -2.94 4.56 2.21
endloop
endfacet
facet normal -0.76 -0.52 0.39
outer loop
vertex -7.15 2.03 3.98
vertex -6.66 -0.16 1.99
vertex -6.41 -0.34 2.25
endloop
endfacet
facet normal -0.76 -0.52 0.39
outer loop
vertex -7.15 2.03 3.98
vertex -6.41 -0.34 2.25
vertex -6.89 1.86 4.23
endloop
endfacet
facet normal 0.76 0.52 -0.39
outer loop
vertex -2.71 2.54 -0.03
vertex -3.19 4.74 1.95
vertex -2.94 4.56 2.21
endloop
endfacet
facet normal 0.76 0.52 -0.39
outer loop
vertex -2.71 2.54 -0.03
vertex -2.94 4.56 2.21
vertex -2.45 2.37 0.22
endloop
endfacet
facet normal -0.58 0.78 0.21
outer loop
vertex -1.6 1.79 0.56
vertex -1.88 1.59 0.54
vertex -1.53 0.87 4.23
endloop
endfacet
facet normal -0.58 0.78 0.21
outer loop
vertex -1.6 1.79 0.56
vertex -1.53 0.87 4.23
vertex -1.3 1.04 4.24
endloop
endfacet
facet normal -0.95 -0.32 0.03
outer loop
vertex -1.88 1.59 0.54
vertex -1.78 1.26 0.47
vertex -1.44 0.61 4.17
endloop
endfacet
facet normal -0.95 -0.32 0.03
outer loop
vertex -1.88 1.59 0.54
vertex -1.44 0.61 4.17
vertex -1.53 0.87 4.23
endloop
endfacet
facet normal 0 -0.98 -0.17
outer loop
vertex -1.78 1.26 0.47
vertex -1.42 1.26 0.44
vertex -1.16 0.61 4.15
endloop
endfacet
facet normal 0 -0.98 -0.17
outer loop
vertex -1.78 1.26 0.47
vertex -1.16 0.61 4.15
vertex -1.44 0.61 4.17
endloop
endfacet
facet normal 0.95 -0.29 -0.12
outer loop
vertex -1.42 1.26 0.44
vertex -1.32 1.6 0.49
vertex -1.07 0.88 4.2
endloop
endfacet
facet normal 0.95 -0.29 -0.12
outer loop
vertex -1.42 1.26 0.44
vertex -1.07 0.88 4.2
vertex -1.16 0.61 4.15
endloop
endfacet
facet normal 0.59 0.8 0.12
outer loop
vertex -1.32 1.6 0.49
vertex -1.6 1.79 0.56
vertex -1.3 1.04 4.24
endloop
endfacet
facet normal 0.59 0.8 0.12
outer loop
vertex -1.32 1.6 0.49
vertex -1.3 1.04 4.24
vertex -1.07 0.88 4.2
endloop
endfacet
facet normal -0.08 0.19 -0.98
outer loop
vertex -1.6 1.79 0.56
vertex -1.78 1.26 0.47
vertex -1.88 1.59 0.54
endloop
endfacet
facet normal 0.08 -0.19 0.98
outer loop
vertex -1.3 1.04 4.24
vertex -1.53 0.87 4.23
vertex -1.44 0.61 4.17
endloop
endfacet
facet normal -0.08 0.19 -0.98
outer loop
vertex -1.6 1.79 0.56
vertex -1.42 1.26 0.44
vertex -1.78 1.26 0.47
endloop
endfacet
facet normal 0.08 -0.19 0.98
outer loop
vertex -1.3 1.04 4.24
vertex -1.44 0.61 4.17
vertex -1.16 0.61 4.15
endloop
endfacet
facet normal -0.08 0.19 -0.98
outer loop
vertex -1.6 1.79 0.56
vertex -1.32 1.6 0.49
vertex -1.42 1.26 0.44
endloop
endfacet
facet normal 0.08 -0.19 0.98
outer loop
vertex -1.3 1.04 4.24
vertex -1.16 0.61 4.15
vertex -1.07 0.88 4.2
endloop
endfacet
facet normal -0.59 0.81 0.01
outer loop
vertex -1.3 1.06 4.18
vertex -1.55 0.88 4.23
vertex -1.2 1.1 7.43
endloop
endfacet
facet normal -0.59 0.81 0.01
outer loop
vertex -1.3 1.06 4.18
vertex -1.2 1.1 7.43
vertex -0.9 1.32 7.38
endloop
endfacet
facet normal -0.95 -0.3 0.12
outer loop
vertex -1.55 0.88 4.23
vertex -1.45 0.59 4.23
vertex -1.09 0.74 7.44
endloop
endfacet
facet normal -0.95 -0.3 0.12
outer loop
vertex -1.55 0.88 4.23
vertex -1.09 0.74 7.44
vertex -1.2 1.1 7.43
endloop
endfacet
facet normal 0 -1 0.05
outer loop
vertex -1.45 0.59 4.23
vertex -1.15 0.59 4.19
vertex -0.71 0.74 7.39
endloop
endfacet
facet normal 0 -1 0.05
outer loop
vertex -1.45 0.59 4.23
vertex -0.71 0.74 7.39
vertex -1.09 0.74 7.44
endloop
endfacet
facet normal 0.94 -0.32 -0.11
outer loop
vertex -1.15 0.59 4.19
vertex -1.05 0.88 4.16
vertex -0.6 1.1 7.36
endloop
endfacet
facet normal 0.94 -0.32 -0.11
outer loop
vertex -1.15 0.59 4.19
vertex -0.6 1.1 7.36
vertex -0.71 0.74 7.39
endloop
endfacet
facet normal 0.58 0.8 -0.14
outer loop
vertex -1.05 0.88 4.16
vertex -1.3 1.06 4.18
vertex -0.9 1.32 7.38
endloop
endfacet
facet normal 0.58 0.8 -0.14
outer loop
vertex -1.05 0.88 4.16
vertex -0.9 1.32 7.38
vertex -0.6 1.1 7.36
endloop
endfacet
facet normal -0.12 -0.06 -0.99
outer loop
vertex -1.3 1.06 4.18
vertex -1.45 0.59 4.23
vertex -1.55 0.88 4.23
endloop
endfacet
facet normal 0.12 0.06 0.99
outer loop
vertex -0.9 1.32 7.38
vertex -1.2 1.1 7.43
vertex -1.09 0.74 7.44
endloop
endfacet
facet normal -0.12 -0.06 -0.99
outer loop
vertex -1.3 1.06 4.18
vertex -1.15 0.59 4.19
vertex -1.45 0.59 4.23
endloop
endfacet
facet normal 0.12 0.06 0.99
outer loop
vertex -0.9 1.32 7.38
vertex -1.09 0.74 7.44
vertex -0.71 0.74 7.39
endloop
endfacet
facet normal -0.12 -0.06 -0.99
outer loop
vertex -1.3 1.06 4.18
vertex -1.05 0.88 4.16
vertex -1.15 0.59 4.19
endloop
endfacet
facet normal 0.12 0.06 0.99
outer loop
vertex -0.9 1.32 7.38
vertex -0.71 0.74 7.39
vertex -0.6 1.1 7.36
endloop
endfacet
facet normal -0.59 0.79 0.15
outer loop
vertex 1.6 2.09 0.56
vertex 1.32 1.89 0.5
vertex 1.17 1.08 4.2
endloop
endfacet
facet normal -0.59 0.79 0.15
outer loop
vertex 1.6 2.09 0.56
vertex 1.17 1.08 4.2
vertex 1.4 1.23 4.25
endloop
endfacet
facet normal -0.95 -0.29 -0.1
outer loop
vertex 1.32 1.89 0.5
vertex 1.42 1.56 0.44
vertex 1.26 0.81 4.15
endloop
endfacet
facet normal -0.95 -0.29 -0.1
outer loop
vertex 1.32 1.89 0.5
vertex 1.26 0.81 4.15
vertex 1.17 1.08 4.2
endloop
endfacet
facet normal 0 -0.98 -0.2
outer loop
vertex 1.42 1.56 0.44
vertex 1.78 1.56 0.46
vertex 1.54 0.81 4.17
endloop
endfacet
facet normal 0 -0.98 -0.2
outer loop
vertex 1.42 1.56 0.44
vertex 1.54 0.81 4.17
vertex 1.26 0.81 4.15
endloop
endfacet
facet normal 0.95 -0.32 0
outer loop
vertex 1.78 1.56 0.46
vertex 1.88 1.89 0.53
vertex 1.63 1.07 4.23
endloop
endfacet
facet normal 0.95 -0.32 0
outer loop
vertex 1.78 1.56 0.46
vertex 1.63 1.07 4.23
vertex 1.54 0.81 4.17
endloop
endfacet
facet normal 0.59 0.78 0.21
outer loop
vertex 1.88 1.89 0.53
vertex 1.6 2.09 0.56
vertex 1.4 1.23 4.25
endloop
endfacet
facet normal 0.59 0.78 0.21
outer loop
vertex 1.88 1.89 0.53
vertex 1.4 1.23 4.25
vertex 1.63 1.07 4.23
endloop
endfacet
facet normal 0.05 0.21 -0.98
outer loop
vertex 1.6 2.09 0.56
vertex 1.42 1.56 0.44
vertex 1.32 1.89 0.5
endloop
endfacet
facet normal -0.05 -0.21 0.98
outer loop
vertex 1.4 1.23 4.25
vertex 1.17 1.08 4.2
vertex 1.26 0.81 4.15
endloop
endfacet
facet normal 0.05 0.21 -0.98
outer loop
vertex 1.6 2.09 0.56
vertex 1.78 1.56 0.46
vertex 1.42 1.56 0.44
endloop
endfacet
facet normal -0.05 -0.21 0.98
outer loop
vertex 1.4 1.23 4.25
vertex 1.26 0.81 4.15
vertex 1.54 0.81 4.17
endloop
endfacet
facet normal 0.05 0.21 -0.98
outer loop
vertex 1.6 2.09 0.56
vertex 1.88 1.89 0.53
vertex 1.78 1.56 0.46
endloop
endfacet
facet normal -0.05 -0.21 0.98
outer loop
vertex 1.4 1.23 4.25
vertex 1.54 0.81 4.17
vertex 1.63 1.07 4.23
endloop
endfacet
facet normal -0.58 0.81 -0.11
outer loop
vertex 1.4 1.26 4.2
vertex 1.16 1.08 4.16
vertex 0.6 1.1 7.35
endloop
endfacet
facet normal -0.58 0.81 -0.11
outer loop
vertex 1.4 1.26 4.2
vertex 0.6 1.1 7.35
vertex 0.9 1.32 7.4
endloop
endfacet
facet normal -0.94 -0.31 -0.16
outer loop
vertex 1.16 1.08 4.16
vertex 1.25 0.79 4.18
vertex 0.71 0.74 7.37
endloop
endfacet
facet normal -0.94 -0.31 -0.16
outer loop
vertex 1.16 1.08 4.16
vertex 0.71 0.74 7.37
vertex 0.6 1.1 7.35
endloop
endfacet
facet normal 0 -1 -0.01
outer loop
vertex 1.25 0.79 4.18
vertex 1.55 0.79 4.22
vertex 1.09 0.74 7.43
endloop
endfacet
facet normal 0 -1 -0.01
outer loop
vertex 1.25 0.79 4.18
vertex 1.09 0.74 7.43
vertex 0.71 0.74 7.37
endloop
endfacet
facet normal 0.94 -0.31 0.13
outer loop
vertex 1.55 0.79 4.22
vertex 1.64 1.08 4.24
vertex 1.2 1.1 7.45
endloop
endfacet
facet normal 0.94 -0.31 0.13
outer loop
vertex 1.55 0.79 4.22
vertex 1.2 1.1 7.45
vertex 1.09 0.74 7.43
endloop
endfacet
facet normal 0.58 0.81 0.08
outer loop
vertex 1.64 1.08 4.24
vertex 1.4 1.26 4.2
vertex 0.9 1.32 7.4
endloop
endfacet
facet normal 0.58 0.81 0.08
outer loop
vertex 1.64 1.08 4.24
vertex 0.9 1.32 7.4
vertex 1.2 1.1 7.45
endloop
endfacet
facet normal 0.15 0 -0.99
outer loop
vertex 1.4 1.26 4.2
vertex 1.25 0.79 4.18
vertex 1.16 1.08 4.16
endloop
endfacet
facet normal -0.15 0 0.99
outer loop
vertex 0.9 1.32 7.4
vertex 0.6 1.1 7.35
vertex 0.71 0.74 7.37
endloop
endfacet
facet normal 0.15 0 -0.99
outer loop
vertex 1.4 1.26 4.2
vertex 1.55 0.79 4.22
vertex 1.25 0.79 4.18
endloop
endfacet
facet normal -0.15 0 0.99
outer loop
vertex 0.9 1.32 7.4
vertex 0.71 0.74 7.37
vertex 1.09 0.74 7.43
endloop
endfacet
facet normal 0.15 0 -0.99
outer loop
vertex 1.4 1.26 4.2
vertex 1.64 1.08 4.24
vertex 1.55 0.79 4.22
endloop
endfacet
facet normal -0.15 0 0.99
outer loop
vertex 0.9 1.32 7.4
vertex 1.09 0.74 7.43
vertex 1.2 1.1 7.45
endloop
endfacet
facet normal 0 -0.2 0.98
outer loop
vertex -1.1 0.21 10.27
vertex 1.1 0.21 10.27
vertex 1.1 1.19 10.47
endloop
endfacet
facet normal 0 -0.2 0.98
outer loop
vertex -1.1 0.21 10.27
vertex 1.1 1.19 10.47
vertex -1.1 1.19 10.47
endloop
endfacet
facet normal 0 0.2 -0.98
outer loop
vertex -1.1 1.79 7.53
vertex 1.1 1.79 7.53
vertex 1.1 0.81 7.33
endloop
endfacet
facet normal 0 0.2 -0.98
outer loop
vertex -1.1 1.79 7.53
vertex 1.1 0.81 7.33
vertex -1.1 0.81 7.33
endloop
endfacet
facet normal 0 -0.98 -0.2
outer loop
vertex -1.1 0.81 7.33
vertex 1.1 0.81 7.33
vertex 1.1 0.21 10.27
endloop
endfacet
facet normal 0 -0.98 -0.2
outer loop
vertex -1.1 0.81 7.33
vertex 1.1 0.21 10.27
vertex -1.1 0.21 10.27
endloop
endfacet
facet normal 0 0.98 0.2
outer loop
vertex 1.1 1.79 7.53
vertex -1.1 1.79 7.53
vertex -1.1 1.19 10.47
endloop
endfacet
facet normal 0 0.98 0.2
outer loop
vertex 1.1 1.79 7.53
vertex -1.1 1.19 10.47
vertex 1.1 1.19 10.47
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.1 1.79 7.53
vertex -1.1 0.81 7.33
vertex -1.1 0.21 10.27
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.1 1.79 7.53
vertex -1.1 0.21 10.27
vertex -1.1 1.19 10.47
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.1 0.81 7.33
vertex 1.1 1.79 7.53
vertex 1.1 1.19 10.47
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.1 0.81 7.33
vertex 1.1 1.19 10.47
vertex 1.1 0.21 10.27
endloop
endfacet
facet normal -0.57 0.63 -0.52
outer loop
vertex -1.33 1.03 9.8
vertex -1.11 1.04 9.58
vertex -2.51 -1.49 8.03
endloop
endfacet
facet normal -0.57 0.63 -0.52
outer loop
vertex -1.33 1.03 9.8
vertex -2.51 -1.49 8.03
vertex -2.67 -1.5 8.2
endloop
endfacet
facet normal 0.49 0.24 -0.84
outer loop
vertex -1.11 1.04 9.58
vertex -0.88 0.86 9.67
vertex -2.33 -1.63 8.1
endloop
endfacet
facet normal 0.49 0.24 -0.84
outer loop
vertex -1.11 1.04 9.58
vertex -2.33 -1.63 8.1
vertex -2.51 -1.49 8.03
endloop
endfacet
facet normal 0.87 -0.5 -0.01
outer loop
vertex -0.88 0.86 9.67
vertex -0.95 0.73 9.93
vertex -2.39 -1.73 8.3
endloop
endfacet
facet normal 0.87 -0.5 -0.01
outer loop
vertex -0.88 0.86 9.67
vertex -2.39 -1.73 8.3
vertex -2.33 -1.63 8.1
endloop
endfacet
facet normal 0.04 -0.57 0.82
outer loop
vertex -0.95 0.73 9.93
vertex -1.23 0.83 10.02
vertex -2.6 -1.65 8.37
endloop
endfacet
facet normal 0.04 -0.57 0.82
outer loop
vertex -0.95 0.73 9.93
vertex -2.6 -1.65 8.37
vertex -2.39 -1.73 8.3
endloop
endfacet
facet normal -0.85 0.13 0.51
outer loop
vertex -1.23 0.83 10.02
vertex -1.33 1.03 9.8
vertex -2.67 -1.5 8.2
endloop
endfacet
facet normal -0.85 0.13 0.51
outer loop
vertex -1.23 0.83 10.02
vertex -2.67 -1.5 8.2
vertex -2.6 -1.65 8.37
endloop
endfacet
facet normal 0.43 0.76 0.49
outer loop
vertex -1.33 1.03 9.8
vertex -0.88 0.86 9.67
vertex -1.11 1.04 9.58
endloop
endfacet
facet normal -0.43 -0.76 -0.49
outer loop
vertex -2.67 -1.5 8.2
vertex -2.51 -1.49 8.03
vertex -2.33 -1.63 8.1
endloop
endfacet
facet normal 0.43 0.76 0.49
outer loop
vertex -1.33 1.03 9.8
vertex -0.95 0.73 9.93
vertex -0.88 0.86 9.67
endloop
endfacet
facet normal -0.43 -0.76 -0.49
outer loop
vertex -2.67 -1.5 8.2
vertex -2.33 -1.63 8.1
vertex -2.39 -1.73 8.3
endloop
endfacet
facet normal 0.43 0.76 0.49
outer loop
vertex -1.33 1.03 9.8
vertex -1.23 0.83 10.02
vertex -0.95 0.73 9.93
endloop
endfacet
facet normal -0.43 -0.76 -0.49
outer loop
vertex -2.67 -1.5 8.2
vertex -2.39 -1.73 8.3
vertex -2.6 -1.65 8.37
endloop
endfacet
facet normal -0.82 0.08 -0.57
outer loop
vertex -2.7 -1.62 8.2
vertex -2.57 -1.55 8.02
vertex -2.25 -5.16 7.05
endloop
endfacet
facet normal -0.82 0.08 -0.57
outer loop
vertex -2.7 -1.62 8.2
vertex -2.25 -5.16 7.05
vertex -2.36 -5.21 7.2
endloop
endfacet
facet normal 0.29 0.27 -0.92
outer loop
vertex -2.57 -1.55 8.02
vertex -2.34 -1.56 8.09
vertex -2.07 -5.16 7.11
endloop
endfacet
facet normal 0.29 0.27 -0.92
outer loop
vertex -2.57 -1.55 8.02
vertex -2.07 -5.16 7.11
vertex -2.25 -5.16 7.05
endloop
endfacet
facet normal 1 0.07 0
outer loop
vertex -2.34 -1.56 8.09
vertex -2.34 -1.62 8.31
vertex -2.07 -5.21 7.29
endloop
endfacet
facet normal 1 0.07 0
outer loop
vertex -2.34 -1.56 8.09
vertex -2.07 -5.21 7.29
vertex -2.07 -5.16 7.11
endloop
endfacet
facet normal 0.33 -0.24 0.91
outer loop
vertex -2.34 -1.62 8.31
vertex -2.56 -1.66 8.38
vertex -2.25 -5.24 7.35
endloop
endfacet
facet normal 0.33 -0.24 0.91
outer loop
vertex -2.34 -1.62 8.31
vertex -2.25 -5.24 7.35
vertex -2.07 -5.21 7.29
endloop
endfacet
facet normal -0.79 -0.23 0.56
outer loop
vertex -2.56 -1.66 8.38
vertex -2.7 -1.62 8.2
vertex -2.36 -5.21 7.2
endloop
endfacet
facet normal -0.79 -0.23 0.56
outer loop
vertex -2.56 -1.66 8.38
vertex -2.36 -5.21 7.2
vertex -2.25 -5.24 7.35
endloop
endfacet
facet normal -0.08 0.96 0.27
outer loop
vertex -2.7 -1.62 8.2
vertex -2.34 -1.56 8.09
vertex -2.57 -1.55 8.02
endloop
endfacet
facet normal 0.08 -0.96 -0.27
outer loop
vertex -2.36 -5.21 7.2
vertex -2.25 -5.16 7.05
vertex -2.07 -5.16 7.11
endloop
endfacet
facet normal -0.08 0.96 0.27
outer loop
vertex -2.7 -1.62 8.2
vertex -2.34 -1.62 8.31
vertex -2.34 -1.56 8.09
endloop
endfacet
facet normal 0.08 -0.96 -0.27
outer loop
vertex -2.36 -5.21 7.2
vertex -2.07 -5.16 7.11
vertex -2.07 -5.21 7.29
endloop
endfacet
facet normal -0.08 0.96 0.27
outer loop
vertex -2.7 -1.62 8.2
vertex -2.56 -1.66 8.38
vertex -2.34 -1.62 8.31
endloop
endfacet
facet normal 0.08 -0.96 -0.27
outer loop
vertex -2.36 -5.21 7.2
vertex -2.07 -5.21 7.29
vertex -2.25 -5.24 7.35
endloop
endfacet
facet normal -0.15 0.96 0.22
outer loop
vertex -2.78 -5.05 7.47
vertex -1.78 -4.9 7.47
vertex -1.79 -4.84 7.18
endloop
endfacet
facet normal -0.15 0.96 0.22
outer loop
vertex -2.78 -5.05 7.47
vertex -1.79 -4.84 7.18
vertex -2.79 -4.99 7.18
endloop
endfacet
facet normal 0.15 -0.96 -0.22
outer loop
vertex -2.62 -6.1 6.93
vertex -1.62 -5.95 6.93
vertex -1.61 -6.01 7.22
endloop
endfacet
facet normal 0.15 -0.96 -0.22
outer loop
vertex -2.62 -6.1 6.93
vertex -1.61 -6.01 7.22
vertex -2.61 -6.16 7.22
endloop
endfacet
facet normal 0.03 -0.22 0.98
outer loop
vertex -2.61 -6.16 7.22
vertex -1.61 -6.01 7.22
vertex -1.78 -4.9 7.47
endloop
endfacet
facet normal 0.03 -0.22 0.98
outer loop
vertex -2.61 -6.16 7.22
vertex -1.78 -4.9 7.47
vertex -2.78 -5.05 7.47
endloop
endfacet
facet normal -0.03 0.22 -0.98
outer loop
vertex -1.62 -5.95 6.93
vertex -2.62 -6.1 6.93
vertex -2.79 -4.99 7.18
endloop
endfacet
facet normal -0.03 0.22 -0.98
outer loop
vertex -1.62 -5.95 6.93
vertex -2.79 -4.99 7.18
vertex -1.79 -4.84 7.18
endloop
endfacet
facet normal -0.99 -0.15 0
outer loop
vertex -2.62 -6.1 6.93
vertex -2.61 -6.16 7.22
vertex -2.78 -5.05 7.47
endloop
endfacet
facet normal -0.99 -0.15 0
outer loop
vertex -2.62 -6.1 6.93
vertex -2.78 -5.05 7.47
vertex -2.79 -4.99 7.18
endloop
endfacet
facet normal 0.99 0.15 0
outer loop
vertex -1.61 -6.01 7.22
vertex -1.62 -5.95 6.93
vertex -1.79 -4.84 7.18
endloop
endfacet
facet normal 0.99 0.15 0
outer loop
vertex -1.61 -6.01 7.22
vertex -1.79 -4.84 7.18
vertex -1.78 -4.9 7.47
endloop
endfacet
facet normal 0.48 0.79 -0.37
outer loop
vertex -2.63 -5.12 7.29
vertex -2.75 -5.09 7.21
vertex -2.99 -4.68 7.78
endloop
endfacet
facet normal 0.48 0.79 -0.37
outer loop
vertex -2.63 -5.12 7.29
vertex -2.99 -4.68 7.78
vertex -2.9 -4.7 7.84
endloop
endfacet
facet normal -0.63 0.48 -0.61
outer loop
vertex -2.75 -5.09 7.21
vertex -2.85 -5.18 7.24
vertex -3.07 -4.75 7.81
endloop
endfacet
facet normal -0.63 0.48 -0.61
outer loop
vertex -2.75 -5.09 7.21
vertex -3.07 -4.75 7.81
vertex -2.99 -4.68 7.78
endloop
endfacet
facet normal -0.88 -0.47 0.02
outer loop
vertex -2.85 -5.18 7.24
vertex -2.8 -5.28 7.34
vertex -3.03 -4.82 7.88
endloop
endfacet
facet normal -0.88 -0.47 0.02
outer loop
vertex -2.85 -5.18 7.24
vertex -3.03 -4.82 7.88
vertex -3.07 -4.75 7.81
endloop
endfacet
facet normal 0.07 -0.75 0.66
outer loop
vertex -2.8 -5.28 7.34
vertex -2.66 -5.24 7.37
vertex -2.92 -4.79 7.9
endloop
endfacet
facet normal 0.07 -0.75 0.66
outer loop
vertex -2.8 -5.28 7.34
vertex -2.92 -4.79 7.9
vertex -3.03 -4.82 7.88
endloop
endfacet
facet normal 0.91 0.03 0.41
outer loop
vertex -2.66 -5.24 7.37
vertex -2.63 -5.12 7.29
vertex -2.9 -4.7 7.84
endloop
endfacet
facet normal 0.91 0.03 0.41
outer loop
vertex -2.66 -5.24 7.37
vertex -2.9 -4.7 7.84
vertex -2.92 -4.79 7.9
endloop
endfacet
facet normal 0.33 -0.58 -0.74
outer loop
vertex -2.63 -5.12 7.29
vertex -2.85 -5.18 7.24
vertex -2.75 -5.09 7.21
endloop
endfacet
facet normal -0.33 0.58 0.74
outer loop
vertex -2.9 -4.7 7.84
vertex -2.99 -4.68 7.78
vertex -3.07 -4.75 7.81
endloop
endfacet
facet normal 0.33 -0.58 -0.74
outer loop
vertex -2.63 -5.12 7.29
vertex -2.8 -5.28 7.34
vertex -2.85 -5.18 7.24
endloop
endfacet
facet normal -0.33 0.58 0.74
outer loop
vertex -2.9 -4.7 7.84
vertex -3.07 -4.75 7.81
vertex -3.03 -4.82 7.88
endloop
endfacet
facet normal 0.33 -0.58 -0.74
outer loop
vertex -2.63 -5.12 7.29
vertex -2.66 -5.24 7.37
vertex -2.8 -5.28 7.34
endloop
endfacet
facet normal -0.33 0.58 0.74
outer loop
vertex -2.9 -4.7 7.84
vertex -3.03 -4.82 7.88
vertex -2.92 -4.79 7.9
endloop
endfacet
facet normal 0.16 0.85 -0.51
outer loop
vertex -2.93 -4.67 7.84
vertex -2.99 -4.71 7.76
vertex -3.18 -4.6 7.88
endloop
endfacet
facet normal 0.16 0.85 -0.51
outer loop
vertex -2.93 -4.67 7.84
vertex -3.18 -4.6 7.88
vertex -3.16 -4.59 7.91
endloop
endfacet
facet normal -0.53 -0.02 -0.85
outer loop
vertex -2.99 -4.71 7.76
vertex -3.04 -4.8 7.79
vertex -3.2 -4.64 7.89
endloop
endfacet
facet normal -0.53 -0.02 -0.85
outer loop
vertex -2.99 -4.71 7.76
vertex -3.2 -4.64 7.89
vertex -3.18 -4.6 7.88
endloop
endfacet
facet normal -0.68 -0.73 0.05
outer loop
vertex -3.04 -4.8 7.79
vertex -3.01 -4.82 7.9
vertex -3.19 -4.65 7.94
endloop
endfacet
facet normal -0.68 -0.73 0.05
outer loop
vertex -3.04 -4.8 7.79
vertex -3.19 -4.65 7.94
vertex -3.2 -4.64 7.89
endloop
endfacet
facet normal -0.08 -0.31 0.95
outer loop
vertex -3.01 -4.82 7.9
vertex -2.95 -4.74 7.93
vertex -3.16 -4.62 7.95
endloop
endfacet
facet normal -0.08 -0.31 0.95
outer loop
vertex -3.01 -4.82 7.9
vertex -3.16 -4.62 7.95
vertex -3.19 -4.65 7.94
endloop
endfacet
facet normal 0.43 0.67 0.6
outer loop
vertex -2.95 -4.74 7.93
vertex -2.93 -4.67 7.84
vertex -3.16 -4.59 7.91
endloop
endfacet
facet normal 0.43 0.67 0.6
outer loop
vertex -2.95 -4.74 7.93
vertex -3.16 -4.59 7.91
vertex -3.16 -4.62 7.95
endloop
endfacet
facet normal 0.8 -0.53 -0.28
outer loop
vertex -2.93 -4.67 7.84
vertex -3.04 -4.8 7.79
vertex -2.99 -4.71 7.76
endloop
endfacet
facet normal -0.8 0.53 0.28
outer loop
vertex -3.16 -4.59 7.91
vertex -3.18 -4.6 7.88
vertex -3.2 -4.64 7.89
endloop
endfacet
facet normal 0.8 -0.53 -0.28
outer loop
vertex -2.93 -4.67 7.84
vertex -3.01 -4.82 7.9
vertex -3.04 -4.8 7.79
endloop
endfacet
facet normal -0.8 0.53 0.28
outer loop
vertex -3.16 -4.59 7.91
vertex -3.2 -4.64 7.89
vertex -3.19 -4.65 7.94
endloop
endfacet
facet normal 0.8 -0.53 -0.28
outer loop
vertex -2.93 -4.67 7.84
vertex -2.95 -4.74 7.93
vertex -3.01 -4.82 7.9
endloop
endfacet
facet normal -0.8 0.53 0.28
outer loop
vertex -3.16 -4.59 7.91
vertex -3.19 -4.65 7.94
vertex -3.16 -4.62 7.95
endloop
endfacet
facet normal 0.68 0.6 -0.41
outer loop
vertex -2.45 -4.99 7.32
vertex -2.56 -4.94 7.23
vertex -2.73 -4.26 7.93
endloop
endfacet
facet normal 0.68 0.6 -0.41
outer loop
vertex -2.45 -4.99 7.32
vertex -2.73 -4.26 7.93
vertex -2.65 -4.31 8
endloop
endfacet
facet normal -0.46 0.58 -0.67
outer loop
vertex -2.56 -4.94 7.23
vertex -2.68 -5 7.27
vertex -2.83 -4.31 7.96
endloop
endfacet
facet normal -0.46 0.58 -0.67
outer loop
vertex -2.56 -4.94 7.23
vertex -2.83 -4.31 7.96
vertex -2.73 -4.26 7.93
endloop
endfacet
facet normal -0.97 -0.23 0.02
outer loop
vertex -2.68 -5 7.27
vertex -2.66 -5.09 7.37
vertex -2.81 -4.38 8.04
endloop
endfacet
facet normal -0.97 -0.23 0.02
outer loop
vertex -2.68 -5 7.27
vertex -2.81 -4.38 8.04
vertex -2.83 -4.31 7.96
endloop
endfacet
facet normal -0.15 -0.69 0.71
outer loop
vertex -2.66 -5.09 7.37
vertex -2.52 -5.09 7.4
vertex -2.7 -4.38 8.06
endloop
endfacet
facet normal -0.15 -0.69 0.71
outer loop
vertex -2.66 -5.09 7.37
vertex -2.7 -4.38 8.06
vertex -2.81 -4.38 8.04
endloop
endfacet
facet normal 0.88 -0.18 0.44
outer loop
vertex -2.52 -5.09 7.4
vertex -2.45 -4.99 7.32
vertex -2.65 -4.31 8
endloop
endfacet
facet normal 0.88 -0.18 0.44
outer loop
vertex -2.52 -5.09 7.4
vertex -2.65 -4.31 8
vertex -2.7 -4.38 8.06
endloop
endfacet
facet normal 0.18 -0.7 -0.69
outer loop
vertex -2.45 -4.99 7.32
vertex -2.68 -5 7.27
vertex -2.56 -4.94 7.23
endloop
endfacet
facet normal -0.18 0.7 0.69
outer loop
vertex -2.65 -4.31 8
vertex -2.73 -4.26 7.93
vertex -2.83 -4.31 7.96
endloop
endfacet
facet normal 0.18 -0.7 -0.69
outer loop
vertex -2.45 -4.99 7.32
vertex -2.66 -5.09 7.37
vertex -2.68 -5 7.27
endloop
endfacet
facet normal -0.18 0.7 0.69
outer loop
vertex -2.65 -4.31 8
vertex -2.83 -4.31 7.96
vertex -2.81 -4.38 8.04
endloop
endfacet
facet normal 0.18 -0.7 -0.69
outer loop
vertex -2.45 -4.99 7.32
vertex -2.52 -5.09 7.4
vertex -2.66 -5.09 7.37
endloop
endfacet
facet normal -0.18 0.7 0.69
outer loop
vertex -2.65 -4.31 8
vertex -2.81 -4.38 8.04
vertex -2.7 -4.38 8.06
endloop
endfacet
facet normal 0.66 0.57 -0.49
outer loop
vertex -2.66 -4.3 8
vertex -2.73 -4.28 7.92
vertex -2.87 -3.92 8.16
endloop
endfacet
facet normal 0.66 0.57 -0.49
outer loop
vertex -2.66 -4.3 8
vertex -2.87 -3.92 8.16
vertex -2.83 -3.93 8.19
endloop
endfacet
facet normal -0.44 0.37 -0.81
outer loop
vertex -2.73 -4.28 7.92
vertex -2.83 -4.33 7.95
vertex -2.91 -3.94 8.17
endloop
endfacet
facet normal -0.44 0.37 -0.81
outer loop
vertex -2.73 -4.28 7.92
vertex -2.91 -3.94 8.17
vertex -2.87 -3.92 8.16
endloop
endfacet
facet normal -0.97 -0.23 0.04
outer loop
vertex -2.83 -4.33 7.95
vertex -2.81 -4.38 8.05
vertex -2.9 -3.96 8.21
endloop
endfacet
facet normal -0.97 -0.23 0.04
outer loop
vertex -2.83 -4.33 7.95
vertex -2.9 -3.96 8.21
vertex -2.91 -3.94 8.17
endloop
endfacet
facet normal -0.19 -0.4 0.9
outer loop
vertex -2.81 -4.38 8.05
vertex -2.71 -4.36 8.08
vertex -2.86 -3.95 8.23
endloop
endfacet
facet normal -0.19 -0.4 0.9
outer loop
vertex -2.81 -4.38 8.05
vertex -2.86 -3.95 8.23
vertex -2.9 -3.96 8.21
endloop
endfacet
facet normal 0.82 0.09 0.57
outer loop
vertex -2.71 -4.36 8.08
vertex -2.66 -4.3 8
vertex -2.83 -3.93 8.19
endloop
endfacet
facet normal 0.82 0.09 0.57
outer loop
vertex -2.71 -4.36 8.08
vertex -2.83 -3.93 8.19
vertex -2.86 -3.95 8.23
endloop
endfacet
facet normal 0.28 -0.86 -0.43
outer loop
vertex -2.66 -4.3 8
vertex -2.83 -4.33 7.95
vertex -2.73 -4.28 7.92
endloop
endfacet
facet normal -0.28 0.86 0.43
outer loop
vertex -2.83 -3.93 8.19
vertex -2.87 -3.92 8.16
vertex -2.91 -3.94 8.17
endloop
endfacet
facet normal 0.28 -0.86 -0.43
outer loop
vertex -2.66 -4.3 8
vertex -2.81 -4.38 8.05
vertex -2.83 -4.33 7.95
endloop
endfacet
facet normal -0.28 0.86 0.43
outer loop
vertex -2.83 -3.93 8.19
vertex -2.91 -3.94 8.17
vertex -2.9 -3.96 8.21
endloop
endfacet
facet normal 0.28 -0.86 -0.43
outer loop
vertex -2.66 -4.3 8
vertex -2.71 -4.36 8.08
vertex -2.81 -4.38 8.05
endloop
endfacet
facet normal -0.28 0.86 0.43
outer loop
vertex -2.83 -3.93 8.19
vertex -2.9 -3.96 8.21
vertex -2.86 -3.95 8.23
endloop
endfacet
facet normal 0.74 0.53 -0.42
outer loop
vertex -2.16 -4.93 7.32
vertex -2.26 -4.87 7.24
vertex -2.38 -4.11 7.99
endloop
endfacet
facet normal 0.74 0.53 -0.42
outer loop
vertex -2.16 -4.93 7.32
vertex -2.38 -4.11 7.99
vertex -2.31 -4.16 8.06
endloop
endfacet
facet normal -0.4 0.61 -0.68
outer loop
vertex -2.26 -4.87 7.24
vertex -2.39 -4.92 7.27
vertex -2.48 -4.15 8.01
endloop
endfacet
facet normal -0.4 0.61 -0.68
outer loop
vertex -2.26 -4.87 7.24
vertex -2.48 -4.15 8.01
vertex -2.38 -4.11 7.99
endloop
endfacet
facet normal -0.99 -0.13 0.01
outer loop
vertex -2.39 -4.92 7.27
vertex -2.37 -5.02 7.38
vertex -2.47 -4.22 8.1
endloop
endfacet
facet normal -0.99 -0.13 0.01
outer loop
vertex -2.39 -4.92 7.27
vertex -2.47 -4.22 8.1
vertex -2.48 -4.15 8.01
endloop
endfacet
facet normal -0.21 -0.67 0.71
outer loop
vertex -2.37 -5.02 7.38
vertex -2.23 -5.02 7.41
vertex -2.36 -4.23 8.12
endloop
endfacet
facet normal -0.21 -0.67 0.71
outer loop
vertex -2.37 -5.02 7.38
vertex -2.36 -4.23 8.12
vertex -2.47 -4.22 8.1
endloop
endfacet
facet normal 0.86 -0.26 0.45
outer loop
vertex -2.23 -5.02 7.41
vertex -2.16 -4.93 7.32
vertex -2.31 -4.16 8.06
endloop
endfacet
facet normal 0.86 -0.26 0.45
outer loop
vertex -2.23 -5.02 7.41
vertex -2.31 -4.16 8.06
vertex -2.36 -4.23 8.12
endloop
endfacet
facet normal 0.11 -0.73 -0.68
outer loop
vertex -2.16 -4.93 7.32
vertex -2.39 -4.92 7.27
vertex -2.26 -4.87 7.24
endloop
endfacet
facet normal -0.11 0.73 0.68
outer loop
vertex -2.31 -4.16 8.06
vertex -2.38 -4.11 7.99
vertex -2.48 -4.15 8.01
endloop
endfacet
facet normal 0.11 -0.73 -0.68
outer loop
vertex -2.16 -4.93 7.32
vertex -2.37 -5.02 7.38
vertex -2.39 -4.92 7.27
endloop
endfacet
facet normal -0.11 0.73 0.68
outer loop
vertex -2.31 -4.16 8.06
vertex -2.48 -4.15 8.01
vertex -2.47 -4.22 8.1
endloop
endfacet
facet normal 0.11 -0.73 -0.68
outer loop
vertex -2.16 -4.93 7.32
vertex -2.23 -5.02 7.41
vertex -2.37 -5.02 7.38
endloop
endfacet
facet normal -0.11 0.73 0.68
outer loop
vertex -2.31 -4.16 8.06
vertex -2.47 -4.22 8.1
vertex -2.36 -4.23 8.12
endloop
endfacet
facet normal 0.75 0.45 -0.49
outer loop
vertex -2.31 -4.16 8.06
vertex -2.38 -4.13 7.98
vertex -2.46 -3.67 8.27
endloop
endfacet
facet normal 0.75 0.45 -0.49
outer loop
vertex -2.31 -4.16 8.06
vertex -2.46 -3.67 8.27
vertex -2.43 -3.69 8.3
endloop
endfacet
facet normal -0.38 0.45 -0.81
outer loop
vertex -2.38 -4.13 7.98
vertex -2.48 -4.16 8.01
vertex -2.51 -3.69 8.28
endloop
endfacet
facet normal -0.38 0.45 -0.81
outer loop
vertex -2.38 -4.13 7.98
vertex -2.51 -3.69 8.28
vertex -2.46 -3.67 8.27
endloop
endfacet
facet normal -1 -0.08 0.04
outer loop
vertex -2.48 -4.16 8.01
vertex -2.47 -4.21 8.1
vertex -2.5 -3.71 8.32
endloop
endfacet
facet normal -1 -0.08 0.04
outer loop
vertex -2.48 -4.16 8.01
vertex -2.5 -3.71 8.32
vertex -2.51 -3.69 8.28
endloop
endfacet
facet normal -0.25 -0.4 0.88
outer loop
vertex -2.47 -4.21 8.1
vertex -2.37 -4.21 8.14
vertex -2.46 -3.71 8.34
endloop
endfacet
facet normal -0.25 -0.4 0.88
outer loop
vertex -2.47 -4.21 8.1
vertex -2.46 -3.71 8.34
vertex -2.5 -3.71 8.32
endloop
endfacet
facet normal 0.83 -0.07 0.56
outer loop
vertex -2.37 -4.21 8.14
vertex -2.31 -4.16 8.06
vertex -2.43 -3.69 8.3
endloop
endfacet
facet normal 0.83 -0.07 0.56
outer loop
vertex -2.37 -4.21 8.14
vertex -2.43 -3.69 8.3
vertex -2.46 -3.71 8.34
endloop
endfacet
facet normal 0.13 -0.88 -0.45
outer loop
vertex -2.31 -4.16 8.06
vertex -2.48 -4.16 8.01
vertex -2.38 -4.13 7.98
endloop
endfacet
facet normal -0.13 0.88 0.45
outer loop
vertex -2.43 -3.69 8.3
vertex -2.46 -3.67 8.27
vertex -2.51 -3.69 8.28
endloop
endfacet
facet normal 0.13 -0.88 -0.45
outer loop
vertex -2.31 -4.16 8.06
vertex -2.47 -4.21 8.1
vertex -2.48 -4.16 8.01
endloop
endfacet
facet normal -0.13 0.88 0.45
outer loop
vertex -2.43 -3.69 8.3
vertex -2.51 -3.69 8.28
vertex -2.5 -3.71 8.32
endloop
endfacet
facet normal 0.13 -0.88 -0.45
outer loop
vertex -2.31 -4.16 8.06
vertex -2.37 -4.21 8.14
vertex -2.47 -4.21 8.1
endloop
endfacet
facet normal -0.13 0.88 0.45
outer loop
vertex -2.43 -3.69 8.3
vertex -2.5 -3.71 8.32
vertex -2.46 -3.71 8.34
endloop
endfacet
facet normal 0.78 0.48 -0.41
outer loop
vertex -1.86 -4.93 7.32
vertex -1.95 -4.85 7.23
vertex -2.01 -4.16 7.93
endloop
endfacet
facet normal 0.78 0.48 -0.41
outer loop
vertex -1.86 -4.93 7.32
vertex -2.01 -4.16 7.93
vertex -1.94 -4.22 8
endloop
endfacet
facet normal -0.36 0.65 -0.67
outer loop
vertex -1.95 -4.85 7.23
vertex -2.09 -4.89 7.27
vertex -2.12 -4.19 7.96
endloop
endfacet
facet normal -0.36 0.65 -0.67
outer loop
vertex -1.95 -4.85 7.23
vertex -2.12 -4.19 7.96
vertex -2.01 -4.16 7.93
endloop
endfacet
facet normal -1 -0.06 0.02
outer loop
vertex -2.09 -4.89 7.27
vertex -2.08 -4.99 7.37
vertex -2.11 -4.27 8.04
endloop
endfacet
facet normal -1 -0.06 0.02
outer loop
vertex -2.09 -4.89 7.27
vertex -2.11 -4.27 8.04
vertex -2.12 -4.19 7.96
endloop
endfacet
facet normal -0.26 -0.66 0.7
outer loop
vertex -2.08 -4.99 7.37
vertex -1.94 -5.01 7.4
vertex -2 -4.28 8.06
endloop
endfacet
facet normal -0.26 -0.66 0.7
outer loop
vertex -2.08 -4.99 7.37
vertex -2 -4.28 8.06
vertex -2.11 -4.27 8.04
endloop
endfacet
facet normal 0.84 -0.33 0.44
outer loop
vertex -1.94 -5.01 7.4
vertex -1.86 -4.93 7.32
vertex -1.94 -4.22 8
endloop
endfacet
facet normal 0.84 -0.33 0.44
outer loop
vertex -1.94 -5.01 7.4
vertex -1.94 -4.22 8
vertex -2 -4.28 8.06
endloop
endfacet
facet normal 0.05 -0.72 -0.69
outer loop
vertex -1.86 -4.93 7.32
vertex -2.09 -4.89 7.27
vertex -1.95 -4.85 7.23
endloop
endfacet
facet normal -0.05 0.72 0.69
outer loop
vertex -1.94 -4.22 8
vertex -2.01 -4.16 7.93
vertex -2.12 -4.19 7.96
endloop
endfacet
facet normal 0.05 -0.72 -0.69
outer loop
vertex -1.86 -4.93 7.32
vertex -2.08 -4.99 7.37
vertex -2.09 -4.89 7.27
endloop
endfacet
facet normal -0.05 0.72 0.69
outer loop
vertex -1.94 -4.22 8
vertex -2.12 -4.19 7.96
vertex -2.11 -4.27 8.04
endloop
endfacet
facet normal 0.05 -0.72 -0.69
outer loop
vertex -1.86 -4.93 7.32
vertex -1.94 -5.01 7.4
vertex -2.08 -4.99 7.37
endloop
endfacet
facet normal -0.05 0.72 0.69
outer loop
vertex -1.94 -4.22 8
vertex -2.11 -4.27 8.04
vertex -2 -4.28 8.06
endloop
endfacet
facet normal 0.8 0.35 -0.49
outer loop
vertex -1.94 -4.22 8
vertex -2.01 -4.18 7.92
vertex -2.03 -3.8 8.16
endloop
endfacet
facet normal 0.8 0.35 -0.49
outer loop
vertex -1.94 -4.22 8
vertex -2.03 -3.8 8.16
vertex -2 -3.81 8.19
endloop
endfacet
facet normal -0.32 0.49 -0.81
outer loop
vertex -2.01 -4.18 7.92
vertex -2.12 -4.2 7.95
vertex -2.08 -3.8 8.17
endloop
endfacet
facet normal -0.32 0.49 -0.81
outer loop
vertex -2.01 -4.18 7.92
vertex -2.08 -3.8 8.17
vertex -2.03 -3.8 8.16
endloop
endfacet
facet normal -1 0.07 0.04
outer loop
vertex -2.12 -4.2 7.95
vertex -2.11 -4.25 8.05
vertex -2.08 -3.82 8.21
endloop
endfacet
facet normal -1 0.07 0.04
outer loop
vertex -2.12 -4.2 7.95
vertex -2.08 -3.82 8.21
vertex -2.08 -3.8 8.17
endloop
endfacet
facet normal -0.3 -0.33 0.9
outer loop
vertex -2.11 -4.25 8.05
vertex -2.01 -4.26 8.08
vertex -2.03 -3.83 8.23
endloop
endfacet
facet normal -0.3 -0.33 0.9
outer loop
vertex -2.11 -4.25 8.05
vertex -2.03 -3.83 8.23
vertex -2.08 -3.82 8.21
endloop
endfacet
facet normal 0.81 -0.15 0.57
outer loop
vertex -2.01 -4.26 8.08
vertex -1.94 -4.22 8
vertex -2 -3.81 8.19
endloop
endfacet
facet normal 0.81 -0.15 0.57
outer loop
vertex -2.01 -4.26 8.08
vertex -2 -3.81 8.19
vertex -2.03 -3.83 8.23
endloop
endfacet
facet normal 0.02 -0.9 -0.43
outer loop
vertex -1.94 -4.22 8
vertex -2.12 -4.2 7.95
vertex -2.01 -4.18 7.92
endloop
endfacet
facet normal -0.02 0.9 0.43
outer loop
vertex -2 -3.81 8.19
vertex -2.03 -3.8 8.16
vertex -2.08 -3.8 8.17
endloop
endfacet
facet normal 0.02 -0.9 -0.43
outer loop
vertex -1.94 -4.22 8
vertex -2.11 -4.25 8.05
vertex -2.12 -4.2 7.95
endloop
endfacet
facet normal -0.02 0.9 0.43
outer loop
vertex -2 -3.81 8.19
vertex -2.08 -3.8 8.17
vertex -2.08 -3.82 8.21
endloop
endfacet
facet normal 0.02 -0.9 -0.43
outer loop
vertex -1.94 -4.22 8
vertex -2.01 -4.26 8.08
vertex -2.11 -4.25 8.05
endloop
endfacet
facet normal -0.02 0.9 0.43
outer loop
vertex -2 -3.81 8.19
vertex -2.08 -3.82 8.21
vertex -2.03 -3.83 8.23
endloop
endfacet
facet normal 0.84 0.33 -0.43
outer loop
vertex -1.65 -5.07 7.28
vertex -1.73 -4.99 7.2
vertex -1.69 -4.38 7.77
endloop
endfacet
facet normal 0.84 0.33 -0.43
outer loop
vertex -1.65 -5.07 7.28
vertex -1.69 -4.38 7.77
vertex -1.63 -4.44 7.84
endloop
endfacet
facet normal -0.25 0.67 -0.7
outer loop
vertex -1.73 -4.99 7.2
vertex -1.87 -5.01 7.23
vertex -1.79 -4.39 7.79
endloop
endfacet
facet normal -0.25 0.67 -0.7
outer loop
vertex -1.73 -4.99 7.2
vertex -1.79 -4.39 7.79
vertex -1.69 -4.38 7.77
endloop
endfacet
facet normal -0.99 0.11 0.02
outer loop
vertex -1.87 -5.01 7.23
vertex -1.88 -5.1 7.34
vertex -1.8 -4.46 7.88
endloop
endfacet
facet normal -0.99 0.11 0.02
outer loop
vertex -1.87 -5.01 7.23
vertex -1.8 -4.46 7.88
vertex -1.79 -4.39 7.79
endloop
endfacet
facet normal -0.36 -0.58 0.73
outer loop
vertex -1.88 -5.1 7.34
vertex -1.74 -5.14 7.37
vertex -1.7 -4.49 7.9
endloop
endfacet
facet normal -0.36 -0.58 0.73
outer loop
vertex -1.88 -5.1 7.34
vertex -1.7 -4.49 7.9
vertex -1.8 -4.46 7.88
endloop
endfacet
facet normal 0.77 -0.44 0.46
outer loop
vertex -1.74 -5.14 7.37
vertex -1.65 -5.07 7.28
vertex -1.63 -4.44 7.84
endloop
endfacet
facet normal 0.77 -0.44 0.46
outer loop
vertex -1.74 -5.14 7.37
vertex -1.63 -4.44 7.84
vertex -1.7 -4.49 7.9
endloop
endfacet
facet normal -0.07 -0.75 -0.66
outer loop
vertex -1.65 -5.07 7.28
vertex -1.87 -5.01 7.23
vertex -1.73 -4.99 7.2
endloop
endfacet
facet normal 0.07 0.75 0.66
outer loop
vertex -1.63 -4.44 7.84
vertex -1.69 -4.38 7.77
vertex -1.79 -4.39 7.79
endloop
endfacet
facet normal -0.07 -0.75 -0.66
outer loop
vertex -1.65 -5.07 7.28
vertex -1.88 -5.1 7.34
vertex -1.87 -5.01 7.23
endloop
endfacet
facet normal 0.07 0.75 0.66
outer loop
vertex -1.63 -4.44 7.84
vertex -1.79 -4.39 7.79
vertex -1.8 -4.46 7.88
endloop
endfacet
facet normal -0.07 -0.75 -0.66
outer loop
vertex -1.65 -5.07 7.28
vertex -1.74 -5.14 7.37
vertex -1.88 -5.1 7.34
endloop
endfacet
facet normal 0.07 0.75 0.66
outer loop
vertex -1.63 -4.44 7.84
vertex -1.8 -4.46 7.88
vertex -1.7 -4.49 7.9
endloop
endfacet
facet normal 0.84 -0.01 -0.55
outer loop
vertex -1.63 -4.46 7.84
vertex -1.69 -4.42 7.75
vertex -1.61 -4.1 7.87
endloop
endfacet
facet normal 0.84 -0.01 -0.55
outer loop
vertex -1.63 -4.46 7.84
vertex -1.61 -4.1 7.87
vertex -1.58 -4.11 7.91
endloop
endfacet
facet normal -0.2 0.38 -0.9
outer loop
vertex -1.69 -4.42 7.75
vertex -1.79 -4.4 7.78
vertex -1.65 -4.09 7.88
endloop
endfacet
facet normal -0.2 0.38 -0.9
outer loop
vertex -1.69 -4.42 7.75
vertex -1.65 -4.09 7.88
vertex -1.61 -4.1 7.87
endloop
endfacet
facet normal -0.91 0.41 0.02
outer loop
vertex -1.79 -4.4 7.78
vertex -1.8 -4.42 7.89
vertex -1.65 -4.1 7.93
endloop
endfacet
facet normal -0.91 0.41 0.02
outer loop
vertex -1.79 -4.4 7.78
vertex -1.65 -4.1 7.93
vertex -1.65 -4.09 7.88
endloop
endfacet
facet normal -0.31 0.03 0.95
outer loop
vertex -1.8 -4.42 7.89
vertex -1.7 -4.46 7.92
vertex -1.61 -4.11 7.94
endloop
endfacet
facet normal -0.31 0.03 0.95
outer loop
vertex -1.8 -4.42 7.89
vertex -1.61 -4.11 7.94
vertex -1.65 -4.1 7.93
endloop
endfacet
facet normal 0.77 -0.23 0.6
outer loop
vertex -1.7 -4.46 7.92
vertex -1.63 -4.46 7.84
vertex -1.58 -4.11 7.91
endloop
endfacet
facet normal 0.77 -0.23 0.6
outer loop
vertex -1.7 -4.46 7.92
vertex -1.58 -4.11 7.91
vertex -1.61 -4.11 7.94
endloop
endfacet
facet normal -0.29 -0.94 -0.2
outer loop
vertex -1.63 -4.46 7.84
vertex -1.79 -4.4 7.78
vertex -1.69 -4.42 7.75
endloop
endfacet
facet normal 0.29 0.94 0.2
outer loop
vertex -1.58 -4.11 7.91
vertex -1.61 -4.1 7.87
vertex -1.65 -4.09 7.88
endloop
endfacet
facet normal -0.29 -0.94 -0.2
outer loop
vertex -1.63 -4.46 7.84
vertex -1.8 -4.42 7.89
vertex -1.79 -4.4 7.78
endloop
endfacet
facet normal 0.29 0.94 0.2
outer loop
vertex -1.58 -4.11 7.91
vertex -1.65 -4.09 7.88
vertex -1.65 -4.1 7.93
endloop
endfacet
facet normal -0.29 -0.94 -0.2
outer loop
vertex -1.63 -4.46 7.84
vertex -1.7 -4.46 7.92
vertex -1.8 -4.42 7.89
endloop
endfacet
facet normal 0.29 0.94 0.2
outer loop
vertex -1.58 -4.11 7.91
vertex -1.65 -4.1 7.93
vertex -1.61 -4.11 7.94
endloop
endfacet
facet normal -0.84 -0.16 -0.52
outer loop
vertex 0.87 0.77 9.8
vertex 0.97 0.97 9.58
vertex 2.4 -1.55 8.03
endloop
endfacet
facet normal -0.84 -0.16 -0.52
outer loop
vertex 0.87 0.77 9.8
vertex 2.4 -1.55 8.03
vertex 2.33 -1.7 8.2
endloop
endfacet
facet normal 0.05 0.54 -0.84
outer loop
vertex 0.97 0.97 9.58
vertex 1.25 1.07 9.67
vertex 2.61 -1.47 8.1
endloop
endfacet
facet normal 0.05 0.54 -0.84
outer loop
vertex 0.97 0.97 9.58
vertex 2.61 -1.47 8.1
vertex 2.4 -1.55 8.03
endloop
endfacet
facet normal 0.88 0.48 -0.01
outer loop
vertex 1.25 1.07 9.67
vertex 1.32 0.94 9.93
vertex 2.67 -1.57 8.3
endloop
endfacet
facet normal 0.88 0.48 -0.01
outer loop
vertex 1.25 1.07 9.67
vertex 2.67 -1.57 8.3
vertex 2.61 -1.47 8.1
endloop
endfacet
facet normal 0.5 -0.26 0.82
outer loop
vertex 1.32 0.94 9.93
vertex 1.09 0.76 10.02
vertex 2.49 -1.71 8.37
endloop
endfacet
facet normal 0.5 -0.26 0.82
outer loop
vertex 1.32 0.94 9.93
vertex 2.49 -1.71 8.37
vertex 2.67 -1.57 8.3
endloop
endfacet
facet normal -0.56 -0.66 0.51
outer loop
vertex 1.09 0.76 10.02
vertex 0.87 0.77 9.8
vertex 2.33 -1.7 8.2
endloop
endfacet
facet normal -0.56 -0.66 0.51
outer loop
vertex 1.09 0.76 10.02
vertex 2.33 -1.7 8.2
vertex 2.49 -1.71 8.37
endloop
endfacet
facet normal -0.43 0.76 0.49
outer loop
vertex 0.87 0.77 9.8
vertex 1.25 1.07 9.67
vertex 0.97 0.97 9.58
endloop
endfacet
facet normal 0.43 -0.76 -0.49
outer loop
vertex 2.33 -1.7 8.2
vertex 2.4 -1.55 8.03
vertex 2.61 -1.47 8.1
endloop
endfacet
facet normal -0.43 0.76 0.49
outer loop
vertex 0.87 0.77 9.8
vertex 1.32 0.94 9.93
vertex 1.25 1.07 9.67
endloop
endfacet
facet normal 0.43 -0.76 -0.49
outer loop
vertex 2.33 -1.7 8.2
vertex 2.61 -1.47 8.1
vertex 2.67 -1.57 8.3
endloop
endfacet
facet normal -0.43 0.76 0.49
outer loop
vertex 0.87 0.77 9.8
vertex 1.09 0.76 10.02
vertex 1.32 0.94 9.93
endloop
endfacet
facet normal 0.43 -0.76 -0.49
outer loop
vertex 2.33 -1.7 8.2
vertex 2.67 -1.57 8.3
vertex 2.49 -1.71 8.37
endloop
endfacet
facet normal -0.79 0.22 -0.57
outer loop
vertex 2.3 -1.58 8.2
vertex 2.44 -1.54 8.02
vertex 2.15 -5.16 7.05
endloop
endfacet
facet normal -0.79 0.22 -0.57
outer loop
vertex 2.3 -1.58 8.2
vertex 2.15 -5.16 7.05
vertex 2.04 -5.19 7.2
endloop
endfacet
facet normal 0.33 0.22 -0.92
outer loop
vertex 2.44 -1.54 8.02
vertex 2.66 -1.58 8.09
vertex 2.33 -5.19 7.11
endloop
endfacet
facet normal 0.33 0.22 -0.92
outer loop
vertex 2.44 -1.54 8.02
vertex 2.33 -5.19 7.11
vertex 2.15 -5.16 7.05
endloop
endfacet
facet normal 1 -0.09 0
outer loop
vertex 2.66 -1.58 8.09
vertex 2.66 -1.64 8.31
vertex 2.33 -5.24 7.29
endloop
endfacet
facet normal 1 -0.09 0
outer loop
vertex 2.66 -1.58 8.09
vertex 2.33 -5.24 7.29
vertex 2.33 -5.19 7.11
endloop
endfacet
facet normal 0.29 -0.29 0.91
outer loop
vertex 2.66 -1.64 8.31
vertex 2.43 -1.65 8.38
vertex 2.15 -5.24 7.35
endloop
endfacet
facet normal 0.29 -0.29 0.91
outer loop
vertex 2.66 -1.64 8.31
vertex 2.15 -5.24 7.35
vertex 2.33 -5.24 7.29
endloop
endfacet
facet normal -0.82 -0.1 0.56
outer loop
vertex 2.43 -1.65 8.38
vertex 2.3 -1.58 8.2
vertex 2.04 -5.19 7.2
endloop
endfacet
facet normal -0.82 -0.1 0.56
outer loop
vertex 2.43 -1.65 8.38
vertex 2.04 -5.19 7.2
vertex 2.15 -5.24 7.35
endloop
endfacet
facet normal 0.08 0.96 0.27
outer loop
vertex 2.3 -1.58 8.2
vertex 2.66 -1.58 8.09
vertex 2.44 -1.54 8.02
endloop
endfacet
facet normal -0.08 -0.96 -0.27
outer loop
vertex 2.04 -5.19 7.2
vertex 2.15 -5.16 7.05
vertex 2.33 -5.19 7.11
endloop
endfacet
facet normal 0.08 0.96 0.27
outer loop
vertex 2.3 -1.58 8.2
vertex 2.66 -1.64 8.31
vertex 2.66 -1.58 8.09
endloop
endfacet
facet normal -0.08 -0.96 -0.27
outer loop
vertex 2.04 -5.19 7.2
vertex 2.33 -5.19 7.11
vertex 2.33 -5.24 7.29
endloop
endfacet
facet normal 0.08 0.96 0.27
outer loop
vertex 2.3 -1.58 8.2
vertex 2.43 -1.65 8.38
vertex 2.66 -1.64 8.31
endloop
endfacet
facet normal -0.08 -0.96 -0.27
outer loop
vertex 2.04 -5.19 7.2
vertex 2.33 -5.24 7.29
vertex 2.15 -5.24 7.35
endloop
endfacet
facet normal 0.15 0.96 0.22
outer loop
vertex 1.78 -4.9 7.47
vertex 2.78 -5.05 7.47
vertex 2.79 -4.99 7.18
endloop
endfacet
facet normal 0.15 0.96 0.22
outer loop
vertex 1.78 -4.9 7.47
vertex 2.79 -4.99 7.18
vertex 1.79 -4.84 7.18
endloop
endfacet
facet normal -0.15 -0.96 -0.22
outer loop
vertex 1.62 -5.95 6.93
vertex 2.62 -6.1 6.93
vertex 2.61 -6.16 7.22
endloop
endfacet
facet normal -0.15 -0.96 -0.22
outer loop
vertex 1.62 -5.95 6.93
vertex 2.61 -6.16 7.22
vertex 1.61 -6.01 7.22
endloop
endfacet
facet normal -0.03 -0.22 0.98
outer loop
vertex 1.61 -6.01 7.22
vertex 2.61 -6.16 7.22
vertex 2.78 -5.05 7.47
endloop
endfacet
facet normal -0.03 -0.22 0.98
outer loop
vertex 1.61 -6.01 7.22
vertex 2.78 -5.05 7.47
vertex 1.78 -4.9 7.47
endloop
endfacet
facet normal 0.03 0.22 -0.98
outer loop
vertex 2.62 -6.1 6.93
vertex 1.62 -5.95 6.93
vertex 1.79 -4.84 7.18
endloop
endfacet
facet normal 0.03 0.22 -0.98
outer loop
vertex 2.62 -6.1 6.93
vertex 1.79 -4.84 7.18
vertex 2.79 -4.99 7.18
endloop
endfacet
facet normal -0.99 0.15 0
outer loop
vertex 1.62 -5.95 6.93
vertex 1.61 -6.01 7.22
vertex 1.78 -4.9 7.47
endloop
endfacet
facet normal -0.99 0.15 0
outer loop
vertex 1.62 -5.95 6.93
vertex 1.78 -4.9 7.47
vertex 1.79 -4.84 7.18
endloop
endfacet
facet normal 0.99 -0.15 0
outer loop
vertex 2.61 -6.16 7.22
vertex 2.62 -6.1 6.93
vertex 2.79 -4.99 7.18
endloop
endfacet
facet normal 0.99 -0.15 0
outer loop
vertex 2.61 -6.16 7.22
vertex 2.79 -4.99 7.18
vertex 2.78 -5.05 7.47
endloop
endfacet
facet normal 0.69 0.62 -0.37
outer loop
vertex 1.9 -5.01 7.29
vertex 1.8 -4.94 7.21
vertex 1.69 -4.48 7.78
endloop
endfacet
facet normal 0.69 0.62 -0.37
outer loop
vertex 1.9 -5.01 7.29
vertex 1.69 -4.48 7.78
vertex 1.77 -4.53 7.84
endloop
endfacet
facet normal -0.45 0.65 -0.61
outer loop
vertex 1.8 -4.94 7.21
vertex 1.67 -5.01 7.24
vertex 1.59 -4.53 7.81
endloop
endfacet
facet normal -0.45 0.65 -0.61
outer loop
vertex 1.8 -4.94 7.21
vertex 1.59 -4.53 7.81
vertex 1.69 -4.48 7.78
endloop
endfacet
facet normal -0.98 -0.19 0.02
outer loop
vertex 1.67 -5.01 7.24
vertex 1.69 -5.11 7.34
vertex 1.61 -4.61 7.88
endloop
endfacet
facet normal -0.98 -0.19 0.02
outer loop
vertex 1.67 -5.01 7.24
vertex 1.61 -4.61 7.88
vertex 1.59 -4.53 7.81
endloop
endfacet
facet normal -0.16 -0.74 0.66
outer loop
vertex 1.69 -5.11 7.34
vertex 1.83 -5.11 7.37
vertex 1.72 -4.61 7.9
endloop
endfacet
facet normal -0.16 -0.74 0.66
outer loop
vertex 1.69 -5.11 7.34
vertex 1.72 -4.61 7.9
vertex 1.61 -4.61 7.88
endloop
endfacet
facet normal 0.88 -0.24 0.41
outer loop
vertex 1.83 -5.11 7.37
vertex 1.9 -5.01 7.29
vertex 1.77 -4.53 7.84
endloop
endfacet
facet normal 0.88 -0.24 0.41
outer loop
vertex 1.83 -5.11 7.37
vertex 1.77 -4.53 7.84
vertex 1.72 -4.61 7.9
endloop
endfacet
facet normal 0.14 -0.65 -0.74
outer loop
vertex 1.9 -5.01 7.29
vertex 1.67 -5.01 7.24
vertex 1.8 -4.94 7.21
endloop
endfacet
facet normal -0.14 0.65 0.74
outer loop
vertex 1.77 -4.53 7.84
vertex 1.69 -4.48 7.78
vertex 1.59 -4.53 7.81
endloop
endfacet
facet normal 0.14 -0.65 -0.74
outer loop
vertex 1.9 -5.01 7.29
vertex 1.69 -5.11 7.34
vertex 1.67 -5.01 7.24
endloop
endfacet
facet normal -0.14 0.65 0.74
outer loop
vertex 1.77 -4.53 7.84
vertex 1.59 -4.53 7.81
vertex 1.61 -4.61 7.88
endloop
endfacet
facet normal 0.14 -0.65 -0.74
outer loop
vertex 1.9 -5.01 7.29
vertex 1.83 -5.11 7.37
vertex 1.69 -5.11 7.34
endloop
endfacet
facet normal -0.14 0.65 0.74
outer loop
vertex 1.77 -4.53 7.84
vertex 1.61 -4.61 7.88
vertex 1.72 -4.61 7.9
endloop
endfacet
facet normal 0.4 0.76 -0.51
outer loop
vertex 1.75 -4.49 7.84
vertex 1.68 -4.51 7.76
vertex 1.53 -4.35 7.88
endloop
endfacet
facet normal 0.4 0.76 -0.51
outer loop
vertex 1.75 -4.49 7.84
vertex 1.53 -4.35 7.88
vertex 1.56 -4.34 7.91
endloop
endfacet
facet normal -0.51 0.14 -0.85
outer loop
vertex 1.68 -4.51 7.76
vertex 1.61 -4.59 7.79
vertex 1.49 -4.39 7.89
endloop
endfacet
facet normal -0.51 0.14 -0.85
outer loop
vertex 1.68 -4.51 7.76
vertex 1.49 -4.39 7.89
vertex 1.53 -4.35 7.88
endloop
endfacet
facet normal -0.87 -0.5 0.05
outer loop
vertex 1.61 -4.59 7.79
vertex 1.63 -4.61 7.9
vertex 1.5 -4.4 7.94
endloop
endfacet
facet normal -0.87 -0.5 0.05
outer loop
vertex 1.61 -4.59 7.79
vertex 1.5 -4.4 7.94
vertex 1.49 -4.39 7.89
endloop
endfacet
facet normal -0.17 -0.27 0.95
outer loop
vertex 1.63 -4.61 7.9
vertex 1.71 -4.55 7.93
vertex 1.54 -4.37 7.95
endloop
endfacet
facet normal -0.17 -0.27 0.95
outer loop
vertex 1.63 -4.61 7.9
vertex 1.54 -4.37 7.95
vertex 1.5 -4.4 7.94
endloop
endfacet
facet normal 0.61 0.51 0.6
outer loop
vertex 1.71 -4.55 7.93
vertex 1.75 -4.49 7.84
vertex 1.56 -4.34 7.91
endloop
endfacet
facet normal 0.61 0.51 0.6
outer loop
vertex 1.71 -4.55 7.93
vertex 1.56 -4.34 7.91
vertex 1.54 -4.37 7.95
endloop
endfacet
facet normal 0.61 -0.74 -0.28
outer loop
vertex 1.75 -4.49 7.84
vertex 1.61 -4.59 7.79
vertex 1.68 -4.51 7.76
endloop
endfacet
facet normal -0.61 0.74 0.28
outer loop
vertex 1.56 -4.34 7.91
vertex 1.53 -4.35 7.88
vertex 1.49 -4.39 7.89
endloop
endfacet
facet normal 0.61 -0.74 -0.28
outer loop
vertex 1.75 -4.49 7.84
vertex 1.63 -4.61 7.9
vertex 1.61 -4.59 7.79
endloop
endfacet
facet normal -0.61 0.74 0.28
outer loop
vertex 1.56 -4.34 7.91
vertex 1.49 -4.39 7.89
vertex 1.5 -4.4 7.94
endloop
endfacet
facet normal 0.61 -0.74 -0.28
outer loop
vertex 1.75 -4.49 7.84
vertex 1.71 -4.55 7.93
vertex 1.63 -4.61 7.9
endloop
endfacet
facet normal -0.61 0.74 0.28
outer loop
vertex 1.56 -4.34 7.91
vertex 1.5 -4.4 7.94
vertex 1.54 -4.37 7.95
endloop
endfacet
facet normal 0.83 0.37 -0.41
outer loop
vertex 2.11 -4.94 7.32
vertex 2.03 -4.86 7.23
vertex 2.06 -4.16 7.93
endloop
endfacet
facet normal 0.83 0.37 -0.41
outer loop
vertex 2.11 -4.94 7.32
vertex 2.06 -4.16 7.93
vertex 2.12 -4.23 8
endloop
endfacet
facet normal -0.27 0.69 -0.67
outer loop
vertex 2.03 -4.86 7.23
vertex 1.89 -4.88 7.27
vertex 1.95 -4.18 7.96
endloop
endfacet
facet normal -0.27 0.69 -0.67
outer loop
vertex 2.03 -4.86 7.23
vertex 1.95 -4.18 7.96
vertex 2.06 -4.16 7.93
endloop
endfacet
facet normal -1 0.07 0.02
outer loop
vertex 1.89 -4.88 7.27
vertex 1.88 -4.98 7.37
vertex 1.95 -4.25 8.04
endloop
endfacet
facet normal -1 0.07 0.02
outer loop
vertex 1.89 -4.88 7.27
vertex 1.95 -4.25 8.04
vertex 1.95 -4.18 7.96
endloop
endfacet
facet normal -0.34 -0.62 0.71
outer loop
vertex 1.88 -4.98 7.37
vertex 2.02 -5.02 7.4
vertex 2.05 -4.28 8.06
endloop
endfacet
facet normal -0.34 -0.62 0.71
outer loop
vertex 1.88 -4.98 7.37
vertex 2.05 -4.28 8.06
vertex 1.95 -4.25 8.04
endloop
endfacet
facet normal 0.79 -0.43 0.44
outer loop
vertex 2.02 -5.02 7.4
vertex 2.11 -4.94 7.32
vertex 2.12 -4.23 8
endloop
endfacet
facet normal 0.79 -0.43 0.44
outer loop
vertex 2.02 -5.02 7.4
vertex 2.12 -4.23 8
vertex 2.05 -4.28 8.06
endloop
endfacet
facet normal -0.04 -0.72 -0.69
outer loop
vertex 2.11 -4.94 7.32
vertex 1.89 -4.88 7.27
vertex 2.03 -4.86 7.23
endloop
endfacet
facet normal 0.04 0.72 0.69
outer loop
vertex 2.12 -4.23 8
vertex 2.06 -4.16 7.93
vertex 1.95 -4.18 7.96
endloop
endfacet
facet normal -0.04 -0.72 -0.69
outer loop
vertex 2.11 -4.94 7.32
vertex 1.88 -4.98 7.37
vertex 1.89 -4.88 7.27
endloop
endfacet
facet normal 0.04 0.72 0.69
outer loop
vertex 2.12 -4.23 8
vertex 1.95 -4.18 7.96
vertex 1.95 -4.25 8.04
endloop
endfacet
facet normal -0.04 -0.72 -0.69
outer loop
vertex 2.11 -4.94 7.32
vertex 2.02 -5.02 7.4
vertex 1.88 -4.98 7.37
endloop
endfacet
facet normal 0.04 0.72 0.69
outer loop
vertex 2.12 -4.23 8
vertex 1.95 -4.25 8.04
vertex 2.05 -4.28 8.06
endloop
endfacet
facet normal 0.8 0.35 -0.49
outer loop
vertex 2.12 -4.22 8
vertex 2.05 -4.18 7.92
vertex 2.03 -3.79 8.16
endloop
endfacet
facet normal 0.8 0.35 -0.49
outer loop
vertex 2.12 -4.22 8
vertex 2.03 -3.79 8.16
vertex 2.06 -3.81 8.19
endloop
endfacet
facet normal -0.31 0.49 -0.81
outer loop
vertex 2.05 -4.18 7.92
vertex 1.95 -4.2 7.95
vertex 1.99 -3.8 8.17
endloop
endfacet
facet normal -0.31 0.49 -0.81
outer loop
vertex 2.05 -4.18 7.92
vertex 1.99 -3.8 8.17
vertex 2.03 -3.79 8.16
endloop
endfacet
facet normal -1 0.07 0.04
outer loop
vertex 1.95 -4.2 7.95
vertex 1.95 -4.25 8.05
vertex 1.99 -3.82 8.21
endloop
endfacet
facet normal -1 0.07 0.04
outer loop
vertex 1.95 -4.2 7.95
vertex 1.99 -3.82 8.21
vertex 1.99 -3.8 8.17
endloop
endfacet
facet normal -0.3 -0.32 0.9
outer loop
vertex 1.95 -4.25 8.05
vertex 2.05 -4.26 8.08
vertex 2.03 -3.83 8.23
endloop
endfacet
facet normal -0.3 -0.32 0.9
outer loop
vertex 1.95 -4.25 8.05
vertex 2.03 -3.83 8.23
vertex 1.99 -3.82 8.21
endloop
endfacet
facet normal 0.81 -0.15 0.57
outer loop
vertex 2.05 -4.26 8.08
vertex 2.12 -4.22 8
vertex 2.06 -3.81 8.19
endloop
endfacet
facet normal 0.81 -0.15 0.57
outer loop
vertex 2.05 -4.26 8.08
vertex 2.06 -3.81 8.19
vertex 2.03 -3.83 8.23
endloop
endfacet
facet normal 0.01 -0.9 -0.43
outer loop
vertex 2.12 -4.22 8
vertex 1.95 -4.2 7.95
vertex 2.05 -4.18 7.92
endloop
endfacet
facet normal -0.01 0.9 0.43
outer loop
vertex 2.06 -3.81 8.19
vertex 2.03 -3.79 8.16
vertex 1.99 -3.8 8.17
endloop
endfacet
facet normal 0.01 -0.9 -0.43
outer loop
vertex 2.12 -4.22 8
vertex 1.95 -4.25 8.05
vertex 1.95 -4.2 7.95
endloop
endfacet
facet normal -0.01 0.9 0.43
outer loop
vertex 2.06 -3.81 8.19
vertex 1.99 -3.8 8.17
vertex 1.99 -3.82 8.21
endloop
endfacet
facet normal 0.01 -0.9 -0.43
outer loop
vertex 2.12 -4.22 8
vertex 2.05 -4.26 8.08
vertex 1.95 -4.25 8.05
endloop
endfacet
facet normal -0.01 0.9 0.43
outer loop
vertex 2.06 -3.81 8.19
vertex 1.99 -3.82 8.21
vertex 2.03 -3.83 8.23
endloop
endfacet
facet normal 0.86 0.29 -0.42
outer loop
vertex 2.4 -4.97 7.32
vertex 2.33 -4.88 7.24
vertex 2.44 -4.12 7.99
endloop
endfacet
facet normal 0.86 0.29 -0.42
outer loop
vertex 2.4 -4.97 7.32
vertex 2.44 -4.12 7.99
vertex 2.49 -4.19 8.06
endloop
endfacet
facet normal -0.21 0.7 -0.68
outer loop
vertex 2.33 -4.88 7.24
vertex 2.19 -4.89 7.27
vertex 2.33 -4.12 8.01
endloop
endfacet
facet normal -0.21 0.7 -0.68
outer loop
vertex 2.33 -4.88 7.24
vertex 2.33 -4.12 8.01
vertex 2.44 -4.12 7.99
endloop
endfacet
facet normal -0.99 0.16 0.01
outer loop
vertex 2.19 -4.89 7.27
vertex 2.18 -4.99 7.38
vertex 2.32 -4.2 8.1
endloop
endfacet
facet normal -0.99 0.16 0.01
outer loop
vertex 2.19 -4.89 7.27
vertex 2.32 -4.2 8.1
vertex 2.33 -4.12 8.01
endloop
endfacet
facet normal -0.4 -0.58 0.71
outer loop
vertex 2.18 -4.99 7.38
vertex 2.31 -5.04 7.41
vertex 2.42 -4.24 8.12
endloop
endfacet
facet normal -0.4 -0.58 0.71
outer loop
vertex 2.18 -4.99 7.38
vertex 2.42 -4.24 8.12
vertex 2.32 -4.2 8.1
endloop
endfacet
facet normal 0.74 -0.5 0.45
outer loop
vertex 2.31 -5.04 7.41
vertex 2.4 -4.97 7.32
vertex 2.49 -4.19 8.06
endloop
endfacet
facet normal 0.74 -0.5 0.45
outer loop
vertex 2.31 -5.04 7.41
vertex 2.49 -4.19 8.06
vertex 2.42 -4.24 8.12
endloop
endfacet
facet normal -0.11 -0.73 -0.68
outer loop
vertex 2.4 -4.97 7.32
vertex 2.19 -4.89 7.27
vertex 2.33 -4.88 7.24
endloop
endfacet
facet normal 0.11 0.73 0.68
outer loop
vertex 2.49 -4.19 8.06
vertex 2.44 -4.12 7.99
vertex 2.33 -4.12 8.01
endloop
endfacet
facet normal -0.11 -0.73 -0.68
outer loop
vertex 2.4 -4.97 7.32
vertex 2.18 -4.99 7.38
vertex 2.19 -4.89 7.27
endloop
endfacet
facet normal 0.11 0.73 0.68
outer loop
vertex 2.49 -4.19 8.06
vertex 2.33 -4.12 8.01
vertex 2.32 -4.2 8.1
endloop
endfacet
facet normal -0.11 -0.73 -0.68
outer loop
vertex 2.4 -4.97 7.32
vertex 2.31 -5.04 7.41
vertex 2.18 -4.99 7.38
endloop
endfacet
facet normal 0.11 0.73 0.68
outer loop
vertex 2.49 -4.19 8.06
vertex 2.32 -4.2 8.1
vertex 2.42 -4.24 8.12
endloop
endfacet
facet normal 0.85 0.21 -0.49
outer loop
vertex 2.49 -4.19 8.06
vertex 2.44 -4.14 7.98
vertex 2.49 -3.68 8.27
endloop
endfacet
facet normal 0.85 0.21 -0.49
outer loop
vertex 2.49 -4.19 8.06
vertex 2.49 -3.68 8.27
vertex 2.51 -3.7 8.3
endloop
endfacet
facet normal -0.23 0.54 -0.81
outer loop
vertex 2.44 -4.14 7.98
vertex 2.33 -4.13 8.01
vertex 2.44 -3.68 8.28
endloop
endfacet
facet normal -0.23 0.54 -0.81
outer loop
vertex 2.44 -4.14 7.98
vertex 2.44 -3.68 8.28
vertex 2.49 -3.68 8.27
endloop
endfacet
facet normal -0.97 0.22 0.04
outer loop
vertex 2.33 -4.13 8.01
vertex 2.32 -4.18 8.1
vertex 2.44 -3.7 8.32
endloop
endfacet
facet normal -0.97 0.22 0.04
outer loop
vertex 2.33 -4.13 8.01
vertex 2.44 -3.7 8.32
vertex 2.44 -3.68 8.28
endloop
endfacet
facet normal -0.36 -0.31 0.88
outer loop
vertex 2.32 -4.18 8.1
vertex 2.42 -4.22 8.14
vertex 2.48 -3.71 8.34
endloop
endfacet
facet normal -0.36 -0.31 0.88
outer loop
vertex 2.32 -4.18 8.1
vertex 2.48 -3.71 8.34
vertex 2.44 -3.7 8.32
endloop
endfacet
facet normal 0.77 -0.31 0.56
outer loop
vertex 2.42 -4.22 8.14
vertex 2.49 -4.19 8.06
vertex 2.51 -3.7 8.3
endloop
endfacet
facet normal 0.77 -0.31 0.56
outer loop
vertex 2.42 -4.22 8.14
vertex 2.51 -3.7 8.3
vertex 2.48 -3.71 8.34
endloop
endfacet
facet normal -0.13 -0.88 -0.45
outer loop
vertex 2.49 -4.19 8.06
vertex 2.33 -4.13 8.01
vertex 2.44 -4.14 7.98
endloop
endfacet
facet normal 0.13 0.88 0.45
outer loop
vertex 2.51 -3.7 8.3
vertex 2.49 -3.68 8.27
vertex 2.44 -3.68 8.28
endloop
endfacet
facet normal -0.13 -0.88 -0.45
outer loop
vertex 2.49 -4.19 8.06
vertex 2.32 -4.18 8.1
vertex 2.33 -4.13 8.01
endloop
endfacet
facet normal 0.13 0.88 0.45
outer loop
vertex 2.51 -3.7 8.3
vertex 2.44 -3.68 8.28
vertex 2.44 -3.7 8.32
endloop
endfacet
facet normal -0.13 -0.88 -0.45
outer loop
vertex 2.49 -4.19 8.06
vertex 2.42 -4.22 8.14
vertex 2.32 -4.18 8.1
endloop
endfacet
facet normal 0.13 0.88 0.45
outer loop
vertex 2.51 -3.7 8.3
vertex 2.44 -3.7 8.32
vertex 2.48 -3.71 8.34
endloop
endfacet
facet normal 0.88 0.23 -0.41
outer loop
vertex 2.69 -5.05 7.32
vertex 2.63 -4.95 7.23
vertex 2.77 -4.27 7.93
endloop
endfacet
facet normal 0.88 0.23 -0.41
outer loop
vertex 2.69 -5.05 7.32
vertex 2.77 -4.27 7.93
vertex 2.82 -4.35 8
endloop
endfacet
facet normal -0.15 0.72 -0.67
outer loop
vertex 2.63 -4.95 7.23
vertex 2.49 -4.95 7.27
vertex 2.67 -4.27 7.96
endloop
endfacet
facet normal -0.15 0.72 -0.67
outer loop
vertex 2.63 -4.95 7.23
vertex 2.67 -4.27 7.96
vertex 2.77 -4.27 7.93
endloop
endfacet
facet normal -0.97 0.24 0.02
outer loop
vertex 2.49 -4.95 7.27
vertex 2.47 -5.05 7.37
vertex 2.65 -4.35 8.04
endloop
endfacet
facet normal -0.97 0.24 0.02
outer loop
vertex 2.49 -4.95 7.27
vertex 2.65 -4.35 8.04
vertex 2.67 -4.27 7.96
endloop
endfacet
facet normal -0.44 -0.55 0.7
outer loop
vertex 2.47 -5.05 7.37
vertex 2.59 -5.11 7.4
vertex 2.75 -4.39 8.06
endloop
endfacet
facet normal -0.44 -0.55 0.7
outer loop
vertex 2.47 -5.05 7.37
vertex 2.75 -4.39 8.06
vertex 2.65 -4.35 8.04
endloop
endfacet
facet normal 0.7 -0.56 0.44
outer loop
vertex 2.59 -5.11 7.4
vertex 2.69 -5.05 7.32
vertex 2.82 -4.35 8
endloop
endfacet
facet normal 0.7 -0.56 0.44
outer loop
vertex 2.59 -5.11 7.4
vertex 2.82 -4.35 8
vertex 2.75 -4.39 8.06
endloop
endfacet
facet normal -0.16 -0.71 -0.69
outer loop
vertex 2.69 -5.05 7.32
vertex 2.49 -4.95 7.27
vertex 2.63 -4.95 7.23
endloop
endfacet
facet normal 0.16 0.71 0.69
outer loop
vertex 2.82 -4.35 8
vertex 2.77 -4.27 7.93
vertex 2.67 -4.27 7.96
endloop
endfacet
facet normal -0.16 -0.71 -0.69
outer loop
vertex 2.69 -5.05 7.32
vertex 2.47 -5.05 7.37
vertex 2.49 -4.95 7.27
endloop
endfacet
facet normal 0.16 0.71 0.69
outer loop
vertex 2.82 -4.35 8
vertex 2.67 -4.27 7.96
vertex 2.65 -4.35 8.04
endloop
endfacet
facet normal -0.16 -0.71 -0.69
outer loop
vertex 2.69 -5.05 7.32
vertex 2.59 -5.11 7.4
vertex 2.47 -5.05 7.37
endloop
endfacet
facet normal 0.16 0.71 0.69
outer loop
vertex 2.82 -4.35 8
vertex 2.65 -4.35 8.04
vertex 2.75 -4.39 8.06
endloop
endfacet
facet normal 0.87 0.1 -0.49
outer loop
vertex 2.82 -4.35 8
vertex 2.77 -4.3 7.92
vertex 2.86 -3.92 8.16
endloop
endfacet
facet normal 0.87 0.1 -0.49
outer loop
vertex 2.82 -4.35 8
vertex 2.86 -3.92 8.16
vertex 2.89 -3.95 8.19
endloop
endfacet
facet normal -0.16 0.56 -0.81
outer loop
vertex 2.77 -4.3 7.92
vertex 2.67 -4.28 7.95
vertex 2.82 -3.91 8.17
endloop
endfacet
facet normal -0.16 0.56 -0.81
outer loop
vertex 2.77 -4.3 7.92
vertex 2.82 -3.91 8.17
vertex 2.86 -3.92 8.16
endloop
endfacet
facet normal -0.93 0.36 0.04
outer loop
vertex 2.67 -4.28 7.95
vertex 2.65 -4.33 8.05
vertex 2.81 -3.93 8.21
endloop
endfacet
facet normal -0.93 0.36 0.04
outer loop
vertex 2.67 -4.28 7.95
vertex 2.81 -3.93 8.21
vertex 2.82 -3.91 8.17
endloop
endfacet
facet normal -0.38 -0.22 0.9
outer loop
vertex 2.65 -4.33 8.05
vertex 2.75 -4.37 8.08
vertex 2.85 -3.95 8.23
endloop
endfacet
facet normal -0.38 -0.22 0.9
outer loop
vertex 2.65 -4.33 8.05
vertex 2.85 -3.95 8.23
vertex 2.81 -3.93 8.21
endloop
endfacet
facet normal 0.73 -0.38 0.57
outer loop
vertex 2.75 -4.37 8.08
vertex 2.82 -4.35 8
vertex 2.89 -3.95 8.19
endloop
endfacet
facet normal 0.73 -0.38 0.57
outer loop
vertex 2.75 -4.37 8.08
vertex 2.89 -3.95 8.19
vertex 2.85 -3.95 8.23
endloop
endfacet
facet normal -0.25 -0.87 -0.43
outer loop
vertex 2.82 -4.35 8
vertex 2.67 -4.28 7.95
vertex 2.77 -4.3 7.92
endloop
endfacet
facet normal 0.25 0.87 0.43
outer loop
vertex 2.89 -3.95 8.19
vertex 2.86 -3.92 8.16
vertex 2.82 -3.91 8.17
endloop
endfacet
facet normal -0.25 -0.87 -0.43
outer loop
vertex 2.82 -4.35 8
vertex 2.65 -4.33 8.05
vertex 2.67 -4.28 7.95
endloop
endfacet
facet normal 0.25 0.87 0.43
outer loop
vertex 2.89 -3.95 8.19
vertex 2.82 -3.91 8.17
vertex 2.81 -3.93 8.21
endloop
endfacet
facet normal -0.25 -0.87 -0.43
outer loop
vertex 2.82 -4.35 8
vertex 2.75 -4.37 8.08
vertex 2.65 -4.33 8.05
endloop
endfacet
facet normal 0.25 0.87 0.43
outer loop
vertex 2.89 -3.95 8.19
vertex 2.81 -3.93 8.21
vertex 2.85 -3.95 8.23
endloop
endfacet
facet normal 0.9 0.07 -0.43
outer loop
vertex 2.85 -5.25 7.28
vertex 2.8 -5.15 7.2
vertex 3.02 -4.58 7.77
endloop
endfacet
facet normal 0.9 0.07 -0.43
outer loop
vertex 2.85 -5.25 7.28
vertex 3.02 -4.58 7.77
vertex 3.06 -4.66 7.84
endloop
endfacet
facet normal -0.04 0.71 -0.7
outer loop
vertex 2.8 -5.15 7.2
vertex 2.66 -5.13 7.23
vertex 2.92 -4.56 7.79
endloop
endfacet
facet normal -0.04 0.71 -0.7
outer loop
vertex 2.8 -5.15 7.2
vertex 2.92 -4.56 7.79
vertex 3.02 -4.58 7.77
endloop
endfacet
facet normal -0.92 0.39 0.02
outer loop
vertex 2.66 -5.13 7.23
vertex 2.63 -5.21 7.34
vertex 2.89 -4.63 7.88
endloop
endfacet
facet normal -0.92 0.39 0.02
outer loop
vertex 2.66 -5.13 7.23
vertex 2.89 -4.63 7.88
vertex 2.92 -4.56 7.79
endloop
endfacet
facet normal -0.51 -0.44 0.73
outer loop
vertex 2.63 -5.21 7.34
vertex 2.74 -5.29 7.37
vertex 2.98 -4.69 7.9
endloop
endfacet
facet normal -0.51 -0.44 0.73
outer loop
vertex 2.63 -5.21 7.34
vertex 2.98 -4.69 7.9
vertex 2.89 -4.63 7.88
endloop
endfacet
facet normal 0.61 -0.64 0.46
outer loop
vertex 2.74 -5.29 7.37
vertex 2.85 -5.25 7.28
vertex 3.06 -4.66 7.84
endloop
endfacet
facet normal 0.61 -0.64 0.46
outer loop
vertex 2.74 -5.29 7.37
vertex 3.06 -4.66 7.84
vertex 2.98 -4.69 7.9
endloop
endfacet
facet normal -0.28 -0.7 -0.66
outer loop
vertex 2.85 -5.25 7.28
vertex 2.66 -5.13 7.23
vertex 2.8 -5.15 7.2
endloop
endfacet
facet normal 0.28 0.7 0.66
outer loop
vertex 3.06 -4.66 7.84
vertex 3.02 -4.58 7.77
vertex 2.92 -4.56 7.79
endloop
endfacet
facet normal -0.28 -0.7 -0.66
outer loop
vertex 2.85 -5.25 7.28
vertex 2.63 -5.21 7.34
vertex 2.66 -5.13 7.23
endloop
endfacet
facet normal 0.28 0.7 0.66
outer loop
vertex 3.06 -4.66 7.84
vertex 2.92 -4.56 7.79
vertex 2.89 -4.63 7.88
endloop
endfacet
facet normal -0.28 -0.7 -0.66
outer loop
vertex 2.85 -5.25 7.28
vertex 2.74 -5.29 7.37
vertex 2.63 -5.21 7.34
endloop
endfacet
facet normal 0.28 0.7 0.66
outer loop
vertex 3.06 -4.66 7.84
vertex 2.89 -4.63 7.88
vertex 2.98 -4.69 7.9
endloop
endfacet
facet normal 0.8 -0.26 -0.55
outer loop
vertex 3.05 -4.67 7.84
vertex 3.01 -4.62 7.75
vertex 3.18 -4.34 7.87
endloop
endfacet
facet normal 0.8 -0.26 -0.55
outer loop
vertex 3.05 -4.67 7.84
vertex 3.18 -4.34 7.87
vertex 3.2 -4.36 7.91
endloop
endfacet
facet normal -0.08 0.43 -0.9
outer loop
vertex 3.01 -4.62 7.75
vertex 2.92 -4.57 7.78
vertex 3.14 -4.31 7.88
endloop
endfacet
facet normal -0.08 0.43 -0.9
outer loop
vertex 3.01 -4.62 7.75
vertex 3.14 -4.31 7.88
vertex 3.18 -4.34 7.87
endloop
endfacet
facet normal -0.75 0.66 0.02
outer loop
vertex 2.92 -4.57 7.78
vertex 2.91 -4.59 7.89
vertex 3.14 -4.32 7.93
endloop
endfacet
facet normal -0.75 0.66 0.02
outer loop
vertex 2.92 -4.57 7.78
vertex 3.14 -4.32 7.93
vertex 3.14 -4.31 7.88
endloop
endfacet
facet normal -0.29 0.12 0.95
outer loop
vertex 2.91 -4.59 7.89
vertex 2.99 -4.65 7.92
vertex 3.17 -4.35 7.94
endloop
endfacet
facet normal -0.29 0.12 0.95
outer loop
vertex 2.91 -4.59 7.89
vertex 3.17 -4.35 7.94
vertex 3.14 -4.32 7.93
endloop
endfacet
facet normal 0.67 -0.45 0.6
outer loop
vertex 2.99 -4.65 7.92
vertex 3.05 -4.67 7.84
vertex 3.2 -4.36 7.91
endloop
endfacet
facet normal 0.67 -0.45 0.6
outer loop
vertex 2.99 -4.65 7.92
vertex 3.2 -4.36 7.91
vertex 3.17 -4.35 7.94
endloop
endfacet
facet normal -0.55 -0.81 -0.2
outer loop
vertex 3.05 -4.67 7.84
vertex 2.92 -4.57 7.78
vertex 3.01 -4.62 7.75
endloop
endfacet
facet normal 0.55 0.81 0.2
outer loop
vertex 3.2 -4.36 7.91
vertex 3.18 -4.34 7.87
vertex 3.14 -4.31 7.88
endloop
endfacet
facet normal -0.55 -0.81 -0.2
outer loop
vertex 3.05 -4.67 7.84
vertex 2.91 -4.59 7.89
vertex 2.92 -4.57 7.78
endloop
endfacet
facet normal 0.55 0.81 0.2
outer loop
vertex 3.2 -4.36 7.91
vertex 3.14 -4.31 7.88
vertex 3.14 -4.32 7.93
endloop
endfacet
facet normal -0.55 -0.81 -0.2
outer loop
vertex 3.05 -4.67 7.84
vertex 2.99 -4.65 7.92
vertex 2.91 -4.59 7.89
endloop
endfacet
facet normal 0.55 0.81 0.2
outer loop
vertex 3.2 -4.36 7.91
vertex 3.14 -4.32 7.93
vertex 3.17 -4.35 7.94
endloop
endfacet
facet normal -0.39 -0.87 -0.3
outer loop
vertex -0.25 0.63 10.3
vertex 0.06 0.55 10.14
vertex 0.45 -0.02 11.26
endloop
endfacet
facet normal -0.39 -0.87 -0.3
outer loop
vertex -0.25 0.63 10.3
vertex 0.45 -0.02 11.26
vertex 0.18 0.06 11.4
endloop
endfacet
facet normal 0.71 -0.5 -0.5
outer loop
vertex 0.06 0.55 10.14
vertex 0.28 0.81 10.2
vertex 0.65 0.21 11.32
endloop
endfacet
facet normal 0.71 -0.5 -0.5
outer loop
vertex 0.06 0.55 10.14
vertex 0.65 0.21 11.32
vertex 0.45 -0.02 11.26
endloop
endfacet
facet normal 0.84 0.54 0.02
outer loop
vertex 0.28 0.81 10.2
vertex 0.12 1.06 10.4
vertex 0.5 0.42 11.48
endloop
endfacet
facet normal 0.84 0.54 0.02
outer loop
vertex 0.28 0.81 10.2
vertex 0.5 0.42 11.48
vertex 0.65 0.21 11.32
endloop
endfacet
facet normal -0.18 0.82 0.54
outer loop
vertex 0.12 1.06 10.4
vertex -0.21 0.95 10.46
vertex 0.22 0.33 11.54
endloop
endfacet
facet normal -0.18 0.82 0.54
outer loop
vertex 0.12 1.06 10.4
vertex 0.22 0.33 11.54
vertex 0.5 0.42 11.48
endloop
endfacet
facet normal -0.94 -0.05 0.34
outer loop
vertex -0.21 0.95 10.46
vertex -0.25 0.63 10.3
vertex 0.18 0.06 11.4
endloop
endfacet
facet normal -0.94 -0.05 0.34
outer loop
vertex -0.21 0.95 10.46
vertex 0.18 0.06 11.4
vertex 0.22 0.33 11.54
endloop
endfacet
facet normal -0.3 0.46 -0.84
outer loop
vertex -0.25 0.63 10.3
vertex 0.28 0.81 10.2
vertex 0.06 0.55 10.14
endloop
endfacet
facet normal 0.3 -0.46 0.84
outer loop
vertex 0.18 0.06 11.4
vertex 0.45 -0.02 11.26
vertex 0.65 0.21 11.32
endloop
endfacet
facet normal -0.3 0.46 -0.84
outer loop
vertex -0.25 0.63 10.3
vertex 0.12 1.06 10.4
vertex 0.28 0.81 10.2
endloop
endfacet
facet normal 0.3 -0.46 0.84
outer loop
vertex 0.18 0.06 11.4
vertex 0.65 0.21 11.32
vertex 0.5 0.42 11.48
endloop
endfacet
facet normal -0.3 0.46 -0.84
outer loop
vertex -0.25 0.63 10.3
vertex -0.21 0.95 10.46
vertex 0.12 1.06 10.4
endloop
endfacet
facet normal 0.3 -0.46 0.84
outer loop
vertex 0.18 0.06 11.4
vertex 0.5 0.42 11.48
vertex 0.22 0.33 11.54
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex -0.96 -1.3 12.97
vertex 1.22 -1.19 13.77
vertex 0.92 0.81 14.32
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex -0.96 -1.3 12.97
vertex 0.92 0.81 14.32
vertex -1.26 0.7 13.52
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex -0.94 0.99 12.61
vertex 1.24 1.1 13.41
vertex 1.54 -0.9 12.86
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex -0.94 0.99 12.61
vertex 1.54 -0.9 12.86
vertex -0.64 -1.01 12.07
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex -0.64 -1.01 12.07
vertex 1.54 -0.9 12.86
vertex 1.22 -1.19 13.77
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex -0.64 -1.01 12.07
vertex 1.22 -1.19 13.77
vertex -0.96 -1.3 12.97
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 1.24 1.1 13.41
vertex -0.94 0.99 12.61
vertex -1.26 0.7 13.52
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 1.24 1.1 13.41
vertex -1.26 0.7 13.52
vertex 0.92 0.81 14.32
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex -0.94 0.99 12.61
vertex -0.64 -1.01 12.07
vertex -0.96 -1.3 12.97
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex -0.94 0.99 12.61
vertex -0.96 -1.3 12.97
vertex -1.26 0.7 13.52
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 1.54 -0.9 12.86
vertex 1.24 1.1 13.41
vertex 0.92 0.81 14.32
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 1.54 -0.9 12.86
vertex 0.92 0.81 14.32
vertex 1.22 -1.19 13.77
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex -0.84 -0.23 12.72
vertex 1.2 -0.13 13.46
vertex 1.04 0.91 13.75
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex -0.84 -0.23 12.72
vertex 1.04 0.91 13.75
vertex -0.99 0.81 13
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex -0.36 1.4 11.18
vertex 1.68 1.5 11.93
vertex 1.83 0.46 11.64
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex -0.36 1.4 11.18
vertex 1.83 0.46 11.64
vertex -0.2 0.36 10.9
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex -0.2 0.36 10.9
vertex 1.83 0.46 11.64
vertex 1.2 -0.13 13.46
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex -0.2 0.36 10.9
vertex 1.2 -0.13 13.46
vertex -0.84 -0.23 12.72
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 1.68 1.5 11.93
vertex -0.36 1.4 11.18
vertex -0.99 0.81 13
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 1.68 1.5 11.93
vertex -0.99 0.81 13
vertex 1.04 0.91 13.75
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex -0.36 1.4 11.18
vertex -0.2 0.36 10.9
vertex -0.84 -0.23 12.72
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex -0.36 1.4 11.18
vertex -0.84 -0.23 12.72
vertex -0.99 0.81 13
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 1.83 0.46 11.64
vertex 1.68 1.5 11.93
vertex 1.04 0.91 13.75
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 1.83 0.46 11.64
vertex 1.04 0.91 13.75
vertex 1.2 -0.13 13.46
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex -0.77 -1.07 12.38
vertex -0.37 -1.05 12.53
vertex -0.57 0.28 12.9
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex -0.77 -1.07 12.38
vertex -0.57 0.28 12.9
vertex -0.97 0.26 12.75
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex -0.48 0.71 11.35
vertex -0.08 0.74 11.5
vertex 0.12 -0.6 11.13
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex -0.48 0.71 11.35
vertex 0.12 -0.6 11.13
vertex -0.29 -0.62 10.99
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex -0.29 -0.62 10.99
vertex 0.12 -0.6 11.13
vertex -0.37 -1.05 12.53
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex -0.29 -0.62 10.99
vertex -0.37 -1.05 12.53
vertex -0.77 -1.07 12.38
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex -0.08 0.74 11.5
vertex -0.48 0.71 11.35
vertex -0.97 0.26 12.75
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex -0.08 0.74 11.5
vertex -0.97 0.26 12.75
vertex -0.57 0.28 12.9
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex -0.48 0.71 11.35
vertex -0.29 -0.62 10.99
vertex -0.77 -1.07 12.38
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex -0.48 0.71 11.35
vertex -0.77 -1.07 12.38
vertex -0.97 0.26 12.75
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 0.12 -0.6 11.13
vertex -0.08 0.74 11.5
vertex -0.57 0.28 12.9
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 0.12 -0.6 11.13
vertex -0.57 0.28 12.9
vertex -0.37 -1.05 12.53
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex 1.03 -0.98 13.04
vertex 1.44 -0.96 13.19
vertex 1.24 0.37 13.55
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex 1.03 -0.98 13.04
vertex 1.24 0.37 13.55
vertex 0.83 0.35 13.41
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex 1.32 0.81 12.01
vertex 1.73 0.83 12.16
vertex 1.92 -0.51 11.79
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex 1.32 0.81 12.01
vertex 1.92 -0.51 11.79
vertex 1.52 -0.53 11.64
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex 1.52 -0.53 11.64
vertex 1.92 -0.51 11.79
vertex 1.44 -0.96 13.19
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex 1.52 -0.53 11.64
vertex 1.44 -0.96 13.19
vertex 1.03 -0.98 13.04
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 1.73 0.83 12.16
vertex 1.32 0.81 12.01
vertex 0.83 0.35 13.41
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 1.73 0.83 12.16
vertex 0.83 0.35 13.41
vertex 1.24 0.37 13.55
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex 1.32 0.81 12.01
vertex 1.52 -0.53 11.64
vertex 1.03 -0.98 13.04
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex 1.32 0.81 12.01
vertex 1.03 -0.98 13.04
vertex 0.83 0.35 13.41
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 1.92 -0.51 11.79
vertex 1.73 0.83 12.16
vertex 1.24 0.37 13.55
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 1.92 -0.51 11.79
vertex 1.24 0.37 13.55
vertex 1.44 -0.96 13.19
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex 0.23 -1.14 12.58
vertex 0.55 -1.13 12.7
vertex 0.38 -0.02 13
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex 0.23 -1.14 12.58
vertex 0.38 -0.02 13
vertex 0.06 -0.03 12.88
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex 0.38 0.26 11.98
vertex 0.7 0.28 12.09
vertex 0.87 -0.83 11.79
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex 0.38 0.26 11.98
vertex 0.87 -0.83 11.79
vertex 0.55 -0.85 11.67
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex 0.55 -0.85 11.67
vertex 0.87 -0.83 11.79
vertex 0.55 -1.13 12.7
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex 0.55 -0.85 11.67
vertex 0.55 -1.13 12.7
vertex 0.23 -1.14 12.58
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 0.7 0.28 12.09
vertex 0.38 0.26 11.98
vertex 0.06 -0.03 12.88
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 0.7 0.28 12.09
vertex 0.06 -0.03 12.88
vertex 0.38 -0.02 13
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex 0.38 0.26 11.98
vertex 0.55 -0.85 11.67
vertex 0.23 -1.14 12.58
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex 0.38 0.26 11.98
vertex 0.23 -1.14 12.58
vertex 0.06 -0.03 12.88
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 0.87 -0.83 11.79
vertex 0.7 0.28 12.09
vertex 0.38 -0.02 13
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 0.87 -0.83 11.79
vertex 0.38 -0.02 13
vertex 0.55 -1.13 12.7
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex -0.36 -0.81 11.5
vertex 0.44 -0.77 11.79
vertex 0.34 -0.1 11.97
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex -0.36 -0.81 11.5
vertex 0.34 -0.1 11.97
vertex -0.46 -0.14 11.68
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex -0.34 -0.03 11.34
vertex 0.46 0.01 11.64
vertex 0.56 -0.66 11.46
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex -0.34 -0.03 11.34
vertex 0.56 -0.66 11.46
vertex -0.24 -0.7 11.16
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex -0.24 -0.7 11.16
vertex 0.56 -0.66 11.46
vertex 0.44 -0.77 11.79
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex -0.24 -0.7 11.16
vertex 0.44 -0.77 11.79
vertex -0.36 -0.81 11.5
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 0.46 0.01 11.64
vertex -0.34 -0.03 11.34
vertex -0.46 -0.14 11.68
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 0.46 0.01 11.64
vertex -0.46 -0.14 11.68
vertex 0.34 -0.1 11.97
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex -0.34 -0.03 11.34
vertex -0.24 -0.7 11.16
vertex -0.36 -0.81 11.5
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex -0.34 -0.03 11.34
vertex -0.36 -0.81 11.5
vertex -0.46 -0.14 11.68
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 0.56 -0.66 11.46
vertex 0.46 0.01 11.64
vertex 0.34 -0.1 11.97
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 0.56 -0.66 11.46
vertex 0.34 -0.1 11.97
vertex 0.44 -0.77 11.79
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex 0.86 -0.75 11.95
vertex 1.66 -0.71 12.24
vertex 1.57 -0.04 12.42
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex 0.86 -0.75 11.95
vertex 1.57 -0.04 12.42
vertex 0.77 -0.08 12.13
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex 0.88 0.03 11.79
vertex 1.68 0.07 12.08
vertex 1.78 -0.6 11.9
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex 0.88 0.03 11.79
vertex 1.78 -0.6 11.9
vertex 0.98 -0.64 11.61
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex 0.98 -0.64 11.61
vertex 1.78 -0.6 11.9
vertex 1.66 -0.71 12.24
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex 0.98 -0.64 11.61
vertex 1.66 -0.71 12.24
vertex 0.86 -0.75 11.95
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 1.68 0.07 12.08
vertex 0.88 0.03 11.79
vertex 0.77 -0.08 12.13
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 1.68 0.07 12.08
vertex 0.77 -0.08 12.13
vertex 1.57 -0.04 12.42
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex 0.88 0.03 11.79
vertex 0.98 -0.64 11.61
vertex 0.86 -0.75 11.95
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex 0.88 0.03 11.79
vertex 0.86 -0.75 11.95
vertex 0.77 -0.08 12.13
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 1.78 -0.6 11.9
vertex 1.68 0.07 12.08
vertex 1.57 -0.04 12.42
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 1.78 -0.6 11.9
vertex 1.57 -0.04 12.42
vertex 1.66 -0.71 12.24
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex -0.19 -0.25 12.27
vertex 0.01 -0.24 12.34
vertex -0.02 -0.04 12.4
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex -0.19 -0.25 12.27
vertex -0.02 -0.04 12.4
vertex -0.23 -0.05 12.32
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex -0.16 0.02 12.13
vertex 0.05 0.03 12.2
vertex 0.08 -0.18 12.15
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex -0.16 0.02 12.13
vertex 0.08 -0.18 12.15
vertex -0.13 -0.19 12.07
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex -0.13 -0.19 12.07
vertex 0.08 -0.18 12.15
vertex 0.01 -0.24 12.34
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex -0.13 -0.19 12.07
vertex 0.01 -0.24 12.34
vertex -0.19 -0.25 12.27
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 0.05 0.03 12.2
vertex -0.16 0.02 12.13
vertex -0.23 -0.05 12.32
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 0.05 0.03 12.2
vertex -0.23 -0.05 12.32
vertex -0.02 -0.04 12.4
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex -0.16 0.02 12.13
vertex -0.13 -0.19 12.07
vertex -0.19 -0.25 12.27
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex -0.16 0.02 12.13
vertex -0.19 -0.25 12.27
vertex -0.23 -0.05 12.32
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 0.08 -0.18 12.15
vertex 0.05 0.03 12.2
vertex -0.02 -0.04 12.4
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 0.08 -0.18 12.15
vertex -0.02 -0.04 12.4
vertex 0.01 -0.24 12.34
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex 0.79 -0.21 12.63
vertex 1 -0.19 12.7
vertex 0.97 0.01 12.76
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex 0.79 -0.21 12.63
vertex 0.97 0.01 12.76
vertex 0.76 0 12.69
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex 0.83 0.07 12.49
vertex 1.04 0.08 12.56
vertex 1.07 -0.13 12.51
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex 0.83 0.07 12.49
vertex 1.07 -0.13 12.51
vertex 0.86 -0.14 12.43
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex 0.86 -0.14 12.43
vertex 1.07 -0.13 12.51
vertex 1 -0.19 12.7
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex 0.86 -0.14 12.43
vertex 1 -0.19 12.7
vertex 0.79 -0.21 12.63
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 1.04 0.08 12.56
vertex 0.83 0.07 12.49
vertex 0.76 0 12.69
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 1.04 0.08 12.56
vertex 0.76 0 12.69
vertex 0.97 0.01 12.76
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex 0.83 0.07 12.49
vertex 0.86 -0.14 12.43
vertex 0.79 -0.21 12.63
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex 0.83 0.07 12.49
vertex 0.79 -0.21 12.63
vertex 0.76 0 12.69
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 1.07 -0.13 12.51
vertex 1.04 0.08 12.56
vertex 0.97 0.01 12.76
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 1.07 -0.13 12.51
vertex 0.97 0.01 12.76
vertex 1 -0.19 12.7
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex 0.2 -0.68 10.72
vertex 1.73 -0.6 11.28
vertex 1.54 0.66 11.62
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex 0.2 -0.68 10.72
vertex 1.54 0.66 11.62
vertex 0.01 0.58 11.07
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex 0.14 0.7 10.7
vertex 1.67 0.78 11.26
vertex 1.85 -0.48 10.92
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex 0.14 0.7 10.7
vertex 1.85 -0.48 10.92
vertex 0.33 -0.56 10.36
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex 0.33 -0.56 10.36
vertex 1.85 -0.48 10.92
vertex 1.73 -0.6 11.28
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex 0.33 -0.56 10.36
vertex 1.73 -0.6 11.28
vertex 0.2 -0.68 10.72
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 1.67 0.78 11.26
vertex 0.14 0.7 10.7
vertex 0.01 0.58 11.07
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 1.67 0.78 11.26
vertex 0.01 0.58 11.07
vertex 1.54 0.66 11.62
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex 0.14 0.7 10.7
vertex 0.33 -0.56 10.36
vertex 0.2 -0.68 10.72
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex 0.14 0.7 10.7
vertex 0.2 -0.68 10.72
vertex 0.01 0.58 11.07
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 1.85 -0.48 10.92
vertex 1.67 0.78 11.26
vertex 1.54 0.66 11.62
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 1.85 -0.48 10.92
vertex 1.54 0.66 11.62
vertex 1.73 -0.6 11.28
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex -0.13 -0.35 11.43
vertex 0.16 -0.33 11.53
vertex 0.04 0.48 11.75
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex -0.13 -0.35 11.43
vertex 0.04 0.48 11.75
vertex -0.25 0.47 11.65
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex 0.02 0.71 10.88
vertex 0.31 0.73 10.98
vertex 0.43 -0.09 10.76
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex 0.02 0.71 10.88
vertex 0.43 -0.09 10.76
vertex 0.14 -0.1 10.66
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex 0.14 -0.1 10.66
vertex 0.43 -0.09 10.76
vertex 0.16 -0.33 11.53
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex 0.14 -0.1 10.66
vertex 0.16 -0.33 11.53
vertex -0.13 -0.35 11.43
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 0.31 0.73 10.98
vertex 0.02 0.71 10.88
vertex -0.25 0.47 11.65
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 0.31 0.73 10.98
vertex -0.25 0.47 11.65
vertex 0.04 0.48 11.75
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex 0.02 0.71 10.88
vertex 0.14 -0.1 10.66
vertex -0.13 -0.35 11.43
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex 0.02 0.71 10.88
vertex -0.13 -0.35 11.43
vertex -0.25 0.47 11.65
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 0.43 -0.09 10.76
vertex 0.31 0.73 10.98
vertex 0.04 0.48 11.75
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 0.43 -0.09 10.76
vertex 0.04 0.48 11.75
vertex 0.16 -0.33 11.53
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex 1.21 -0.28 11.92
vertex 1.5 -0.27 12.02
vertex 1.38 0.55 12.24
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex 1.21 -0.28 11.92
vertex 1.38 0.55 12.24
vertex 1.09 0.53 12.14
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex 1.35 0.78 11.37
vertex 1.65 0.8 11.47
vertex 1.77 -0.02 11.25
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex 1.35 0.78 11.37
vertex 1.77 -0.02 11.25
vertex 1.48 -0.03 11.15
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex 1.48 -0.03 11.15
vertex 1.77 -0.02 11.25
vertex 1.5 -0.27 12.02
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex 1.48 -0.03 11.15
vertex 1.5 -0.27 12.02
vertex 1.21 -0.28 11.92
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 1.65 0.8 11.47
vertex 1.35 0.78 11.37
vertex 1.09 0.53 12.14
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 1.65 0.8 11.47
vertex 1.09 0.53 12.14
vertex 1.38 0.55 12.24
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex 1.35 0.78 11.37
vertex 1.48 -0.03 11.15
vertex 1.21 -0.28 11.92
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex 1.35 0.78 11.37
vertex 1.21 -0.28 11.92
vertex 1.09 0.53 12.14
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 1.77 -0.02 11.25
vertex 1.65 0.8 11.47
vertex 1.38 0.55 12.24
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 1.77 -0.02 11.25
vertex 1.38 0.55 12.24
vertex 1.5 -0.27 12.02
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex 0.17 -0.6 11.46
vertex 0.28 -0.59 11.5
vertex 0.26 -0.41 11.55
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex 0.17 -0.6 11.46
vertex 0.26 -0.41 11.55
vertex 0.14 -0.42 11.51
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex 0.23 -0.34 11.26
vertex 0.35 -0.33 11.3
vertex 0.37 -0.51 11.25
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex 0.23 -0.34 11.26
vertex 0.37 -0.51 11.25
vertex 0.26 -0.52 11.21
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex 0.26 -0.52 11.21
vertex 0.37 -0.51 11.25
vertex 0.28 -0.59 11.5
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex 0.26 -0.52 11.21
vertex 0.28 -0.59 11.5
vertex 0.17 -0.6 11.46
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 0.35 -0.33 11.3
vertex 0.23 -0.34 11.26
vertex 0.14 -0.42 11.51
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 0.35 -0.33 11.3
vertex 0.14 -0.42 11.51
vertex 0.26 -0.41 11.55
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex 0.23 -0.34 11.26
vertex 0.26 -0.52 11.21
vertex 0.17 -0.6 11.46
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex 0.23 -0.34 11.26
vertex 0.17 -0.6 11.46
vertex 0.14 -0.42 11.51
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 0.37 -0.51 11.25
vertex 0.35 -0.33 11.3
vertex 0.26 -0.41 11.55
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 0.37 -0.51 11.25
vertex 0.26 -0.41 11.55
vertex 0.28 -0.59 11.5
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex 0.37 -0.42 11.05
vertex 0.49 -0.42 11.1
vertex 0.46 -0.24 11.15
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex 0.37 -0.42 11.05
vertex 0.46 -0.24 11.15
vertex 0.35 -0.25 11.1
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex 0.42 -0.17 10.88
vertex 0.54 -0.17 10.92
vertex 0.57 -0.35 10.87
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex 0.42 -0.17 10.88
vertex 0.57 -0.35 10.87
vertex 0.45 -0.35 10.83
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex 0.45 -0.35 10.83
vertex 0.57 -0.35 10.87
vertex 0.49 -0.42 11.1
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex 0.45 -0.35 10.83
vertex 0.49 -0.42 11.1
vertex 0.37 -0.42 11.05
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 0.54 -0.17 10.92
vertex 0.42 -0.17 10.88
vertex 0.35 -0.25 11.1
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 0.54 -0.17 10.92
vertex 0.35 -0.25 11.1
vertex 0.46 -0.24 11.15
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex 0.42 -0.17 10.88
vertex 0.45 -0.35 10.83
vertex 0.37 -0.42 11.05
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex 0.42 -0.17 10.88
vertex 0.37 -0.42 11.05
vertex 0.35 -0.25 11.1
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 0.57 -0.35 10.87
vertex 0.54 -0.17 10.92
vertex 0.46 -0.24 11.15
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 0.57 -0.35 10.87
vertex 0.46 -0.24 11.15
vertex 0.49 -0.42 11.1
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex 0.42 -0.59 11.55
vertex 0.53 -0.58 11.59
vertex 0.5 -0.4 11.64
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex 0.42 -0.59 11.55
vertex 0.5 -0.4 11.64
vertex 0.39 -0.41 11.6
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex 0.48 -0.33 11.35
vertex 0.59 -0.32 11.39
vertex 0.62 -0.5 11.34
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex 0.48 -0.33 11.35
vertex 0.62 -0.5 11.34
vertex 0.5 -0.5 11.3
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex 0.5 -0.5 11.3
vertex 0.62 -0.5 11.34
vertex 0.53 -0.58 11.59
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex 0.5 -0.5 11.3
vertex 0.53 -0.58 11.59
vertex 0.42 -0.59 11.55
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 0.59 -0.32 11.39
vertex 0.48 -0.33 11.35
vertex 0.39 -0.41 11.6
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 0.59 -0.32 11.39
vertex 0.39 -0.41 11.6
vertex 0.5 -0.4 11.64
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex 0.48 -0.33 11.35
vertex 0.5 -0.5 11.3
vertex 0.42 -0.59 11.55
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex 0.48 -0.33 11.35
vertex 0.42 -0.59 11.55
vertex 0.39 -0.41 11.6
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 0.62 -0.5 11.34
vertex 0.59 -0.32 11.39
vertex 0.5 -0.4 11.64
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 0.62 -0.5 11.34
vertex 0.5 -0.4 11.64
vertex 0.53 -0.58 11.59
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex 0.62 -0.41 11.15
vertex 0.74 -0.41 11.19
vertex 0.71 -0.23 11.24
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex 0.62 -0.41 11.15
vertex 0.71 -0.23 11.24
vertex 0.59 -0.23 11.19
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex 0.67 -0.16 10.97
vertex 0.79 -0.16 11.01
vertex 0.81 -0.33 10.96
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex 0.67 -0.16 10.97
vertex 0.81 -0.33 10.96
vertex 0.7 -0.34 10.92
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex 0.7 -0.34 10.92
vertex 0.81 -0.33 10.96
vertex 0.74 -0.41 11.19
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex 0.7 -0.34 10.92
vertex 0.74 -0.41 11.19
vertex 0.62 -0.41 11.15
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 0.79 -0.16 11.01
vertex 0.67 -0.16 10.97
vertex 0.59 -0.23 11.19
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 0.79 -0.16 11.01
vertex 0.59 -0.23 11.19
vertex 0.71 -0.23 11.24
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex 0.67 -0.16 10.97
vertex 0.7 -0.34 10.92
vertex 0.62 -0.41 11.15
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex 0.67 -0.16 10.97
vertex 0.62 -0.41 11.15
vertex 0.59 -0.23 11.19
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 0.81 -0.33 10.96
vertex 0.79 -0.16 11.01
vertex 0.71 -0.23 11.24
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 0.81 -0.33 10.96
vertex 0.71 -0.23 11.24
vertex 0.74 -0.41 11.19
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex 0.66 -0.57 11.64
vertex 0.78 -0.57 11.68
vertex 0.75 -0.39 11.73
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex 0.66 -0.57 11.64
vertex 0.75 -0.39 11.73
vertex 0.64 -0.4 11.69
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex 0.72 -0.31 11.44
vertex 0.84 -0.31 11.48
vertex 0.87 -0.49 11.43
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex 0.72 -0.31 11.44
vertex 0.87 -0.49 11.43
vertex 0.75 -0.49 11.39
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex 0.75 -0.49 11.39
vertex 0.87 -0.49 11.43
vertex 0.78 -0.57 11.68
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex 0.75 -0.49 11.39
vertex 0.78 -0.57 11.68
vertex 0.66 -0.57 11.64
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 0.84 -0.31 11.48
vertex 0.72 -0.31 11.44
vertex 0.64 -0.4 11.69
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 0.84 -0.31 11.48
vertex 0.64 -0.4 11.69
vertex 0.75 -0.39 11.73
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex 0.72 -0.31 11.44
vertex 0.75 -0.49 11.39
vertex 0.66 -0.57 11.64
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex 0.72 -0.31 11.44
vertex 0.66 -0.57 11.64
vertex 0.64 -0.4 11.69
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 0.87 -0.49 11.43
vertex 0.84 -0.31 11.48
vertex 0.75 -0.39 11.73
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 0.87 -0.49 11.43
vertex 0.75 -0.39 11.73
vertex 0.78 -0.57 11.68
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex 0.87 -0.4 11.24
vertex 0.98 -0.39 11.28
vertex 0.96 -0.22 11.33
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex 0.87 -0.4 11.24
vertex 0.96 -0.22 11.33
vertex 0.84 -0.22 11.28
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex 0.92 -0.15 11.06
vertex 1.04 -0.14 11.1
vertex 1.06 -0.32 11.05
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex 0.92 -0.15 11.06
vertex 1.06 -0.32 11.05
vertex 0.95 -0.33 11.01
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex 0.95 -0.33 11.01
vertex 1.06 -0.32 11.05
vertex 0.98 -0.39 11.28
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex 0.95 -0.33 11.01
vertex 0.98 -0.39 11.28
vertex 0.87 -0.4 11.24
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 1.04 -0.14 11.1
vertex 0.92 -0.15 11.06
vertex 0.84 -0.22 11.28
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 1.04 -0.14 11.1
vertex 0.84 -0.22 11.28
vertex 0.96 -0.22 11.33
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex 0.92 -0.15 11.06
vertex 0.95 -0.33 11.01
vertex 0.87 -0.4 11.24
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex 0.92 -0.15 11.06
vertex 0.87 -0.4 11.24
vertex 0.84 -0.22 11.28
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 1.06 -0.32 11.05
vertex 1.04 -0.14 11.1
vertex 0.96 -0.22 11.33
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 1.06 -0.32 11.05
vertex 0.96 -0.22 11.33
vertex 0.98 -0.39 11.28
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex 0.91 -0.56 11.73
vertex 1.03 -0.55 11.77
vertex 1 -0.38 11.82
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex 0.91 -0.56 11.73
vertex 1 -0.38 11.82
vertex 0.88 -0.38 11.78
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex 0.97 -0.3 11.53
vertex 1.09 -0.3 11.57
vertex 1.11 -0.47 11.52
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex 0.97 -0.3 11.53
vertex 1.11 -0.47 11.52
vertex 1 -0.48 11.48
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex 1 -0.48 11.48
vertex 1.11 -0.47 11.52
vertex 1.03 -0.55 11.77
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex 1 -0.48 11.48
vertex 1.03 -0.55 11.77
vertex 0.91 -0.56 11.73
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 1.09 -0.3 11.57
vertex 0.97 -0.3 11.53
vertex 0.88 -0.38 11.78
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 1.09 -0.3 11.57
vertex 0.88 -0.38 11.78
vertex 1 -0.38 11.82
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex 0.97 -0.3 11.53
vertex 1 -0.48 11.48
vertex 0.91 -0.56 11.73
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex 0.97 -0.3 11.53
vertex 0.91 -0.56 11.73
vertex 0.88 -0.38 11.78
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 1.11 -0.47 11.52
vertex 1.09 -0.3 11.57
vertex 1 -0.38 11.82
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 1.11 -0.47 11.52
vertex 1 -0.38 11.82
vertex 1.03 -0.55 11.77
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex 1.11 -0.39 11.33
vertex 1.23 -0.38 11.37
vertex 1.2 -0.2 11.42
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex 1.11 -0.39 11.33
vertex 1.2 -0.2 11.42
vertex 1.09 -0.21 11.37
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex 1.17 -0.14 11.15
vertex 1.28 -0.13 11.19
vertex 1.31 -0.31 11.14
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex 1.17 -0.14 11.15
vertex 1.31 -0.31 11.14
vertex 1.19 -0.31 11.1
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex 1.19 -0.31 11.1
vertex 1.31 -0.31 11.14
vertex 1.23 -0.38 11.37
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex 1.19 -0.31 11.1
vertex 1.23 -0.38 11.37
vertex 1.11 -0.39 11.33
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 1.28 -0.13 11.19
vertex 1.17 -0.14 11.15
vertex 1.09 -0.21 11.37
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 1.28 -0.13 11.19
vertex 1.09 -0.21 11.37
vertex 1.2 -0.2 11.42
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex 1.17 -0.14 11.15
vertex 1.19 -0.31 11.1
vertex 1.11 -0.39 11.33
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex 1.17 -0.14 11.15
vertex 1.11 -0.39 11.33
vertex 1.09 -0.21 11.37
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 1.31 -0.31 11.14
vertex 1.28 -0.13 11.19
vertex 1.2 -0.2 11.42
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 1.31 -0.31 11.14
vertex 1.2 -0.2 11.42
vertex 1.23 -0.38 11.37
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex 1.16 -0.55 11.82
vertex 1.27 -0.54 11.86
vertex 1.25 -0.36 11.91
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex 1.16 -0.55 11.82
vertex 1.25 -0.36 11.91
vertex 1.13 -0.37 11.87
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex 1.22 -0.29 11.62
vertex 1.33 -0.28 11.66
vertex 1.36 -0.46 11.61
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex 1.22 -0.29 11.62
vertex 1.36 -0.46 11.61
vertex 1.24 -0.47 11.57
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex 1.24 -0.47 11.57
vertex 1.36 -0.46 11.61
vertex 1.27 -0.54 11.86
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex 1.24 -0.47 11.57
vertex 1.27 -0.54 11.86
vertex 1.16 -0.55 11.82
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 1.33 -0.28 11.66
vertex 1.22 -0.29 11.62
vertex 1.13 -0.37 11.87
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 1.33 -0.28 11.66
vertex 1.13 -0.37 11.87
vertex 1.25 -0.36 11.91
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex 1.22 -0.29 11.62
vertex 1.24 -0.47 11.57
vertex 1.16 -0.55 11.82
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex 1.22 -0.29 11.62
vertex 1.16 -0.55 11.82
vertex 1.13 -0.37 11.87
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 1.36 -0.46 11.61
vertex 1.33 -0.28 11.66
vertex 1.25 -0.36 11.91
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 1.36 -0.46 11.61
vertex 1.25 -0.36 11.91
vertex 1.27 -0.54 11.86
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex 1.36 -0.37 11.42
vertex 1.48 -0.37 11.46
vertex 1.45 -0.19 11.51
endloop
endfacet
facet normal -0.32 -0.29 0.9
outer loop
vertex 1.36 -0.37 11.42
vertex 1.45 -0.19 11.51
vertex 1.34 -0.2 11.46
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex 1.41 -0.12 11.24
vertex 1.53 -0.12 11.28
vertex 1.56 -0.3 11.23
endloop
endfacet
facet normal 0.32 0.29 -0.9
outer loop
vertex 1.41 -0.12 11.24
vertex 1.56 -0.3 11.23
vertex 1.44 -0.3 11.19
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex 1.44 -0.3 11.19
vertex 1.56 -0.3 11.23
vertex 1.48 -0.37 11.46
endloop
endfacet
facet normal 0.14 -0.96 -0.26
outer loop
vertex 1.44 -0.3 11.19
vertex 1.48 -0.37 11.46
vertex 1.36 -0.37 11.42
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 1.53 -0.12 11.28
vertex 1.41 -0.12 11.24
vertex 1.34 -0.2 11.46
endloop
endfacet
facet normal -0.14 0.96 0.26
outer loop
vertex 1.53 -0.12 11.28
vertex 1.34 -0.2 11.46
vertex 1.45 -0.19 11.51
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex 1.41 -0.12 11.24
vertex 1.44 -0.3 11.19
vertex 1.36 -0.37 11.42
endloop
endfacet
facet normal -0.94 -0.05 -0.34
outer loop
vertex 1.41 -0.12 11.24
vertex 1.36 -0.37 11.42
vertex 1.34 -0.2 11.46
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 1.56 -0.3 11.23
vertex 1.53 -0.12 11.28
vertex 1.45 -0.19 11.51
endloop
endfacet
facet normal 0.94 0.05 0.34
outer loop
vertex 1.56 -0.3 11.23
vertex 1.45 -0.19 11.51
vertex 1.48 -0.37 11.46
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -6.5 1 0
vertex -6.18 1 0
vertex -6.18 1.32 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -6.5 1 0
vertex -6.18 1.32 0
vertex -6.5 1.32 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.5 1.32 -0.35
vertex -6.18 1.32 -0.35
vertex -6.18 1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.5 1.32 -0.35
vertex -6.18 1 -0.35
vertex -6.5 1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -6.5 1 -0.35
vertex -6.18 1 -0.35
vertex -6.18 1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -6.5 1 -0.35
vertex -6.18 1 0
vertex -6.5 1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -6.18 1.32 -0.35
vertex -6.5 1.32 -0.35
vertex -6.5 1.32 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -6.18 1.32 -0.35
vertex -6.5 1.32 0
vertex -6.18 1.32 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -6.5 1.32 -0.35
vertex -6.5 1 -0.35
vertex -6.5 1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -6.5 1.32 -0.35
vertex -6.5 1 0
vertex -6.5 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -6.18 1 -0.35
vertex -6.18 1.32 -0.35
vertex -6.18 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -6.18 1 -0.35
vertex -6.18 1.32 0
vertex -6.18 1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -6.14 1 0
vertex -5.82 1 0
vertex -5.82 1.32 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -6.14 1 0
vertex -5.82 1.32 0
vertex -6.14 1.32 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.14 1.32 -0.35
vertex -5.82 1.32 -0.35
vertex -5.82 1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.14 1.32 -0.35
vertex -5.82 1 -0.35
vertex -6.14 1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -6.14 1 -0.35
vertex -5.82 1 -0.35
vertex -5.82 1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -6.14 1 -0.35
vertex -5.82 1 0
vertex -6.14 1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -5.82 1.32 -0.35
vertex -6.14 1.32 -0.35
vertex -6.14 1.32 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -5.82 1.32 -0.35
vertex -6.14 1.32 0
vertex -5.82 1.32 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -6.14 1.32 -0.35
vertex -6.14 1 -0.35
vertex -6.14 1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -6.14 1.32 -0.35
vertex -6.14 1 0
vertex -6.14 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -5.82 1 -0.35
vertex -5.82 1.32 -0.35
vertex -5.82 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -5.82 1 -0.35
vertex -5.82 1.32 0
vertex -5.82 1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -6.5 1.36 0
vertex -6.18 1.36 0
vertex -6.18 1.68 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -6.5 1.36 0
vertex -6.18 1.68 0
vertex -6.5 1.68 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.5 1.68 -0.35
vertex -6.18 1.68 -0.35
vertex -6.18 1.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.5 1.68 -0.35
vertex -6.18 1.36 -0.35
vertex -6.5 1.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -6.5 1.36 -0.35
vertex -6.18 1.36 -0.35
vertex -6.18 1.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -6.5 1.36 -0.35
vertex -6.18 1.36 0
vertex -6.5 1.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -6.18 1.68 -0.35
vertex -6.5 1.68 -0.35
vertex -6.5 1.68 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -6.18 1.68 -0.35
vertex -6.5 1.68 0
vertex -6.18 1.68 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -6.5 1.68 -0.35
vertex -6.5 1.36 -0.35
vertex -6.5 1.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -6.5 1.68 -0.35
vertex -6.5 1.36 0
vertex -6.5 1.68 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -6.18 1.36 -0.35
vertex -6.18 1.68 -0.35
vertex -6.18 1.68 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -6.18 1.36 -0.35
vertex -6.18 1.68 0
vertex -6.18 1.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.78 1.36 0
vertex -5.46 1.36 0
vertex -5.46 1.68 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.78 1.36 0
vertex -5.46 1.68 0
vertex -5.78 1.68 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.78 1.68 -0.35
vertex -5.46 1.68 -0.35
vertex -5.46 1.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.78 1.68 -0.35
vertex -5.46 1.36 -0.35
vertex -5.78 1.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.78 1.36 -0.35
vertex -5.46 1.36 -0.35
vertex -5.46 1.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.78 1.36 -0.35
vertex -5.46 1.36 0
vertex -5.78 1.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -5.46 1.68 -0.35
vertex -5.78 1.68 -0.35
vertex -5.78 1.68 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -5.46 1.68 -0.35
vertex -5.78 1.68 0
vertex -5.46 1.68 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.78 1.68 -0.35
vertex -5.78 1.36 -0.35
vertex -5.78 1.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.78 1.68 -0.35
vertex -5.78 1.36 0
vertex -5.78 1.68 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -5.46 1.36 -0.35
vertex -5.46 1.68 -0.35
vertex -5.46 1.68 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -5.46 1.36 -0.35
vertex -5.46 1.68 0
vertex -5.46 1.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -6.5 1.72 0
vertex -6.18 1.72 0
vertex -6.18 2.04 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -6.5 1.72 0
vertex -6.18 2.04 0
vertex -6.5 2.04 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.5 2.04 -0.35
vertex -6.18 2.04 -0.35
vertex -6.18 1.72 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.5 2.04 -0.35
vertex -6.18 1.72 -0.35
vertex -6.5 1.72 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -6.5 1.72 -0.35
vertex -6.18 1.72 -0.35
vertex -6.18 1.72 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -6.5 1.72 -0.35
vertex -6.18 1.72 0
vertex -6.5 1.72 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -6.18 2.04 -0.35
vertex -6.5 2.04 -0.35
vertex -6.5 2.04 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -6.18 2.04 -0.35
vertex -6.5 2.04 0
vertex -6.18 2.04 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -6.5 2.04 -0.35
vertex -6.5 1.72 -0.35
vertex -6.5 1.72 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -6.5 2.04 -0.35
vertex -6.5 1.72 0
vertex -6.5 2.04 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -6.18 1.72 -0.35
vertex -6.18 2.04 -0.35
vertex -6.18 2.04 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -6.18 1.72 -0.35
vertex -6.18 2.04 0
vertex -6.18 1.72 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.78 1.72 0
vertex -5.46 1.72 0
vertex -5.46 2.04 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.78 1.72 0
vertex -5.46 2.04 0
vertex -5.78 2.04 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.78 2.04 -0.35
vertex -5.46 2.04 -0.35
vertex -5.46 1.72 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.78 2.04 -0.35
vertex -5.46 1.72 -0.35
vertex -5.78 1.72 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.78 1.72 -0.35
vertex -5.46 1.72 -0.35
vertex -5.46 1.72 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.78 1.72 -0.35
vertex -5.46 1.72 0
vertex -5.78 1.72 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -5.46 2.04 -0.35
vertex -5.78 2.04 -0.35
vertex -5.78 2.04 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -5.46 2.04 -0.35
vertex -5.78 2.04 0
vertex -5.46 2.04 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.78 2.04 -0.35
vertex -5.78 1.72 -0.35
vertex -5.78 1.72 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.78 2.04 -0.35
vertex -5.78 1.72 0
vertex -5.78 2.04 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -5.46 1.72 -0.35
vertex -5.46 2.04 -0.35
vertex -5.46 2.04 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -5.46 1.72 -0.35
vertex -5.46 2.04 0
vertex -5.46 1.72 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -6.5 2.08 0
vertex -6.18 2.08 0
vertex -6.18 2.4 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -6.5 2.08 0
vertex -6.18 2.4 0
vertex -6.5 2.4 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.5 2.4 -0.35
vertex -6.18 2.4 -0.35
vertex -6.18 2.08 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.5 2.4 -0.35
vertex -6.18 2.08 -0.35
vertex -6.5 2.08 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -6.5 2.08 -0.35
vertex -6.18 2.08 -0.35
vertex -6.18 2.08 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -6.5 2.08 -0.35
vertex -6.18 2.08 0
vertex -6.5 2.08 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -6.18 2.4 -0.35
vertex -6.5 2.4 -0.35
vertex -6.5 2.4 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -6.18 2.4 -0.35
vertex -6.5 2.4 0
vertex -6.18 2.4 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -6.5 2.4 -0.35
vertex -6.5 2.08 -0.35
vertex -6.5 2.08 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -6.5 2.4 -0.35
vertex -6.5 2.08 0
vertex -6.5 2.4 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -6.18 2.08 -0.35
vertex -6.18 2.4 -0.35
vertex -6.18 2.4 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -6.18 2.08 -0.35
vertex -6.18 2.4 0
vertex -6.18 2.08 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.78 2.08 0
vertex -5.46 2.08 0
vertex -5.46 2.4 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.78 2.08 0
vertex -5.46 2.4 0
vertex -5.78 2.4 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.78 2.4 -0.35
vertex -5.46 2.4 -0.35
vertex -5.46 2.08 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.78 2.4 -0.35
vertex -5.46 2.08 -0.35
vertex -5.78 2.08 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.78 2.08 -0.35
vertex -5.46 2.08 -0.35
vertex -5.46 2.08 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.78 2.08 -0.35
vertex -5.46 2.08 0
vertex -5.78 2.08 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -5.46 2.4 -0.35
vertex -5.78 2.4 -0.35
vertex -5.78 2.4 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -5.46 2.4 -0.35
vertex -5.78 2.4 0
vertex -5.46 2.4 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.78 2.4 -0.35
vertex -5.78 2.08 -0.35
vertex -5.78 2.08 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.78 2.4 -0.35
vertex -5.78 2.08 0
vertex -5.78 2.4 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -5.46 2.08 -0.35
vertex -5.46 2.4 -0.35
vertex -5.46 2.4 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -5.46 2.08 -0.35
vertex -5.46 2.4 0
vertex -5.46 2.08 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -6.5 2.44 0
vertex -6.18 2.44 0
vertex -6.18 2.76 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -6.5 2.44 0
vertex -6.18 2.76 0
vertex -6.5 2.76 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.5 2.76 -0.35
vertex -6.18 2.76 -0.35
vertex -6.18 2.44 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.5 2.76 -0.35
vertex -6.18 2.44 -0.35
vertex -6.5 2.44 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -6.5 2.44 -0.35
vertex -6.18 2.44 -0.35
vertex -6.18 2.44 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -6.5 2.44 -0.35
vertex -6.18 2.44 0
vertex -6.5 2.44 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -6.18 2.76 -0.35
vertex -6.5 2.76 -0.35
vertex -6.5 2.76 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -6.18 2.76 -0.35
vertex -6.5 2.76 0
vertex -6.18 2.76 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -6.5 2.76 -0.35
vertex -6.5 2.44 -0.35
vertex -6.5 2.44 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -6.5 2.76 -0.35
vertex -6.5 2.44 0
vertex -6.5 2.76 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -6.18 2.44 -0.35
vertex -6.18 2.76 -0.35
vertex -6.18 2.76 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -6.18 2.44 -0.35
vertex -6.18 2.76 0
vertex -6.18 2.44 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -6.14 2.44 0
vertex -5.82 2.44 0
vertex -5.82 2.76 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -6.14 2.44 0
vertex -5.82 2.76 0
vertex -6.14 2.76 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.14 2.76 -0.35
vertex -5.82 2.76 -0.35
vertex -5.82 2.44 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.14 2.76 -0.35
vertex -5.82 2.44 -0.35
vertex -6.14 2.44 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -6.14 2.44 -0.35
vertex -5.82 2.44 -0.35
vertex -5.82 2.44 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -6.14 2.44 -0.35
vertex -5.82 2.44 0
vertex -6.14 2.44 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -5.82 2.76 -0.35
vertex -6.14 2.76 -0.35
vertex -6.14 2.76 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -5.82 2.76 -0.35
vertex -6.14 2.76 0
vertex -5.82 2.76 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -6.14 2.76 -0.35
vertex -6.14 2.44 -0.35
vertex -6.14 2.44 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -6.14 2.76 -0.35
vertex -6.14 2.44 0
vertex -6.14 2.76 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -5.82 2.44 -0.35
vertex -5.82 2.76 -0.35
vertex -5.82 2.76 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -5.82 2.44 -0.35
vertex -5.82 2.76 0
vertex -5.82 2.44 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.06 1 0
vertex -4.74 1 0
vertex -4.74 1.32 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.06 1 0
vertex -4.74 1.32 0
vertex -5.06 1.32 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.06 1.32 -0.35
vertex -4.74 1.32 -0.35
vertex -4.74 1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.06 1.32 -0.35
vertex -4.74 1 -0.35
vertex -5.06 1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.06 1 -0.35
vertex -4.74 1 -0.35
vertex -4.74 1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.06 1 -0.35
vertex -4.74 1 0
vertex -5.06 1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.74 1.32 -0.35
vertex -5.06 1.32 -0.35
vertex -5.06 1.32 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.74 1.32 -0.35
vertex -5.06 1.32 0
vertex -4.74 1.32 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.06 1.32 -0.35
vertex -5.06 1 -0.35
vertex -5.06 1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.06 1.32 -0.35
vertex -5.06 1 0
vertex -5.06 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.74 1 -0.35
vertex -4.74 1.32 -0.35
vertex -4.74 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.74 1 -0.35
vertex -4.74 1.32 0
vertex -4.74 1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.7 1 0
vertex -4.38 1 0
vertex -4.38 1.32 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.7 1 0
vertex -4.38 1.32 0
vertex -4.7 1.32 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.7 1.32 -0.35
vertex -4.38 1.32 -0.35
vertex -4.38 1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.7 1.32 -0.35
vertex -4.38 1 -0.35
vertex -4.7 1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.7 1 -0.35
vertex -4.38 1 -0.35
vertex -4.38 1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.7 1 -0.35
vertex -4.38 1 0
vertex -4.7 1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.38 1.32 -0.35
vertex -4.7 1.32 -0.35
vertex -4.7 1.32 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.38 1.32 -0.35
vertex -4.7 1.32 0
vertex -4.38 1.32 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.7 1.32 -0.35
vertex -4.7 1 -0.35
vertex -4.7 1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.7 1.32 -0.35
vertex -4.7 1 0
vertex -4.7 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.38 1 -0.35
vertex -4.38 1.32 -0.35
vertex -4.38 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.38 1 -0.35
vertex -4.38 1.32 0
vertex -4.38 1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.34 1 0
vertex -4.02 1 0
vertex -4.02 1.32 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.34 1 0
vertex -4.02 1.32 0
vertex -4.34 1.32 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.34 1.32 -0.35
vertex -4.02 1.32 -0.35
vertex -4.02 1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.34 1.32 -0.35
vertex -4.02 1 -0.35
vertex -4.34 1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.34 1 -0.35
vertex -4.02 1 -0.35
vertex -4.02 1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.34 1 -0.35
vertex -4.02 1 0
vertex -4.34 1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.02 1.32 -0.35
vertex -4.34 1.32 -0.35
vertex -4.34 1.32 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.02 1.32 -0.35
vertex -4.34 1.32 0
vertex -4.02 1.32 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.34 1.32 -0.35
vertex -4.34 1 -0.35
vertex -4.34 1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.34 1.32 -0.35
vertex -4.34 1 0
vertex -4.34 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.02 1 -0.35
vertex -4.02 1.32 -0.35
vertex -4.02 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.02 1 -0.35
vertex -4.02 1.32 0
vertex -4.02 1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.06 1.36 0
vertex -4.74 1.36 0
vertex -4.74 1.68 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.06 1.36 0
vertex -4.74 1.68 0
vertex -5.06 1.68 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.06 1.68 -0.35
vertex -4.74 1.68 -0.35
vertex -4.74 1.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.06 1.68 -0.35
vertex -4.74 1.36 -0.35
vertex -5.06 1.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.06 1.36 -0.35
vertex -4.74 1.36 -0.35
vertex -4.74 1.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.06 1.36 -0.35
vertex -4.74 1.36 0
vertex -5.06 1.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.74 1.68 -0.35
vertex -5.06 1.68 -0.35
vertex -5.06 1.68 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.74 1.68 -0.35
vertex -5.06 1.68 0
vertex -4.74 1.68 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.06 1.68 -0.35
vertex -5.06 1.36 -0.35
vertex -5.06 1.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.06 1.68 -0.35
vertex -5.06 1.36 0
vertex -5.06 1.68 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.74 1.36 -0.35
vertex -4.74 1.68 -0.35
vertex -4.74 1.68 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.74 1.36 -0.35
vertex -4.74 1.68 0
vertex -4.74 1.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.34 1.36 0
vertex -4.02 1.36 0
vertex -4.02 1.68 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.34 1.36 0
vertex -4.02 1.68 0
vertex -4.34 1.68 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.34 1.68 -0.35
vertex -4.02 1.68 -0.35
vertex -4.02 1.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.34 1.68 -0.35
vertex -4.02 1.36 -0.35
vertex -4.34 1.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.34 1.36 -0.35
vertex -4.02 1.36 -0.35
vertex -4.02 1.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.34 1.36 -0.35
vertex -4.02 1.36 0
vertex -4.34 1.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.02 1.68 -0.35
vertex -4.34 1.68 -0.35
vertex -4.34 1.68 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.02 1.68 -0.35
vertex -4.34 1.68 0
vertex -4.02 1.68 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.34 1.68 -0.35
vertex -4.34 1.36 -0.35
vertex -4.34 1.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.34 1.68 -0.35
vertex -4.34 1.36 0
vertex -4.34 1.68 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.02 1.36 -0.35
vertex -4.02 1.68 -0.35
vertex -4.02 1.68 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.02 1.36 -0.35
vertex -4.02 1.68 0
vertex -4.02 1.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.06 1.72 0
vertex -4.74 1.72 0
vertex -4.74 2.04 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.06 1.72 0
vertex -4.74 2.04 0
vertex -5.06 2.04 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.06 2.04 -0.35
vertex -4.74 2.04 -0.35
vertex -4.74 1.72 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.06 2.04 -0.35
vertex -4.74 1.72 -0.35
vertex -5.06 1.72 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.06 1.72 -0.35
vertex -4.74 1.72 -0.35
vertex -4.74 1.72 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.06 1.72 -0.35
vertex -4.74 1.72 0
vertex -5.06 1.72 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.74 2.04 -0.35
vertex -5.06 2.04 -0.35
vertex -5.06 2.04 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.74 2.04 -0.35
vertex -5.06 2.04 0
vertex -4.74 2.04 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.06 2.04 -0.35
vertex -5.06 1.72 -0.35
vertex -5.06 1.72 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.06 2.04 -0.35
vertex -5.06 1.72 0
vertex -5.06 2.04 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.74 1.72 -0.35
vertex -4.74 2.04 -0.35
vertex -4.74 2.04 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.74 1.72 -0.35
vertex -4.74 2.04 0
vertex -4.74 1.72 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.34 1.72 0
vertex -4.02 1.72 0
vertex -4.02 2.04 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.34 1.72 0
vertex -4.02 2.04 0
vertex -4.34 2.04 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.34 2.04 -0.35
vertex -4.02 2.04 -0.35
vertex -4.02 1.72 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.34 2.04 -0.35
vertex -4.02 1.72 -0.35
vertex -4.34 1.72 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.34 1.72 -0.35
vertex -4.02 1.72 -0.35
vertex -4.02 1.72 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.34 1.72 -0.35
vertex -4.02 1.72 0
vertex -4.34 1.72 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.02 2.04 -0.35
vertex -4.34 2.04 -0.35
vertex -4.34 2.04 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.02 2.04 -0.35
vertex -4.34 2.04 0
vertex -4.02 2.04 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.34 2.04 -0.35
vertex -4.34 1.72 -0.35
vertex -4.34 1.72 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.34 2.04 -0.35
vertex -4.34 1.72 0
vertex -4.34 2.04 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.02 1.72 -0.35
vertex -4.02 2.04 -0.35
vertex -4.02 2.04 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.02 1.72 -0.35
vertex -4.02 2.04 0
vertex -4.02 1.72 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.06 2.08 0
vertex -4.74 2.08 0
vertex -4.74 2.4 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.06 2.08 0
vertex -4.74 2.4 0
vertex -5.06 2.4 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.06 2.4 -0.35
vertex -4.74 2.4 -0.35
vertex -4.74 2.08 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.06 2.4 -0.35
vertex -4.74 2.08 -0.35
vertex -5.06 2.08 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.06 2.08 -0.35
vertex -4.74 2.08 -0.35
vertex -4.74 2.08 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.06 2.08 -0.35
vertex -4.74 2.08 0
vertex -5.06 2.08 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.74 2.4 -0.35
vertex -5.06 2.4 -0.35
vertex -5.06 2.4 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.74 2.4 -0.35
vertex -5.06 2.4 0
vertex -4.74 2.4 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.06 2.4 -0.35
vertex -5.06 2.08 -0.35
vertex -5.06 2.08 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.06 2.4 -0.35
vertex -5.06 2.08 0
vertex -5.06 2.4 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.74 2.08 -0.35
vertex -4.74 2.4 -0.35
vertex -4.74 2.4 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.74 2.08 -0.35
vertex -4.74 2.4 0
vertex -4.74 2.08 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.34 2.08 0
vertex -4.02 2.08 0
vertex -4.02 2.4 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.34 2.08 0
vertex -4.02 2.4 0
vertex -4.34 2.4 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.34 2.4 -0.35
vertex -4.02 2.4 -0.35
vertex -4.02 2.08 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.34 2.4 -0.35
vertex -4.02 2.08 -0.35
vertex -4.34 2.08 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.34 2.08 -0.35
vertex -4.02 2.08 -0.35
vertex -4.02 2.08 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.34 2.08 -0.35
vertex -4.02 2.08 0
vertex -4.34 2.08 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.02 2.4 -0.35
vertex -4.34 2.4 -0.35
vertex -4.34 2.4 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.02 2.4 -0.35
vertex -4.34 2.4 0
vertex -4.02 2.4 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.34 2.4 -0.35
vertex -4.34 2.08 -0.35
vertex -4.34 2.08 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.34 2.4 -0.35
vertex -4.34 2.08 0
vertex -4.34 2.4 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.02 2.08 -0.35
vertex -4.02 2.4 -0.35
vertex -4.02 2.4 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.02 2.08 -0.35
vertex -4.02 2.4 0
vertex -4.02 2.08 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.06 2.44 0
vertex -4.74 2.44 0
vertex -4.74 2.76 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.06 2.44 0
vertex -4.74 2.76 0
vertex -5.06 2.76 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.06 2.76 -0.35
vertex -4.74 2.76 -0.35
vertex -4.74 2.44 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.06 2.76 -0.35
vertex -4.74 2.44 -0.35
vertex -5.06 2.44 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.06 2.44 -0.35
vertex -4.74 2.44 -0.35
vertex -4.74 2.44 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.06 2.44 -0.35
vertex -4.74 2.44 0
vertex -5.06 2.44 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.74 2.76 -0.35
vertex -5.06 2.76 -0.35
vertex -5.06 2.76 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.74 2.76 -0.35
vertex -5.06 2.76 0
vertex -4.74 2.76 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.06 2.76 -0.35
vertex -5.06 2.44 -0.35
vertex -5.06 2.44 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -5.06 2.76 -0.35
vertex -5.06 2.44 0
vertex -5.06 2.76 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.74 2.44 -0.35
vertex -4.74 2.76 -0.35
vertex -4.74 2.76 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.74 2.44 -0.35
vertex -4.74 2.76 0
vertex -4.74 2.44 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.7 2.44 0
vertex -4.38 2.44 0
vertex -4.38 2.76 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.7 2.44 0
vertex -4.38 2.76 0
vertex -4.7 2.76 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.7 2.76 -0.35
vertex -4.38 2.76 -0.35
vertex -4.38 2.44 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.7 2.76 -0.35
vertex -4.38 2.44 -0.35
vertex -4.7 2.44 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.7 2.44 -0.35
vertex -4.38 2.44 -0.35
vertex -4.38 2.44 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.7 2.44 -0.35
vertex -4.38 2.44 0
vertex -4.7 2.44 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.38 2.76 -0.35
vertex -4.7 2.76 -0.35
vertex -4.7 2.76 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.38 2.76 -0.35
vertex -4.7 2.76 0
vertex -4.38 2.76 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.7 2.76 -0.35
vertex -4.7 2.44 -0.35
vertex -4.7 2.44 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.7 2.76 -0.35
vertex -4.7 2.44 0
vertex -4.7 2.76 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.38 2.44 -0.35
vertex -4.38 2.76 -0.35
vertex -4.38 2.76 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.38 2.44 -0.35
vertex -4.38 2.76 0
vertex -4.38 2.44 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.34 2.44 0
vertex -4.02 2.44 0
vertex -4.02 2.76 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.34 2.44 0
vertex -4.02 2.76 0
vertex -4.34 2.76 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.34 2.76 -0.35
vertex -4.02 2.76 -0.35
vertex -4.02 2.44 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.34 2.76 -0.35
vertex -4.02 2.44 -0.35
vertex -4.34 2.44 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.34 2.44 -0.35
vertex -4.02 2.44 -0.35
vertex -4.02 2.44 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.34 2.44 -0.35
vertex -4.02 2.44 0
vertex -4.34 2.44 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.02 2.76 -0.35
vertex -4.34 2.76 -0.35
vertex -4.34 2.76 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.02 2.76 -0.35
vertex -4.34 2.76 0
vertex -4.02 2.76 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.34 2.76 -0.35
vertex -4.34 2.44 -0.35
vertex -4.34 2.44 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.34 2.76 -0.35
vertex -4.34 2.44 0
vertex -4.34 2.76 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.02 2.44 -0.35
vertex -4.02 2.76 -0.35
vertex -4.02 2.76 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.02 2.44 -0.35
vertex -4.02 2.76 0
vertex -4.02 2.44 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.62 1 0
vertex -3.3 1 0
vertex -3.3 1.32 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.62 1 0
vertex -3.3 1.32 0
vertex -3.62 1.32 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.62 1.32 -0.35
vertex -3.3 1.32 -0.35
vertex -3.3 1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.62 1.32 -0.35
vertex -3.3 1 -0.35
vertex -3.62 1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.62 1 -0.35
vertex -3.3 1 -0.35
vertex -3.3 1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.62 1 -0.35
vertex -3.3 1 0
vertex -3.62 1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.3 1.32 -0.35
vertex -3.62 1.32 -0.35
vertex -3.62 1.32 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.3 1.32 -0.35
vertex -3.62 1.32 0
vertex -3.3 1.32 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.62 1.32 -0.35
vertex -3.62 1 -0.35
vertex -3.62 1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.62 1.32 -0.35
vertex -3.62 1 0
vertex -3.62 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.3 1 -0.35
vertex -3.3 1.32 -0.35
vertex -3.3 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.3 1 -0.35
vertex -3.3 1.32 0
vertex -3.3 1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.9 1 0
vertex -2.58 1 0
vertex -2.58 1.32 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.9 1 0
vertex -2.58 1.32 0
vertex -2.9 1.32 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.9 1.32 -0.35
vertex -2.58 1.32 -0.35
vertex -2.58 1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.9 1.32 -0.35
vertex -2.58 1 -0.35
vertex -2.9 1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.9 1 -0.35
vertex -2.58 1 -0.35
vertex -2.58 1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.9 1 -0.35
vertex -2.58 1 0
vertex -2.9 1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.58 1.32 -0.35
vertex -2.9 1.32 -0.35
vertex -2.9 1.32 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.58 1.32 -0.35
vertex -2.9 1.32 0
vertex -2.58 1.32 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.9 1.32 -0.35
vertex -2.9 1 -0.35
vertex -2.9 1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.9 1.32 -0.35
vertex -2.9 1 0
vertex -2.9 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.58 1 -0.35
vertex -2.58 1.32 -0.35
vertex -2.58 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.58 1 -0.35
vertex -2.58 1.32 0
vertex -2.58 1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.62 1.36 0
vertex -3.3 1.36 0
vertex -3.3 1.68 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.62 1.36 0
vertex -3.3 1.68 0
vertex -3.62 1.68 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.62 1.68 -0.35
vertex -3.3 1.68 -0.35
vertex -3.3 1.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.62 1.68 -0.35
vertex -3.3 1.36 -0.35
vertex -3.62 1.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.62 1.36 -0.35
vertex -3.3 1.36 -0.35
vertex -3.3 1.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.62 1.36 -0.35
vertex -3.3 1.36 0
vertex -3.62 1.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.3 1.68 -0.35
vertex -3.62 1.68 -0.35
vertex -3.62 1.68 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.3 1.68 -0.35
vertex -3.62 1.68 0
vertex -3.3 1.68 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.62 1.68 -0.35
vertex -3.62 1.36 -0.35
vertex -3.62 1.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.62 1.68 -0.35
vertex -3.62 1.36 0
vertex -3.62 1.68 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.3 1.36 -0.35
vertex -3.3 1.68 -0.35
vertex -3.3 1.68 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.3 1.36 -0.35
vertex -3.3 1.68 0
vertex -3.3 1.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.26 1.36 0
vertex -2.94 1.36 0
vertex -2.94 1.68 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.26 1.36 0
vertex -2.94 1.68 0
vertex -3.26 1.68 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.26 1.68 -0.35
vertex -2.94 1.68 -0.35
vertex -2.94 1.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.26 1.68 -0.35
vertex -2.94 1.36 -0.35
vertex -3.26 1.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.26 1.36 -0.35
vertex -2.94 1.36 -0.35
vertex -2.94 1.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.26 1.36 -0.35
vertex -2.94 1.36 0
vertex -3.26 1.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.94 1.68 -0.35
vertex -3.26 1.68 -0.35
vertex -3.26 1.68 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.94 1.68 -0.35
vertex -3.26 1.68 0
vertex -2.94 1.68 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.26 1.68 -0.35
vertex -3.26 1.36 -0.35
vertex -3.26 1.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.26 1.68 -0.35
vertex -3.26 1.36 0
vertex -3.26 1.68 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.94 1.36 -0.35
vertex -2.94 1.68 -0.35
vertex -2.94 1.68 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.94 1.36 -0.35
vertex -2.94 1.68 0
vertex -2.94 1.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.9 1.36 0
vertex -2.58 1.36 0
vertex -2.58 1.68 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.9 1.36 0
vertex -2.58 1.68 0
vertex -2.9 1.68 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.9 1.68 -0.35
vertex -2.58 1.68 -0.35
vertex -2.58 1.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.9 1.68 -0.35
vertex -2.58 1.36 -0.35
vertex -2.9 1.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.9 1.36 -0.35
vertex -2.58 1.36 -0.35
vertex -2.58 1.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.9 1.36 -0.35
vertex -2.58 1.36 0
vertex -2.9 1.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.58 1.68 -0.35
vertex -2.9 1.68 -0.35
vertex -2.9 1.68 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.58 1.68 -0.35
vertex -2.9 1.68 0
vertex -2.58 1.68 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.9 1.68 -0.35
vertex -2.9 1.36 -0.35
vertex -2.9 1.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.9 1.68 -0.35
vertex -2.9 1.36 0
vertex -2.9 1.68 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.58 1.36 -0.35
vertex -2.58 1.68 -0.35
vertex -2.58 1.68 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.58 1.36 -0.35
vertex -2.58 1.68 0
vertex -2.58 1.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.62 1.72 0
vertex -3.3 1.72 0
vertex -3.3 2.04 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.62 1.72 0
vertex -3.3 2.04 0
vertex -3.62 2.04 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.62 2.04 -0.35
vertex -3.3 2.04 -0.35
vertex -3.3 1.72 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.62 2.04 -0.35
vertex -3.3 1.72 -0.35
vertex -3.62 1.72 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.62 1.72 -0.35
vertex -3.3 1.72 -0.35
vertex -3.3 1.72 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.62 1.72 -0.35
vertex -3.3 1.72 0
vertex -3.62 1.72 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.3 2.04 -0.35
vertex -3.62 2.04 -0.35
vertex -3.62 2.04 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.3 2.04 -0.35
vertex -3.62 2.04 0
vertex -3.3 2.04 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.62 2.04 -0.35
vertex -3.62 1.72 -0.35
vertex -3.62 1.72 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.62 2.04 -0.35
vertex -3.62 1.72 0
vertex -3.62 2.04 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.3 1.72 -0.35
vertex -3.3 2.04 -0.35
vertex -3.3 2.04 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.3 1.72 -0.35
vertex -3.3 2.04 0
vertex -3.3 1.72 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.26 1.72 0
vertex -2.94 1.72 0
vertex -2.94 2.04 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.26 1.72 0
vertex -2.94 2.04 0
vertex -3.26 2.04 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.26 2.04 -0.35
vertex -2.94 2.04 -0.35
vertex -2.94 1.72 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.26 2.04 -0.35
vertex -2.94 1.72 -0.35
vertex -3.26 1.72 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.26 1.72 -0.35
vertex -2.94 1.72 -0.35
vertex -2.94 1.72 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.26 1.72 -0.35
vertex -2.94 1.72 0
vertex -3.26 1.72 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.94 2.04 -0.35
vertex -3.26 2.04 -0.35
vertex -3.26 2.04 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.94 2.04 -0.35
vertex -3.26 2.04 0
vertex -2.94 2.04 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.26 2.04 -0.35
vertex -3.26 1.72 -0.35
vertex -3.26 1.72 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.26 2.04 -0.35
vertex -3.26 1.72 0
vertex -3.26 2.04 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.94 1.72 -0.35
vertex -2.94 2.04 -0.35
vertex -2.94 2.04 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.94 1.72 -0.35
vertex -2.94 2.04 0
vertex -2.94 1.72 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.9 1.72 0
vertex -2.58 1.72 0
vertex -2.58 2.04 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.9 1.72 0
vertex -2.58 2.04 0
vertex -2.9 2.04 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.9 2.04 -0.35
vertex -2.58 2.04 -0.35
vertex -2.58 1.72 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.9 2.04 -0.35
vertex -2.58 1.72 -0.35
vertex -2.9 1.72 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.9 1.72 -0.35
vertex -2.58 1.72 -0.35
vertex -2.58 1.72 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.9 1.72 -0.35
vertex -2.58 1.72 0
vertex -2.9 1.72 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.58 2.04 -0.35
vertex -2.9 2.04 -0.35
vertex -2.9 2.04 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.58 2.04 -0.35
vertex -2.9 2.04 0
vertex -2.58 2.04 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.9 2.04 -0.35
vertex -2.9 1.72 -0.35
vertex -2.9 1.72 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.9 2.04 -0.35
vertex -2.9 1.72 0
vertex -2.9 2.04 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.58 1.72 -0.35
vertex -2.58 2.04 -0.35
vertex -2.58 2.04 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.58 1.72 -0.35
vertex -2.58 2.04 0
vertex -2.58 1.72 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.62 2.08 0
vertex -3.3 2.08 0
vertex -3.3 2.4 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.62 2.08 0
vertex -3.3 2.4 0
vertex -3.62 2.4 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.62 2.4 -0.35
vertex -3.3 2.4 -0.35
vertex -3.3 2.08 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.62 2.4 -0.35
vertex -3.3 2.08 -0.35
vertex -3.62 2.08 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.62 2.08 -0.35
vertex -3.3 2.08 -0.35
vertex -3.3 2.08 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.62 2.08 -0.35
vertex -3.3 2.08 0
vertex -3.62 2.08 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.3 2.4 -0.35
vertex -3.62 2.4 -0.35
vertex -3.62 2.4 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.3 2.4 -0.35
vertex -3.62 2.4 0
vertex -3.3 2.4 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.62 2.4 -0.35
vertex -3.62 2.08 -0.35
vertex -3.62 2.08 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.62 2.4 -0.35
vertex -3.62 2.08 0
vertex -3.62 2.4 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.3 2.08 -0.35
vertex -3.3 2.4 -0.35
vertex -3.3 2.4 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.3 2.08 -0.35
vertex -3.3 2.4 0
vertex -3.3 2.08 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.9 2.08 0
vertex -2.58 2.08 0
vertex -2.58 2.4 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.9 2.08 0
vertex -2.58 2.4 0
vertex -2.9 2.4 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.9 2.4 -0.35
vertex -2.58 2.4 -0.35
vertex -2.58 2.08 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.9 2.4 -0.35
vertex -2.58 2.08 -0.35
vertex -2.9 2.08 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.9 2.08 -0.35
vertex -2.58 2.08 -0.35
vertex -2.58 2.08 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.9 2.08 -0.35
vertex -2.58 2.08 0
vertex -2.9 2.08 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.58 2.4 -0.35
vertex -2.9 2.4 -0.35
vertex -2.9 2.4 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.58 2.4 -0.35
vertex -2.9 2.4 0
vertex -2.58 2.4 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.9 2.4 -0.35
vertex -2.9 2.08 -0.35
vertex -2.9 2.08 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.9 2.4 -0.35
vertex -2.9 2.08 0
vertex -2.9 2.4 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.58 2.08 -0.35
vertex -2.58 2.4 -0.35
vertex -2.58 2.4 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.58 2.08 -0.35
vertex -2.58 2.4 0
vertex -2.58 2.08 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.62 2.44 0
vertex -3.3 2.44 0
vertex -3.3 2.76 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.62 2.44 0
vertex -3.3 2.76 0
vertex -3.62 2.76 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.62 2.76 -0.35
vertex -3.3 2.76 -0.35
vertex -3.3 2.44 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.62 2.76 -0.35
vertex -3.3 2.44 -0.35
vertex -3.62 2.44 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.62 2.44 -0.35
vertex -3.3 2.44 -0.35
vertex -3.3 2.44 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.62 2.44 -0.35
vertex -3.3 2.44 0
vertex -3.62 2.44 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.3 2.76 -0.35
vertex -3.62 2.76 -0.35
vertex -3.62 2.76 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.3 2.76 -0.35
vertex -3.62 2.76 0
vertex -3.3 2.76 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.62 2.76 -0.35
vertex -3.62 2.44 -0.35
vertex -3.62 2.44 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.62 2.76 -0.35
vertex -3.62 2.44 0
vertex -3.62 2.76 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.3 2.44 -0.35
vertex -3.3 2.76 -0.35
vertex -3.3 2.76 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.3 2.44 -0.35
vertex -3.3 2.76 0
vertex -3.3 2.44 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.9 2.44 0
vertex -2.58 2.44 0
vertex -2.58 2.76 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.9 2.44 0
vertex -2.58 2.76 0
vertex -2.9 2.76 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.9 2.76 -0.35
vertex -2.58 2.76 -0.35
vertex -2.58 2.44 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.9 2.76 -0.35
vertex -2.58 2.44 -0.35
vertex -2.9 2.44 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.9 2.44 -0.35
vertex -2.58 2.44 -0.35
vertex -2.58 2.44 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.9 2.44 -0.35
vertex -2.58 2.44 0
vertex -2.9 2.44 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.58 2.76 -0.35
vertex -2.9 2.76 -0.35
vertex -2.9 2.76 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.58 2.76 -0.35
vertex -2.9 2.76 0
vertex -2.58 2.76 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.9 2.76 -0.35
vertex -2.9 2.44 -0.35
vertex -2.9 2.44 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.9 2.76 -0.35
vertex -2.9 2.44 0
vertex -2.9 2.76 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.58 2.44 -0.35
vertex -2.58 2.76 -0.35
vertex -2.58 2.76 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.58 2.44 -0.35
vertex -2.58 2.76 0
vertex -2.58 2.44 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.18 1 0
vertex -1.86 1 0
vertex -1.86 1.32 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.18 1 0
vertex -1.86 1.32 0
vertex -2.18 1.32 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.18 1.32 -0.35
vertex -1.86 1.32 -0.35
vertex -1.86 1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.18 1.32 -0.35
vertex -1.86 1 -0.35
vertex -2.18 1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.18 1 -0.35
vertex -1.86 1 -0.35
vertex -1.86 1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.18 1 -0.35
vertex -1.86 1 0
vertex -2.18 1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.86 1.32 -0.35
vertex -2.18 1.32 -0.35
vertex -2.18 1.32 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.86 1.32 -0.35
vertex -2.18 1.32 0
vertex -1.86 1.32 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.18 1.32 -0.35
vertex -2.18 1 -0.35
vertex -2.18 1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.18 1.32 -0.35
vertex -2.18 1 0
vertex -2.18 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.86 1 -0.35
vertex -1.86 1.32 -0.35
vertex -1.86 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.86 1 -0.35
vertex -1.86 1.32 0
vertex -1.86 1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.82 1 0
vertex -1.5 1 0
vertex -1.5 1.32 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.82 1 0
vertex -1.5 1.32 0
vertex -1.82 1.32 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.82 1.32 -0.35
vertex -1.5 1.32 -0.35
vertex -1.5 1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.82 1.32 -0.35
vertex -1.5 1 -0.35
vertex -1.82 1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.82 1 -0.35
vertex -1.5 1 -0.35
vertex -1.5 1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.82 1 -0.35
vertex -1.5 1 0
vertex -1.82 1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.5 1.32 -0.35
vertex -1.82 1.32 -0.35
vertex -1.82 1.32 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.5 1.32 -0.35
vertex -1.82 1.32 0
vertex -1.5 1.32 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.82 1.32 -0.35
vertex -1.82 1 -0.35
vertex -1.82 1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.82 1.32 -0.35
vertex -1.82 1 0
vertex -1.82 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.5 1 -0.35
vertex -1.5 1.32 -0.35
vertex -1.5 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.5 1 -0.35
vertex -1.5 1.32 0
vertex -1.5 1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.46 1 0
vertex -1.14 1 0
vertex -1.14 1.32 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.46 1 0
vertex -1.14 1.32 0
vertex -1.46 1.32 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.46 1.32 -0.35
vertex -1.14 1.32 -0.35
vertex -1.14 1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.46 1.32 -0.35
vertex -1.14 1 -0.35
vertex -1.46 1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.46 1 -0.35
vertex -1.14 1 -0.35
vertex -1.14 1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.46 1 -0.35
vertex -1.14 1 0
vertex -1.46 1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.14 1.32 -0.35
vertex -1.46 1.32 -0.35
vertex -1.46 1.32 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.14 1.32 -0.35
vertex -1.46 1.32 0
vertex -1.14 1.32 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.46 1.32 -0.35
vertex -1.46 1 -0.35
vertex -1.46 1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.46 1.32 -0.35
vertex -1.46 1 0
vertex -1.46 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.14 1 -0.35
vertex -1.14 1.32 -0.35
vertex -1.14 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.14 1 -0.35
vertex -1.14 1.32 0
vertex -1.14 1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.82 1.36 0
vertex -1.5 1.36 0
vertex -1.5 1.68 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.82 1.36 0
vertex -1.5 1.68 0
vertex -1.82 1.68 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.82 1.68 -0.35
vertex -1.5 1.68 -0.35
vertex -1.5 1.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.82 1.68 -0.35
vertex -1.5 1.36 -0.35
vertex -1.82 1.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.82 1.36 -0.35
vertex -1.5 1.36 -0.35
vertex -1.5 1.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.82 1.36 -0.35
vertex -1.5 1.36 0
vertex -1.82 1.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.5 1.68 -0.35
vertex -1.82 1.68 -0.35
vertex -1.82 1.68 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.5 1.68 -0.35
vertex -1.82 1.68 0
vertex -1.5 1.68 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.82 1.68 -0.35
vertex -1.82 1.36 -0.35
vertex -1.82 1.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.82 1.68 -0.35
vertex -1.82 1.36 0
vertex -1.82 1.68 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.5 1.36 -0.35
vertex -1.5 1.68 -0.35
vertex -1.5 1.68 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.5 1.36 -0.35
vertex -1.5 1.68 0
vertex -1.5 1.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.82 1.72 0
vertex -1.5 1.72 0
vertex -1.5 2.04 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.82 1.72 0
vertex -1.5 2.04 0
vertex -1.82 2.04 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.82 2.04 -0.35
vertex -1.5 2.04 -0.35
vertex -1.5 1.72 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.82 2.04 -0.35
vertex -1.5 1.72 -0.35
vertex -1.82 1.72 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.82 1.72 -0.35
vertex -1.5 1.72 -0.35
vertex -1.5 1.72 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.82 1.72 -0.35
vertex -1.5 1.72 0
vertex -1.82 1.72 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.5 2.04 -0.35
vertex -1.82 2.04 -0.35
vertex -1.82 2.04 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.5 2.04 -0.35
vertex -1.82 2.04 0
vertex -1.5 2.04 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.82 2.04 -0.35
vertex -1.82 1.72 -0.35
vertex -1.82 1.72 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.82 2.04 -0.35
vertex -1.82 1.72 0
vertex -1.82 2.04 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.5 1.72 -0.35
vertex -1.5 2.04 -0.35
vertex -1.5 2.04 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.5 1.72 -0.35
vertex -1.5 2.04 0
vertex -1.5 1.72 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.82 2.08 0
vertex -1.5 2.08 0
vertex -1.5 2.4 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.82 2.08 0
vertex -1.5 2.4 0
vertex -1.82 2.4 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.82 2.4 -0.35
vertex -1.5 2.4 -0.35
vertex -1.5 2.08 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.82 2.4 -0.35
vertex -1.5 2.08 -0.35
vertex -1.82 2.08 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.82 2.08 -0.35
vertex -1.5 2.08 -0.35
vertex -1.5 2.08 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.82 2.08 -0.35
vertex -1.5 2.08 0
vertex -1.82 2.08 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.5 2.4 -0.35
vertex -1.82 2.4 -0.35
vertex -1.82 2.4 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.5 2.4 -0.35
vertex -1.82 2.4 0
vertex -1.5 2.4 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.82 2.4 -0.35
vertex -1.82 2.08 -0.35
vertex -1.82 2.08 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.82 2.4 -0.35
vertex -1.82 2.08 0
vertex -1.82 2.4 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.5 2.08 -0.35
vertex -1.5 2.4 -0.35
vertex -1.5 2.4 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.5 2.08 -0.35
vertex -1.5 2.4 0
vertex -1.5 2.08 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.82 2.44 0
vertex -1.5 2.44 0
vertex -1.5 2.76 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.82 2.44 0
vertex -1.5 2.76 0
vertex -1.82 2.76 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.82 2.76 -0.35
vertex -1.5 2.76 -0.35
vertex -1.5 2.44 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.82 2.76 -0.35
vertex -1.5 2.44 -0.35
vertex -1.82 2.44 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.82 2.44 -0.35
vertex -1.5 2.44 -0.35
vertex -1.5 2.44 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.82 2.44 -0.35
vertex -1.5 2.44 0
vertex -1.82 2.44 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.5 2.76 -0.35
vertex -1.82 2.76 -0.35
vertex -1.82 2.76 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.5 2.76 -0.35
vertex -1.82 2.76 0
vertex -1.5 2.76 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.82 2.76 -0.35
vertex -1.82 2.44 -0.35
vertex -1.82 2.44 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.82 2.76 -0.35
vertex -1.82 2.44 0
vertex -1.82 2.76 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.5 2.44 -0.35
vertex -1.5 2.76 -0.35
vertex -1.5 2.76 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.5 2.44 -0.35
vertex -1.5 2.76 0
vertex -1.5 2.44 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.7 1 0
vertex 1.02 1 0
vertex 1.02 1.32 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.7 1 0
vertex 1.02 1.32 0
vertex 0.7 1.32 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.7 1.32 -0.35
vertex 1.02 1.32 -0.35
vertex 1.02 1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.7 1.32 -0.35
vertex 1.02 1 -0.35
vertex 0.7 1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.7 1 -0.35
vertex 1.02 1 -0.35
vertex 1.02 1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.7 1 -0.35
vertex 1.02 1 0
vertex 0.7 1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.02 1.32 -0.35
vertex 0.7 1.32 -0.35
vertex 0.7 1.32 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.02 1.32 -0.35
vertex 0.7 1.32 0
vertex 1.02 1.32 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.7 1.32 -0.35
vertex 0.7 1 -0.35
vertex 0.7 1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.7 1.32 -0.35
vertex 0.7 1 0
vertex 0.7 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.02 1 -0.35
vertex 1.02 1.32 -0.35
vertex 1.02 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.02 1 -0.35
vertex 1.02 1.32 0
vertex 1.02 1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.06 1 0
vertex 1.38 1 0
vertex 1.38 1.32 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.06 1 0
vertex 1.38 1.32 0
vertex 1.06 1.32 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.06 1.32 -0.35
vertex 1.38 1.32 -0.35
vertex 1.38 1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.06 1.32 -0.35
vertex 1.38 1 -0.35
vertex 1.06 1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.06 1 -0.35
vertex 1.38 1 -0.35
vertex 1.38 1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.06 1 -0.35
vertex 1.38 1 0
vertex 1.06 1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.38 1.32 -0.35
vertex 1.06 1.32 -0.35
vertex 1.06 1.32 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.38 1.32 -0.35
vertex 1.06 1.32 0
vertex 1.38 1.32 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.06 1.32 -0.35
vertex 1.06 1 -0.35
vertex 1.06 1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.06 1.32 -0.35
vertex 1.06 1 0
vertex 1.06 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.38 1 -0.35
vertex 1.38 1.32 -0.35
vertex 1.38 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.38 1 -0.35
vertex 1.38 1.32 0
vertex 1.38 1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.42 1 0
vertex 1.74 1 0
vertex 1.74 1.32 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.42 1 0
vertex 1.74 1.32 0
vertex 1.42 1.32 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.42 1.32 -0.35
vertex 1.74 1.32 -0.35
vertex 1.74 1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.42 1.32 -0.35
vertex 1.74 1 -0.35
vertex 1.42 1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.42 1 -0.35
vertex 1.74 1 -0.35
vertex 1.74 1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.42 1 -0.35
vertex 1.74 1 0
vertex 1.42 1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.74 1.32 -0.35
vertex 1.42 1.32 -0.35
vertex 1.42 1.32 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.74 1.32 -0.35
vertex 1.42 1.32 0
vertex 1.74 1.32 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.42 1.32 -0.35
vertex 1.42 1 -0.35
vertex 1.42 1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.42 1.32 -0.35
vertex 1.42 1 0
vertex 1.42 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.74 1 -0.35
vertex 1.74 1.32 -0.35
vertex 1.74 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.74 1 -0.35
vertex 1.74 1.32 0
vertex 1.74 1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.06 1.36 0
vertex 1.38 1.36 0
vertex 1.38 1.68 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.06 1.36 0
vertex 1.38 1.68 0
vertex 1.06 1.68 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.06 1.68 -0.35
vertex 1.38 1.68 -0.35
vertex 1.38 1.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.06 1.68 -0.35
vertex 1.38 1.36 -0.35
vertex 1.06 1.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.06 1.36 -0.35
vertex 1.38 1.36 -0.35
vertex 1.38 1.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.06 1.36 -0.35
vertex 1.38 1.36 0
vertex 1.06 1.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.38 1.68 -0.35
vertex 1.06 1.68 -0.35
vertex 1.06 1.68 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.38 1.68 -0.35
vertex 1.06 1.68 0
vertex 1.38 1.68 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.06 1.68 -0.35
vertex 1.06 1.36 -0.35
vertex 1.06 1.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.06 1.68 -0.35
vertex 1.06 1.36 0
vertex 1.06 1.68 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.38 1.36 -0.35
vertex 1.38 1.68 -0.35
vertex 1.38 1.68 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.38 1.36 -0.35
vertex 1.38 1.68 0
vertex 1.38 1.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.06 1.72 0
vertex 1.38 1.72 0
vertex 1.38 2.04 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.06 1.72 0
vertex 1.38 2.04 0
vertex 1.06 2.04 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.06 2.04 -0.35
vertex 1.38 2.04 -0.35
vertex 1.38 1.72 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.06 2.04 -0.35
vertex 1.38 1.72 -0.35
vertex 1.06 1.72 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.06 1.72 -0.35
vertex 1.38 1.72 -0.35
vertex 1.38 1.72 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.06 1.72 -0.35
vertex 1.38 1.72 0
vertex 1.06 1.72 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.38 2.04 -0.35
vertex 1.06 2.04 -0.35
vertex 1.06 2.04 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.38 2.04 -0.35
vertex 1.06 2.04 0
vertex 1.38 2.04 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.06 2.04 -0.35
vertex 1.06 1.72 -0.35
vertex 1.06 1.72 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.06 2.04 -0.35
vertex 1.06 1.72 0
vertex 1.06 2.04 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.38 1.72 -0.35
vertex 1.38 2.04 -0.35
vertex 1.38 2.04 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.38 1.72 -0.35
vertex 1.38 2.04 0
vertex 1.38 1.72 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.06 2.08 0
vertex 1.38 2.08 0
vertex 1.38 2.4 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.06 2.08 0
vertex 1.38 2.4 0
vertex 1.06 2.4 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.06 2.4 -0.35
vertex 1.38 2.4 -0.35
vertex 1.38 2.08 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.06 2.4 -0.35
vertex 1.38 2.08 -0.35
vertex 1.06 2.08 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.06 2.08 -0.35
vertex 1.38 2.08 -0.35
vertex 1.38 2.08 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.06 2.08 -0.35
vertex 1.38 2.08 0
vertex 1.06 2.08 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.38 2.4 -0.35
vertex 1.06 2.4 -0.35
vertex 1.06 2.4 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.38 2.4 -0.35
vertex 1.06 2.4 0
vertex 1.38 2.4 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.06 2.4 -0.35
vertex 1.06 2.08 -0.35
vertex 1.06 2.08 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.06 2.4 -0.35
vertex 1.06 2.08 0
vertex 1.06 2.4 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.38 2.08 -0.35
vertex 1.38 2.4 -0.35
vertex 1.38 2.4 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.38 2.08 -0.35
vertex 1.38 2.4 0
vertex 1.38 2.08 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.06 2.44 0
vertex 1.38 2.44 0
vertex 1.38 2.76 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.06 2.44 0
vertex 1.38 2.76 0
vertex 1.06 2.76 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.06 2.76 -0.35
vertex 1.38 2.76 -0.35
vertex 1.38 2.44 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.06 2.76 -0.35
vertex 1.38 2.44 -0.35
vertex 1.06 2.44 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.06 2.44 -0.35
vertex 1.38 2.44 -0.35
vertex 1.38 2.44 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.06 2.44 -0.35
vertex 1.38 2.44 0
vertex 1.06 2.44 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.38 2.76 -0.35
vertex 1.06 2.76 -0.35
vertex 1.06 2.76 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.38 2.76 -0.35
vertex 1.06 2.76 0
vertex 1.38 2.76 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.06 2.76 -0.35
vertex 1.06 2.44 -0.35
vertex 1.06 2.44 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.06 2.76 -0.35
vertex 1.06 2.44 0
vertex 1.06 2.76 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.38 2.44 -0.35
vertex 1.38 2.76 -0.35
vertex 1.38 2.76 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.38 2.44 -0.35
vertex 1.38 2.76 0
vertex 1.38 2.44 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.14 1 0
vertex 2.46 1 0
vertex 2.46 1.32 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.14 1 0
vertex 2.46 1.32 0
vertex 2.14 1.32 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.14 1.32 -0.35
vertex 2.46 1.32 -0.35
vertex 2.46 1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.14 1.32 -0.35
vertex 2.46 1 -0.35
vertex 2.14 1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.14 1 -0.35
vertex 2.46 1 -0.35
vertex 2.46 1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.14 1 -0.35
vertex 2.46 1 0
vertex 2.14 1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.46 1.32 -0.35
vertex 2.14 1.32 -0.35
vertex 2.14 1.32 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.46 1.32 -0.35
vertex 2.14 1.32 0
vertex 2.46 1.32 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.14 1.32 -0.35
vertex 2.14 1 -0.35
vertex 2.14 1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.14 1.32 -0.35
vertex 2.14 1 0
vertex 2.14 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.46 1 -0.35
vertex 2.46 1.32 -0.35
vertex 2.46 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.46 1 -0.35
vertex 2.46 1.32 0
vertex 2.46 1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.86 1 0
vertex 3.18 1 0
vertex 3.18 1.32 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.86 1 0
vertex 3.18 1.32 0
vertex 2.86 1.32 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.86 1.32 -0.35
vertex 3.18 1.32 -0.35
vertex 3.18 1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.86 1.32 -0.35
vertex 3.18 1 -0.35
vertex 2.86 1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.86 1 -0.35
vertex 3.18 1 -0.35
vertex 3.18 1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.86 1 -0.35
vertex 3.18 1 0
vertex 2.86 1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.18 1.32 -0.35
vertex 2.86 1.32 -0.35
vertex 2.86 1.32 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.18 1.32 -0.35
vertex 2.86 1.32 0
vertex 3.18 1.32 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.86 1.32 -0.35
vertex 2.86 1 -0.35
vertex 2.86 1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.86 1.32 -0.35
vertex 2.86 1 0
vertex 2.86 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.18 1 -0.35
vertex 3.18 1.32 -0.35
vertex 3.18 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.18 1 -0.35
vertex 3.18 1.32 0
vertex 3.18 1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.14 1.36 0
vertex 2.46 1.36 0
vertex 2.46 1.68 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.14 1.36 0
vertex 2.46 1.68 0
vertex 2.14 1.68 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.14 1.68 -0.35
vertex 2.46 1.68 -0.35
vertex 2.46 1.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.14 1.68 -0.35
vertex 2.46 1.36 -0.35
vertex 2.14 1.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.14 1.36 -0.35
vertex 2.46 1.36 -0.35
vertex 2.46 1.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.14 1.36 -0.35
vertex 2.46 1.36 0
vertex 2.14 1.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.46 1.68 -0.35
vertex 2.14 1.68 -0.35
vertex 2.14 1.68 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.46 1.68 -0.35
vertex 2.14 1.68 0
vertex 2.46 1.68 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.14 1.68 -0.35
vertex 2.14 1.36 -0.35
vertex 2.14 1.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.14 1.68 -0.35
vertex 2.14 1.36 0
vertex 2.14 1.68 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.46 1.36 -0.35
vertex 2.46 1.68 -0.35
vertex 2.46 1.68 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.46 1.36 -0.35
vertex 2.46 1.68 0
vertex 2.46 1.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.86 1.36 0
vertex 3.18 1.36 0
vertex 3.18 1.68 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.86 1.36 0
vertex 3.18 1.68 0
vertex 2.86 1.68 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.86 1.68 -0.35
vertex 3.18 1.68 -0.35
vertex 3.18 1.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.86 1.68 -0.35
vertex 3.18 1.36 -0.35
vertex 2.86 1.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.86 1.36 -0.35
vertex 3.18 1.36 -0.35
vertex 3.18 1.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.86 1.36 -0.35
vertex 3.18 1.36 0
vertex 2.86 1.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.18 1.68 -0.35
vertex 2.86 1.68 -0.35
vertex 2.86 1.68 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.18 1.68 -0.35
vertex 2.86 1.68 0
vertex 3.18 1.68 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.86 1.68 -0.35
vertex 2.86 1.36 -0.35
vertex 2.86 1.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.86 1.68 -0.35
vertex 2.86 1.36 0
vertex 2.86 1.68 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.18 1.36 -0.35
vertex 3.18 1.68 -0.35
vertex 3.18 1.68 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.18 1.36 -0.35
vertex 3.18 1.68 0
vertex 3.18 1.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.14 1.72 0
vertex 2.46 1.72 0
vertex 2.46 2.04 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.14 1.72 0
vertex 2.46 2.04 0
vertex 2.14 2.04 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.14 2.04 -0.35
vertex 2.46 2.04 -0.35
vertex 2.46 1.72 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.14 2.04 -0.35
vertex 2.46 1.72 -0.35
vertex 2.14 1.72 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.14 1.72 -0.35
vertex 2.46 1.72 -0.35
vertex 2.46 1.72 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.14 1.72 -0.35
vertex 2.46 1.72 0
vertex 2.14 1.72 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.46 2.04 -0.35
vertex 2.14 2.04 -0.35
vertex 2.14 2.04 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.46 2.04 -0.35
vertex 2.14 2.04 0
vertex 2.46 2.04 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.14 2.04 -0.35
vertex 2.14 1.72 -0.35
vertex 2.14 1.72 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.14 2.04 -0.35
vertex 2.14 1.72 0
vertex 2.14 2.04 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.46 1.72 -0.35
vertex 2.46 2.04 -0.35
vertex 2.46 2.04 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.46 1.72 -0.35
vertex 2.46 2.04 0
vertex 2.46 1.72 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.86 1.72 0
vertex 3.18 1.72 0
vertex 3.18 2.04 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.86 1.72 0
vertex 3.18 2.04 0
vertex 2.86 2.04 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.86 2.04 -0.35
vertex 3.18 2.04 -0.35
vertex 3.18 1.72 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.86 2.04 -0.35
vertex 3.18 1.72 -0.35
vertex 2.86 1.72 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.86 1.72 -0.35
vertex 3.18 1.72 -0.35
vertex 3.18 1.72 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.86 1.72 -0.35
vertex 3.18 1.72 0
vertex 2.86 1.72 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.18 2.04 -0.35
vertex 2.86 2.04 -0.35
vertex 2.86 2.04 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.18 2.04 -0.35
vertex 2.86 2.04 0
vertex 3.18 2.04 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.86 2.04 -0.35
vertex 2.86 1.72 -0.35
vertex 2.86 1.72 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.86 2.04 -0.35
vertex 2.86 1.72 0
vertex 2.86 2.04 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.18 1.72 -0.35
vertex 3.18 2.04 -0.35
vertex 3.18 2.04 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.18 1.72 -0.35
vertex 3.18 2.04 0
vertex 3.18 1.72 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.14 2.08 0
vertex 2.46 2.08 0
vertex 2.46 2.4 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.14 2.08 0
vertex 2.46 2.4 0
vertex 2.14 2.4 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.14 2.4 -0.35
vertex 2.46 2.4 -0.35
vertex 2.46 2.08 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.14 2.4 -0.35
vertex 2.46 2.08 -0.35
vertex 2.14 2.08 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.14 2.08 -0.35
vertex 2.46 2.08 -0.35
vertex 2.46 2.08 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.14 2.08 -0.35
vertex 2.46 2.08 0
vertex 2.14 2.08 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.46 2.4 -0.35
vertex 2.14 2.4 -0.35
vertex 2.14 2.4 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.46 2.4 -0.35
vertex 2.14 2.4 0
vertex 2.46 2.4 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.14 2.4 -0.35
vertex 2.14 2.08 -0.35
vertex 2.14 2.08 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.14 2.4 -0.35
vertex 2.14 2.08 0
vertex 2.14 2.4 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.46 2.08 -0.35
vertex 2.46 2.4 -0.35
vertex 2.46 2.4 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.46 2.08 -0.35
vertex 2.46 2.4 0
vertex 2.46 2.08 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.86 2.08 0
vertex 3.18 2.08 0
vertex 3.18 2.4 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.86 2.08 0
vertex 3.18 2.4 0
vertex 2.86 2.4 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.86 2.4 -0.35
vertex 3.18 2.4 -0.35
vertex 3.18 2.08 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.86 2.4 -0.35
vertex 3.18 2.08 -0.35
vertex 2.86 2.08 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.86 2.08 -0.35
vertex 3.18 2.08 -0.35
vertex 3.18 2.08 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.86 2.08 -0.35
vertex 3.18 2.08 0
vertex 2.86 2.08 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.18 2.4 -0.35
vertex 2.86 2.4 -0.35
vertex 2.86 2.4 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.18 2.4 -0.35
vertex 2.86 2.4 0
vertex 3.18 2.4 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.86 2.4 -0.35
vertex 2.86 2.08 -0.35
vertex 2.86 2.08 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.86 2.4 -0.35
vertex 2.86 2.08 0
vertex 2.86 2.4 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.18 2.08 -0.35
vertex 3.18 2.4 -0.35
vertex 3.18 2.4 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.18 2.08 -0.35
vertex 3.18 2.4 0
vertex 3.18 2.08 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.14 2.44 0
vertex 2.46 2.44 0
vertex 2.46 2.76 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.14 2.44 0
vertex 2.46 2.76 0
vertex 2.14 2.76 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.14 2.76 -0.35
vertex 2.46 2.76 -0.35
vertex 2.46 2.44 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.14 2.76 -0.35
vertex 2.46 2.44 -0.35
vertex 2.14 2.44 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.14 2.44 -0.35
vertex 2.46 2.44 -0.35
vertex 2.46 2.44 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.14 2.44 -0.35
vertex 2.46 2.44 0
vertex 2.14 2.44 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.46 2.76 -0.35
vertex 2.14 2.76 -0.35
vertex 2.14 2.76 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.46 2.76 -0.35
vertex 2.14 2.76 0
vertex 2.46 2.76 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.14 2.76 -0.35
vertex 2.14 2.44 -0.35
vertex 2.14 2.44 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.14 2.76 -0.35
vertex 2.14 2.44 0
vertex 2.14 2.76 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.46 2.44 -0.35
vertex 2.46 2.76 -0.35
vertex 2.46 2.76 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.46 2.44 -0.35
vertex 2.46 2.76 0
vertex 2.46 2.44 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.5 2.44 0
vertex 2.82 2.44 0
vertex 2.82 2.76 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.5 2.44 0
vertex 2.82 2.76 0
vertex 2.5 2.76 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.5 2.76 -0.35
vertex 2.82 2.76 -0.35
vertex 2.82 2.44 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.5 2.76 -0.35
vertex 2.82 2.44 -0.35
vertex 2.5 2.44 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.5 2.44 -0.35
vertex 2.82 2.44 -0.35
vertex 2.82 2.44 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.5 2.44 -0.35
vertex 2.82 2.44 0
vertex 2.5 2.44 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.82 2.76 -0.35
vertex 2.5 2.76 -0.35
vertex 2.5 2.76 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.82 2.76 -0.35
vertex 2.5 2.76 0
vertex 2.82 2.76 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.5 2.76 -0.35
vertex 2.5 2.44 -0.35
vertex 2.5 2.44 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.5 2.76 -0.35
vertex 2.5 2.44 0
vertex 2.5 2.76 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.82 2.44 -0.35
vertex 2.82 2.76 -0.35
vertex 2.82 2.76 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.82 2.44 -0.35
vertex 2.82 2.76 0
vertex 2.82 2.44 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.86 2.44 0
vertex 3.18 2.44 0
vertex 3.18 2.76 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.86 2.44 0
vertex 3.18 2.76 0
vertex 2.86 2.76 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.86 2.76 -0.35
vertex 3.18 2.76 -0.35
vertex 3.18 2.44 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.86 2.76 -0.35
vertex 3.18 2.44 -0.35
vertex 2.86 2.44 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.86 2.44 -0.35
vertex 3.18 2.44 -0.35
vertex 3.18 2.44 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.86 2.44 -0.35
vertex 3.18 2.44 0
vertex 2.86 2.44 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.18 2.76 -0.35
vertex 2.86 2.76 -0.35
vertex 2.86 2.76 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.18 2.76 -0.35
vertex 2.86 2.76 0
vertex 3.18 2.76 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.86 2.76 -0.35
vertex 2.86 2.44 -0.35
vertex 2.86 2.44 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.86 2.76 -0.35
vertex 2.86 2.44 0
vertex 2.86 2.76 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.18 2.44 -0.35
vertex 3.18 2.76 -0.35
vertex 3.18 2.76 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.18 2.44 -0.35
vertex 3.18 2.76 0
vertex 3.18 2.44 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.58 1 0
vertex 3.9 1 0
vertex 3.9 1.32 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.58 1 0
vertex 3.9 1.32 0
vertex 3.58 1.32 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.58 1.32 -0.35
vertex 3.9 1.32 -0.35
vertex 3.9 1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.58 1.32 -0.35
vertex 3.9 1 -0.35
vertex 3.58 1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.58 1 -0.35
vertex 3.9 1 -0.35
vertex 3.9 1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.58 1 -0.35
vertex 3.9 1 0
vertex 3.58 1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.9 1.32 -0.35
vertex 3.58 1.32 -0.35
vertex 3.58 1.32 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.9 1.32 -0.35
vertex 3.58 1.32 0
vertex 3.9 1.32 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3.58 1.32 -0.35
vertex 3.58 1 -0.35
vertex 3.58 1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3.58 1.32 -0.35
vertex 3.58 1 0
vertex 3.58 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.9 1 -0.35
vertex 3.9 1.32 -0.35
vertex 3.9 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.9 1 -0.35
vertex 3.9 1.32 0
vertex 3.9 1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.94 1 0
vertex 4.26 1 0
vertex 4.26 1.32 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.94 1 0
vertex 4.26 1.32 0
vertex 3.94 1.32 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.94 1.32 -0.35
vertex 4.26 1.32 -0.35
vertex 4.26 1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.94 1.32 -0.35
vertex 4.26 1 -0.35
vertex 3.94 1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.94 1 -0.35
vertex 4.26 1 -0.35
vertex 4.26 1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.94 1 -0.35
vertex 4.26 1 0
vertex 3.94 1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4.26 1.32 -0.35
vertex 3.94 1.32 -0.35
vertex 3.94 1.32 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4.26 1.32 -0.35
vertex 3.94 1.32 0
vertex 4.26 1.32 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3.94 1.32 -0.35
vertex 3.94 1 -0.35
vertex 3.94 1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3.94 1.32 -0.35
vertex 3.94 1 0
vertex 3.94 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 4.26 1 -0.35
vertex 4.26 1.32 -0.35
vertex 4.26 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 4.26 1 -0.35
vertex 4.26 1.32 0
vertex 4.26 1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.58 1.36 0
vertex 3.9 1.36 0
vertex 3.9 1.68 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.58 1.36 0
vertex 3.9 1.68 0
vertex 3.58 1.68 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.58 1.68 -0.35
vertex 3.9 1.68 -0.35
vertex 3.9 1.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.58 1.68 -0.35
vertex 3.9 1.36 -0.35
vertex 3.58 1.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.58 1.36 -0.35
vertex 3.9 1.36 -0.35
vertex 3.9 1.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.58 1.36 -0.35
vertex 3.9 1.36 0
vertex 3.58 1.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.9 1.68 -0.35
vertex 3.58 1.68 -0.35
vertex 3.58 1.68 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.9 1.68 -0.35
vertex 3.58 1.68 0
vertex 3.9 1.68 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3.58 1.68 -0.35
vertex 3.58 1.36 -0.35
vertex 3.58 1.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3.58 1.68 -0.35
vertex 3.58 1.36 0
vertex 3.58 1.68 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.9 1.36 -0.35
vertex 3.9 1.68 -0.35
vertex 3.9 1.68 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.9 1.36 -0.35
vertex 3.9 1.68 0
vertex 3.9 1.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.3 1.36 0
vertex 4.62 1.36 0
vertex 4.62 1.68 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.3 1.36 0
vertex 4.62 1.68 0
vertex 4.3 1.68 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.3 1.68 -0.35
vertex 4.62 1.68 -0.35
vertex 4.62 1.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.3 1.68 -0.35
vertex 4.62 1.36 -0.35
vertex 4.3 1.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4.3 1.36 -0.35
vertex 4.62 1.36 -0.35
vertex 4.62 1.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4.3 1.36 -0.35
vertex 4.62 1.36 0
vertex 4.3 1.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4.62 1.68 -0.35
vertex 4.3 1.68 -0.35
vertex 4.3 1.68 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4.62 1.68 -0.35
vertex 4.3 1.68 0
vertex 4.62 1.68 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4.3 1.68 -0.35
vertex 4.3 1.36 -0.35
vertex 4.3 1.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4.3 1.68 -0.35
vertex 4.3 1.36 0
vertex 4.3 1.68 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 4.62 1.36 -0.35
vertex 4.62 1.68 -0.35
vertex 4.62 1.68 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 4.62 1.36 -0.35
vertex 4.62 1.68 0
vertex 4.62 1.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.58 1.72 0
vertex 3.9 1.72 0
vertex 3.9 2.04 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.58 1.72 0
vertex 3.9 2.04 0
vertex 3.58 2.04 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.58 2.04 -0.35
vertex 3.9 2.04 -0.35
vertex 3.9 1.72 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.58 2.04 -0.35
vertex 3.9 1.72 -0.35
vertex 3.58 1.72 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.58 1.72 -0.35
vertex 3.9 1.72 -0.35
vertex 3.9 1.72 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.58 1.72 -0.35
vertex 3.9 1.72 0
vertex 3.58 1.72 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.9 2.04 -0.35
vertex 3.58 2.04 -0.35
vertex 3.58 2.04 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.9 2.04 -0.35
vertex 3.58 2.04 0
vertex 3.9 2.04 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3.58 2.04 -0.35
vertex 3.58 1.72 -0.35
vertex 3.58 1.72 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3.58 2.04 -0.35
vertex 3.58 1.72 0
vertex 3.58 2.04 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.9 1.72 -0.35
vertex 3.9 2.04 -0.35
vertex 3.9 2.04 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.9 1.72 -0.35
vertex 3.9 2.04 0
vertex 3.9 1.72 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.94 1.72 0
vertex 4.26 1.72 0
vertex 4.26 2.04 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.94 1.72 0
vertex 4.26 2.04 0
vertex 3.94 2.04 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.94 2.04 -0.35
vertex 4.26 2.04 -0.35
vertex 4.26 1.72 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.94 2.04 -0.35
vertex 4.26 1.72 -0.35
vertex 3.94 1.72 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.94 1.72 -0.35
vertex 4.26 1.72 -0.35
vertex 4.26 1.72 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.94 1.72 -0.35
vertex 4.26 1.72 0
vertex 3.94 1.72 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4.26 2.04 -0.35
vertex 3.94 2.04 -0.35
vertex 3.94 2.04 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4.26 2.04 -0.35
vertex 3.94 2.04 0
vertex 4.26 2.04 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3.94 2.04 -0.35
vertex 3.94 1.72 -0.35
vertex 3.94 1.72 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3.94 2.04 -0.35
vertex 3.94 1.72 0
vertex 3.94 2.04 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 4.26 1.72 -0.35
vertex 4.26 2.04 -0.35
vertex 4.26 2.04 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 4.26 1.72 -0.35
vertex 4.26 2.04 0
vertex 4.26 1.72 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.58 2.08 0
vertex 3.9 2.08 0
vertex 3.9 2.4 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.58 2.08 0
vertex 3.9 2.4 0
vertex 3.58 2.4 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.58 2.4 -0.35
vertex 3.9 2.4 -0.35
vertex 3.9 2.08 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.58 2.4 -0.35
vertex 3.9 2.08 -0.35
vertex 3.58 2.08 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.58 2.08 -0.35
vertex 3.9 2.08 -0.35
vertex 3.9 2.08 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.58 2.08 -0.35
vertex 3.9 2.08 0
vertex 3.58 2.08 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.9 2.4 -0.35
vertex 3.58 2.4 -0.35
vertex 3.58 2.4 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.9 2.4 -0.35
vertex 3.58 2.4 0
vertex 3.9 2.4 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3.58 2.4 -0.35
vertex 3.58 2.08 -0.35
vertex 3.58 2.08 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3.58 2.4 -0.35
vertex 3.58 2.08 0
vertex 3.58 2.4 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.9 2.08 -0.35
vertex 3.9 2.4 -0.35
vertex 3.9 2.4 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.9 2.08 -0.35
vertex 3.9 2.4 0
vertex 3.9 2.08 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.3 2.08 0
vertex 4.62 2.08 0
vertex 4.62 2.4 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.3 2.08 0
vertex 4.62 2.4 0
vertex 4.3 2.4 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.3 2.4 -0.35
vertex 4.62 2.4 -0.35
vertex 4.62 2.08 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.3 2.4 -0.35
vertex 4.62 2.08 -0.35
vertex 4.3 2.08 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4.3 2.08 -0.35
vertex 4.62 2.08 -0.35
vertex 4.62 2.08 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4.3 2.08 -0.35
vertex 4.62 2.08 0
vertex 4.3 2.08 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4.62 2.4 -0.35
vertex 4.3 2.4 -0.35
vertex 4.3 2.4 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4.62 2.4 -0.35
vertex 4.3 2.4 0
vertex 4.62 2.4 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4.3 2.4 -0.35
vertex 4.3 2.08 -0.35
vertex 4.3 2.08 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4.3 2.4 -0.35
vertex 4.3 2.08 0
vertex 4.3 2.4 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 4.62 2.08 -0.35
vertex 4.62 2.4 -0.35
vertex 4.62 2.4 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 4.62 2.08 -0.35
vertex 4.62 2.4 0
vertex 4.62 2.08 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.58 2.44 0
vertex 3.9 2.44 0
vertex 3.9 2.76 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.58 2.44 0
vertex 3.9 2.76 0
vertex 3.58 2.76 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.58 2.76 -0.35
vertex 3.9 2.76 -0.35
vertex 3.9 2.44 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.58 2.76 -0.35
vertex 3.9 2.44 -0.35
vertex 3.58 2.44 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.58 2.44 -0.35
vertex 3.9 2.44 -0.35
vertex 3.9 2.44 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.58 2.44 -0.35
vertex 3.9 2.44 0
vertex 3.58 2.44 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.9 2.76 -0.35
vertex 3.58 2.76 -0.35
vertex 3.58 2.76 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.9 2.76 -0.35
vertex 3.58 2.76 0
vertex 3.9 2.76 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3.58 2.76 -0.35
vertex 3.58 2.44 -0.35
vertex 3.58 2.44 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3.58 2.76 -0.35
vertex 3.58 2.44 0
vertex 3.58 2.76 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.9 2.44 -0.35
vertex 3.9 2.76 -0.35
vertex 3.9 2.76 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.9 2.44 -0.35
vertex 3.9 2.76 0
vertex 3.9 2.44 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.3 2.44 0
vertex 4.62 2.44 0
vertex 4.62 2.76 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.3 2.44 0
vertex 4.62 2.76 0
vertex 4.3 2.76 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.3 2.76 -0.35
vertex 4.62 2.76 -0.35
vertex 4.62 2.44 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.3 2.76 -0.35
vertex 4.62 2.44 -0.35
vertex 4.3 2.44 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4.3 2.44 -0.35
vertex 4.62 2.44 -0.35
vertex 4.62 2.44 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4.3 2.44 -0.35
vertex 4.62 2.44 0
vertex 4.3 2.44 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4.62 2.76 -0.35
vertex 4.3 2.76 -0.35
vertex 4.3 2.76 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4.62 2.76 -0.35
vertex 4.3 2.76 0
vertex 4.62 2.76 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4.3 2.76 -0.35
vertex 4.3 2.44 -0.35
vertex 4.3 2.44 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4.3 2.76 -0.35
vertex 4.3 2.44 0
vertex 4.3 2.76 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 4.62 2.44 -0.35
vertex 4.62 2.76 -0.35
vertex 4.62 2.76 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 4.62 2.44 -0.35
vertex 4.62 2.76 0
vertex 4.62 2.44 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.02 1 0
vertex 5.34 1 0
vertex 5.34 1.32 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.02 1 0
vertex 5.34 1.32 0
vertex 5.02 1.32 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.02 1.32 -0.35
vertex 5.34 1.32 -0.35
vertex 5.34 1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.02 1.32 -0.35
vertex 5.34 1 -0.35
vertex 5.02 1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.02 1 -0.35
vertex 5.34 1 -0.35
vertex 5.34 1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.02 1 -0.35
vertex 5.34 1 0
vertex 5.02 1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.34 1.32 -0.35
vertex 5.02 1.32 -0.35
vertex 5.02 1.32 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.34 1.32 -0.35
vertex 5.02 1.32 0
vertex 5.34 1.32 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.02 1.32 -0.35
vertex 5.02 1 -0.35
vertex 5.02 1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.02 1.32 -0.35
vertex 5.02 1 0
vertex 5.02 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5.34 1 -0.35
vertex 5.34 1.32 -0.35
vertex 5.34 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5.34 1 -0.35
vertex 5.34 1.32 0
vertex 5.34 1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.74 1 0
vertex 6.06 1 0
vertex 6.06 1.32 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.74 1 0
vertex 6.06 1.32 0
vertex 5.74 1.32 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.74 1.32 -0.35
vertex 6.06 1.32 -0.35
vertex 6.06 1 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.74 1.32 -0.35
vertex 6.06 1 -0.35
vertex 5.74 1 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.74 1 -0.35
vertex 6.06 1 -0.35
vertex 6.06 1 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.74 1 -0.35
vertex 6.06 1 0
vertex 5.74 1 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6.06 1.32 -0.35
vertex 5.74 1.32 -0.35
vertex 5.74 1.32 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6.06 1.32 -0.35
vertex 5.74 1.32 0
vertex 6.06 1.32 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.74 1.32 -0.35
vertex 5.74 1 -0.35
vertex 5.74 1 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.74 1.32 -0.35
vertex 5.74 1 0
vertex 5.74 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 6.06 1 -0.35
vertex 6.06 1.32 -0.35
vertex 6.06 1.32 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 6.06 1 -0.35
vertex 6.06 1.32 0
vertex 6.06 1 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.02 1.36 0
vertex 5.34 1.36 0
vertex 5.34 1.68 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.02 1.36 0
vertex 5.34 1.68 0
vertex 5.02 1.68 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.02 1.68 -0.35
vertex 5.34 1.68 -0.35
vertex 5.34 1.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.02 1.68 -0.35
vertex 5.34 1.36 -0.35
vertex 5.02 1.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.02 1.36 -0.35
vertex 5.34 1.36 -0.35
vertex 5.34 1.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.02 1.36 -0.35
vertex 5.34 1.36 0
vertex 5.02 1.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.34 1.68 -0.35
vertex 5.02 1.68 -0.35
vertex 5.02 1.68 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.34 1.68 -0.35
vertex 5.02 1.68 0
vertex 5.34 1.68 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.02 1.68 -0.35
vertex 5.02 1.36 -0.35
vertex 5.02 1.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.02 1.68 -0.35
vertex 5.02 1.36 0
vertex 5.02 1.68 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5.34 1.36 -0.35
vertex 5.34 1.68 -0.35
vertex 5.34 1.68 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5.34 1.36 -0.35
vertex 5.34 1.68 0
vertex 5.34 1.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.38 1.36 0
vertex 5.7 1.36 0
vertex 5.7 1.68 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.38 1.36 0
vertex 5.7 1.68 0
vertex 5.38 1.68 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.38 1.68 -0.35
vertex 5.7 1.68 -0.35
vertex 5.7 1.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.38 1.68 -0.35
vertex 5.7 1.36 -0.35
vertex 5.38 1.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.38 1.36 -0.35
vertex 5.7 1.36 -0.35
vertex 5.7 1.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.38 1.36 -0.35
vertex 5.7 1.36 0
vertex 5.38 1.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.7 1.68 -0.35
vertex 5.38 1.68 -0.35
vertex 5.38 1.68 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.7 1.68 -0.35
vertex 5.38 1.68 0
vertex 5.7 1.68 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.38 1.68 -0.35
vertex 5.38 1.36 -0.35
vertex 5.38 1.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.38 1.68 -0.35
vertex 5.38 1.36 0
vertex 5.38 1.68 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5.7 1.36 -0.35
vertex 5.7 1.68 -0.35
vertex 5.7 1.68 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5.7 1.36 -0.35
vertex 5.7 1.68 0
vertex 5.7 1.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.74 1.36 0
vertex 6.06 1.36 0
vertex 6.06 1.68 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.74 1.36 0
vertex 6.06 1.68 0
vertex 5.74 1.68 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.74 1.68 -0.35
vertex 6.06 1.68 -0.35
vertex 6.06 1.36 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.74 1.68 -0.35
vertex 6.06 1.36 -0.35
vertex 5.74 1.36 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.74 1.36 -0.35
vertex 6.06 1.36 -0.35
vertex 6.06 1.36 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.74 1.36 -0.35
vertex 6.06 1.36 0
vertex 5.74 1.36 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6.06 1.68 -0.35
vertex 5.74 1.68 -0.35
vertex 5.74 1.68 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6.06 1.68 -0.35
vertex 5.74 1.68 0
vertex 6.06 1.68 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.74 1.68 -0.35
vertex 5.74 1.36 -0.35
vertex 5.74 1.36 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.74 1.68 -0.35
vertex 5.74 1.36 0
vertex 5.74 1.68 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 6.06 1.36 -0.35
vertex 6.06 1.68 -0.35
vertex 6.06 1.68 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 6.06 1.36 -0.35
vertex 6.06 1.68 0
vertex 6.06 1.36 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.02 1.72 0
vertex 5.34 1.72 0
vertex 5.34 2.04 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.02 1.72 0
vertex 5.34 2.04 0
vertex 5.02 2.04 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.02 2.04 -0.35
vertex 5.34 2.04 -0.35
vertex 5.34 1.72 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.02 2.04 -0.35
vertex 5.34 1.72 -0.35
vertex 5.02 1.72 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.02 1.72 -0.35
vertex 5.34 1.72 -0.35
vertex 5.34 1.72 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.02 1.72 -0.35
vertex 5.34 1.72 0
vertex 5.02 1.72 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.34 2.04 -0.35
vertex 5.02 2.04 -0.35
vertex 5.02 2.04 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.34 2.04 -0.35
vertex 5.02 2.04 0
vertex 5.34 2.04 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.02 2.04 -0.35
vertex 5.02 1.72 -0.35
vertex 5.02 1.72 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.02 2.04 -0.35
vertex 5.02 1.72 0
vertex 5.02 2.04 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5.34 1.72 -0.35
vertex 5.34 2.04 -0.35
vertex 5.34 2.04 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5.34 1.72 -0.35
vertex 5.34 2.04 0
vertex 5.34 1.72 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.38 1.72 0
vertex 5.7 1.72 0
vertex 5.7 2.04 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.38 1.72 0
vertex 5.7 2.04 0
vertex 5.38 2.04 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.38 2.04 -0.35
vertex 5.7 2.04 -0.35
vertex 5.7 1.72 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.38 2.04 -0.35
vertex 5.7 1.72 -0.35
vertex 5.38 1.72 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.38 1.72 -0.35
vertex 5.7 1.72 -0.35
vertex 5.7 1.72 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.38 1.72 -0.35
vertex 5.7 1.72 0
vertex 5.38 1.72 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.7 2.04 -0.35
vertex 5.38 2.04 -0.35
vertex 5.38 2.04 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.7 2.04 -0.35
vertex 5.38 2.04 0
vertex 5.7 2.04 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.38 2.04 -0.35
vertex 5.38 1.72 -0.35
vertex 5.38 1.72 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.38 2.04 -0.35
vertex 5.38 1.72 0
vertex 5.38 2.04 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5.7 1.72 -0.35
vertex 5.7 2.04 -0.35
vertex 5.7 2.04 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5.7 1.72 -0.35
vertex 5.7 2.04 0
vertex 5.7 1.72 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.74 1.72 0
vertex 6.06 1.72 0
vertex 6.06 2.04 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.74 1.72 0
vertex 6.06 2.04 0
vertex 5.74 2.04 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.74 2.04 -0.35
vertex 6.06 2.04 -0.35
vertex 6.06 1.72 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.74 2.04 -0.35
vertex 6.06 1.72 -0.35
vertex 5.74 1.72 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.74 1.72 -0.35
vertex 6.06 1.72 -0.35
vertex 6.06 1.72 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.74 1.72 -0.35
vertex 6.06 1.72 0
vertex 5.74 1.72 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6.06 2.04 -0.35
vertex 5.74 2.04 -0.35
vertex 5.74 2.04 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6.06 2.04 -0.35
vertex 5.74 2.04 0
vertex 6.06 2.04 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.74 2.04 -0.35
vertex 5.74 1.72 -0.35
vertex 5.74 1.72 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.74 2.04 -0.35
vertex 5.74 1.72 0
vertex 5.74 2.04 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 6.06 1.72 -0.35
vertex 6.06 2.04 -0.35
vertex 6.06 2.04 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 6.06 1.72 -0.35
vertex 6.06 2.04 0
vertex 6.06 1.72 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.02 2.08 0
vertex 5.34 2.08 0
vertex 5.34 2.4 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.02 2.08 0
vertex 5.34 2.4 0
vertex 5.02 2.4 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.02 2.4 -0.35
vertex 5.34 2.4 -0.35
vertex 5.34 2.08 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.02 2.4 -0.35
vertex 5.34 2.08 -0.35
vertex 5.02 2.08 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.02 2.08 -0.35
vertex 5.34 2.08 -0.35
vertex 5.34 2.08 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.02 2.08 -0.35
vertex 5.34 2.08 0
vertex 5.02 2.08 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.34 2.4 -0.35
vertex 5.02 2.4 -0.35
vertex 5.02 2.4 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.34 2.4 -0.35
vertex 5.02 2.4 0
vertex 5.34 2.4 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.02 2.4 -0.35
vertex 5.02 2.08 -0.35
vertex 5.02 2.08 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.02 2.4 -0.35
vertex 5.02 2.08 0
vertex 5.02 2.4 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5.34 2.08 -0.35
vertex 5.34 2.4 -0.35
vertex 5.34 2.4 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5.34 2.08 -0.35
vertex 5.34 2.4 0
vertex 5.34 2.08 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.74 2.08 0
vertex 6.06 2.08 0
vertex 6.06 2.4 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.74 2.08 0
vertex 6.06 2.4 0
vertex 5.74 2.4 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.74 2.4 -0.35
vertex 6.06 2.4 -0.35
vertex 6.06 2.08 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.74 2.4 -0.35
vertex 6.06 2.08 -0.35
vertex 5.74 2.08 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.74 2.08 -0.35
vertex 6.06 2.08 -0.35
vertex 6.06 2.08 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.74 2.08 -0.35
vertex 6.06 2.08 0
vertex 5.74 2.08 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6.06 2.4 -0.35
vertex 5.74 2.4 -0.35
vertex 5.74 2.4 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6.06 2.4 -0.35
vertex 5.74 2.4 0
vertex 6.06 2.4 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.74 2.4 -0.35
vertex 5.74 2.08 -0.35
vertex 5.74 2.08 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.74 2.4 -0.35
vertex 5.74 2.08 0
vertex 5.74 2.4 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 6.06 2.08 -0.35
vertex 6.06 2.4 -0.35
vertex 6.06 2.4 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 6.06 2.08 -0.35
vertex 6.06 2.4 0
vertex 6.06 2.08 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.02 2.44 0
vertex 5.34 2.44 0
vertex 5.34 2.76 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.02 2.44 0
vertex 5.34 2.76 0
vertex 5.02 2.76 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.02 2.76 -0.35
vertex 5.34 2.76 -0.35
vertex 5.34 2.44 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.02 2.76 -0.35
vertex 5.34 2.44 -0.35
vertex 5.02 2.44 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.02 2.44 -0.35
vertex 5.34 2.44 -0.35
vertex 5.34 2.44 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.02 2.44 -0.35
vertex 5.34 2.44 0
vertex 5.02 2.44 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.34 2.76 -0.35
vertex 5.02 2.76 -0.35
vertex 5.02 2.76 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.34 2.76 -0.35
vertex 5.02 2.76 0
vertex 5.34 2.76 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.02 2.76 -0.35
vertex 5.02 2.44 -0.35
vertex 5.02 2.44 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.02 2.76 -0.35
vertex 5.02 2.44 0
vertex 5.02 2.76 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5.34 2.44 -0.35
vertex 5.34 2.76 -0.35
vertex 5.34 2.76 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5.34 2.44 -0.35
vertex 5.34 2.76 0
vertex 5.34 2.44 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.74 2.44 0
vertex 6.06 2.44 0
vertex 6.06 2.76 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.74 2.44 0
vertex 6.06 2.76 0
vertex 5.74 2.76 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.74 2.76 -0.35
vertex 6.06 2.76 -0.35
vertex 6.06 2.44 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.74 2.76 -0.35
vertex 6.06 2.44 -0.35
vertex 5.74 2.44 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.74 2.44 -0.35
vertex 6.06 2.44 -0.35
vertex 6.06 2.44 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.74 2.44 -0.35
vertex 6.06 2.44 0
vertex 5.74 2.44 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6.06 2.76 -0.35
vertex 5.74 2.76 -0.35
vertex 5.74 2.76 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6.06 2.76 -0.35
vertex 5.74 2.76 0
vertex 6.06 2.76 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.74 2.76 -0.35
vertex 5.74 2.44 -0.35
vertex 5.74 2.44 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5.74 2.76 -0.35
vertex 5.74 2.44 0
vertex 5.74 2.76 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 6.06 2.44 -0.35
vertex 6.06 2.76 -0.35
vertex 6.06 2.76 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 6.06 2.44 -0.35
vertex 6.06 2.76 0
vertex 6.06 2.44 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.14 -2.2 0
vertex -3.82 -2.2 0
vertex -3.82 -1.88 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.14 -2.2 0
vertex -3.82 -1.88 0
vertex -4.14 -1.88 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.14 -1.88 -0.35
vertex -3.82 -1.88 -0.35
vertex -3.82 -2.2 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.14 -1.88 -0.35
vertex -3.82 -2.2 -0.35
vertex -4.14 -2.2 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.14 -2.2 -0.35
vertex -3.82 -2.2 -0.35
vertex -3.82 -2.2 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.14 -2.2 -0.35
vertex -3.82 -2.2 0
vertex -4.14 -2.2 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.82 -1.88 -0.35
vertex -4.14 -1.88 -0.35
vertex -4.14 -1.88 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.82 -1.88 -0.35
vertex -4.14 -1.88 0
vertex -3.82 -1.88 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.14 -1.88 -0.35
vertex -4.14 -2.2 -0.35
vertex -4.14 -2.2 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.14 -1.88 -0.35
vertex -4.14 -2.2 0
vertex -4.14 -1.88 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.82 -2.2 -0.35
vertex -3.82 -1.88 -0.35
vertex -3.82 -1.88 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.82 -2.2 -0.35
vertex -3.82 -1.88 0
vertex -3.82 -2.2 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.5 -1.84 0
vertex -4.18 -1.84 0
vertex -4.18 -1.52 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.5 -1.84 0
vertex -4.18 -1.52 0
vertex -4.5 -1.52 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.5 -1.52 -0.35
vertex -4.18 -1.52 -0.35
vertex -4.18 -1.84 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.5 -1.52 -0.35
vertex -4.18 -1.84 -0.35
vertex -4.5 -1.84 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.5 -1.84 -0.35
vertex -4.18 -1.84 -0.35
vertex -4.18 -1.84 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.5 -1.84 -0.35
vertex -4.18 -1.84 0
vertex -4.5 -1.84 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.18 -1.52 -0.35
vertex -4.5 -1.52 -0.35
vertex -4.5 -1.52 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.18 -1.52 -0.35
vertex -4.5 -1.52 0
vertex -4.18 -1.52 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.5 -1.52 -0.35
vertex -4.5 -1.84 -0.35
vertex -4.5 -1.84 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.5 -1.52 -0.35
vertex -4.5 -1.84 0
vertex -4.5 -1.52 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.18 -1.84 -0.35
vertex -4.18 -1.52 -0.35
vertex -4.18 -1.52 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.18 -1.84 -0.35
vertex -4.18 -1.52 0
vertex -4.18 -1.84 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.78 -1.84 0
vertex -3.46 -1.84 0
vertex -3.46 -1.52 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.78 -1.84 0
vertex -3.46 -1.52 0
vertex -3.78 -1.52 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.78 -1.52 -0.35
vertex -3.46 -1.52 -0.35
vertex -3.46 -1.84 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.78 -1.52 -0.35
vertex -3.46 -1.84 -0.35
vertex -3.78 -1.84 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.78 -1.84 -0.35
vertex -3.46 -1.84 -0.35
vertex -3.46 -1.84 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.78 -1.84 -0.35
vertex -3.46 -1.84 0
vertex -3.78 -1.84 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.46 -1.52 -0.35
vertex -3.78 -1.52 -0.35
vertex -3.78 -1.52 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.46 -1.52 -0.35
vertex -3.78 -1.52 0
vertex -3.46 -1.52 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.78 -1.52 -0.35
vertex -3.78 -1.84 -0.35
vertex -3.78 -1.84 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.78 -1.52 -0.35
vertex -3.78 -1.84 0
vertex -3.78 -1.52 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.46 -1.84 -0.35
vertex -3.46 -1.52 -0.35
vertex -3.46 -1.52 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.46 -1.84 -0.35
vertex -3.46 -1.52 0
vertex -3.46 -1.84 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.5 -1.48 0
vertex -4.18 -1.48 0
vertex -4.18 -1.16 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.5 -1.48 0
vertex -4.18 -1.16 0
vertex -4.5 -1.16 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.5 -1.16 -0.35
vertex -4.18 -1.16 -0.35
vertex -4.18 -1.48 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.5 -1.16 -0.35
vertex -4.18 -1.48 -0.35
vertex -4.5 -1.48 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.5 -1.48 -0.35
vertex -4.18 -1.48 -0.35
vertex -4.18 -1.48 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.5 -1.48 -0.35
vertex -4.18 -1.48 0
vertex -4.5 -1.48 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.18 -1.16 -0.35
vertex -4.5 -1.16 -0.35
vertex -4.5 -1.16 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.18 -1.16 -0.35
vertex -4.5 -1.16 0
vertex -4.18 -1.16 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.5 -1.16 -0.35
vertex -4.5 -1.48 -0.35
vertex -4.5 -1.48 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.5 -1.16 -0.35
vertex -4.5 -1.48 0
vertex -4.5 -1.16 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.18 -1.48 -0.35
vertex -4.18 -1.16 -0.35
vertex -4.18 -1.16 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.18 -1.48 -0.35
vertex -4.18 -1.16 0
vertex -4.18 -1.48 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.14 -1.48 0
vertex -3.82 -1.48 0
vertex -3.82 -1.16 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.14 -1.48 0
vertex -3.82 -1.16 0
vertex -4.14 -1.16 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.14 -1.16 -0.35
vertex -3.82 -1.16 -0.35
vertex -3.82 -1.48 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.14 -1.16 -0.35
vertex -3.82 -1.48 -0.35
vertex -4.14 -1.48 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.14 -1.48 -0.35
vertex -3.82 -1.48 -0.35
vertex -3.82 -1.48 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.14 -1.48 -0.35
vertex -3.82 -1.48 0
vertex -4.14 -1.48 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.82 -1.16 -0.35
vertex -4.14 -1.16 -0.35
vertex -4.14 -1.16 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.82 -1.16 -0.35
vertex -4.14 -1.16 0
vertex -3.82 -1.16 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.14 -1.16 -0.35
vertex -4.14 -1.48 -0.35
vertex -4.14 -1.48 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.14 -1.16 -0.35
vertex -4.14 -1.48 0
vertex -4.14 -1.16 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.82 -1.48 -0.35
vertex -3.82 -1.16 -0.35
vertex -3.82 -1.16 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.82 -1.48 -0.35
vertex -3.82 -1.16 0
vertex -3.82 -1.48 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.78 -1.48 0
vertex -3.46 -1.48 0
vertex -3.46 -1.16 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.78 -1.48 0
vertex -3.46 -1.16 0
vertex -3.78 -1.16 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.78 -1.16 -0.35
vertex -3.46 -1.16 -0.35
vertex -3.46 -1.48 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.78 -1.16 -0.35
vertex -3.46 -1.48 -0.35
vertex -3.78 -1.48 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.78 -1.48 -0.35
vertex -3.46 -1.48 -0.35
vertex -3.46 -1.48 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.78 -1.48 -0.35
vertex -3.46 -1.48 0
vertex -3.78 -1.48 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.46 -1.16 -0.35
vertex -3.78 -1.16 -0.35
vertex -3.78 -1.16 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.46 -1.16 -0.35
vertex -3.78 -1.16 0
vertex -3.46 -1.16 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.78 -1.16 -0.35
vertex -3.78 -1.48 -0.35
vertex -3.78 -1.48 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.78 -1.16 -0.35
vertex -3.78 -1.48 0
vertex -3.78 -1.16 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.46 -1.48 -0.35
vertex -3.46 -1.16 -0.35
vertex -3.46 -1.16 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.46 -1.48 -0.35
vertex -3.46 -1.16 0
vertex -3.46 -1.48 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.5 -1.12 0
vertex -4.18 -1.12 0
vertex -4.18 -0.8 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.5 -1.12 0
vertex -4.18 -0.8 0
vertex -4.5 -0.8 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.5 -0.8 -0.35
vertex -4.18 -0.8 -0.35
vertex -4.18 -1.12 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.5 -0.8 -0.35
vertex -4.18 -1.12 -0.35
vertex -4.5 -1.12 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.5 -1.12 -0.35
vertex -4.18 -1.12 -0.35
vertex -4.18 -1.12 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.5 -1.12 -0.35
vertex -4.18 -1.12 0
vertex -4.5 -1.12 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.18 -0.8 -0.35
vertex -4.5 -0.8 -0.35
vertex -4.5 -0.8 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.18 -0.8 -0.35
vertex -4.5 -0.8 0
vertex -4.18 -0.8 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.5 -0.8 -0.35
vertex -4.5 -1.12 -0.35
vertex -4.5 -1.12 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.5 -0.8 -0.35
vertex -4.5 -1.12 0
vertex -4.5 -0.8 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.18 -1.12 -0.35
vertex -4.18 -0.8 -0.35
vertex -4.18 -0.8 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.18 -1.12 -0.35
vertex -4.18 -0.8 0
vertex -4.18 -1.12 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.78 -1.12 0
vertex -3.46 -1.12 0
vertex -3.46 -0.8 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.78 -1.12 0
vertex -3.46 -0.8 0
vertex -3.78 -0.8 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.78 -0.8 -0.35
vertex -3.46 -0.8 -0.35
vertex -3.46 -1.12 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.78 -0.8 -0.35
vertex -3.46 -1.12 -0.35
vertex -3.78 -1.12 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.78 -1.12 -0.35
vertex -3.46 -1.12 -0.35
vertex -3.46 -1.12 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.78 -1.12 -0.35
vertex -3.46 -1.12 0
vertex -3.78 -1.12 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.46 -0.8 -0.35
vertex -3.78 -0.8 -0.35
vertex -3.78 -0.8 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.46 -0.8 -0.35
vertex -3.78 -0.8 0
vertex -3.46 -0.8 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.78 -0.8 -0.35
vertex -3.78 -1.12 -0.35
vertex -3.78 -1.12 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.78 -0.8 -0.35
vertex -3.78 -1.12 0
vertex -3.78 -0.8 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.46 -1.12 -0.35
vertex -3.46 -0.8 -0.35
vertex -3.46 -0.8 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.46 -1.12 -0.35
vertex -3.46 -0.8 0
vertex -3.46 -1.12 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.5 -0.76 0
vertex -4.18 -0.76 0
vertex -4.18 -0.44 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.5 -0.76 0
vertex -4.18 -0.44 0
vertex -4.5 -0.44 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.5 -0.44 -0.35
vertex -4.18 -0.44 -0.35
vertex -4.18 -0.76 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.5 -0.44 -0.35
vertex -4.18 -0.76 -0.35
vertex -4.5 -0.76 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.5 -0.76 -0.35
vertex -4.18 -0.76 -0.35
vertex -4.18 -0.76 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.5 -0.76 -0.35
vertex -4.18 -0.76 0
vertex -4.5 -0.76 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.18 -0.44 -0.35
vertex -4.5 -0.44 -0.35
vertex -4.5 -0.44 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.18 -0.44 -0.35
vertex -4.5 -0.44 0
vertex -4.18 -0.44 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.5 -0.44 -0.35
vertex -4.5 -0.76 -0.35
vertex -4.5 -0.76 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.5 -0.44 -0.35
vertex -4.5 -0.76 0
vertex -4.5 -0.44 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.18 -0.76 -0.35
vertex -4.18 -0.44 -0.35
vertex -4.18 -0.44 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -4.18 -0.76 -0.35
vertex -4.18 -0.44 0
vertex -4.18 -0.76 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.78 -0.76 0
vertex -3.46 -0.76 0
vertex -3.46 -0.44 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.78 -0.76 0
vertex -3.46 -0.44 0
vertex -3.78 -0.44 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.78 -0.44 -0.35
vertex -3.46 -0.44 -0.35
vertex -3.46 -0.76 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.78 -0.44 -0.35
vertex -3.46 -0.76 -0.35
vertex -3.78 -0.76 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.78 -0.76 -0.35
vertex -3.46 -0.76 -0.35
vertex -3.46 -0.76 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.78 -0.76 -0.35
vertex -3.46 -0.76 0
vertex -3.78 -0.76 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.46 -0.44 -0.35
vertex -3.78 -0.44 -0.35
vertex -3.78 -0.44 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.46 -0.44 -0.35
vertex -3.78 -0.44 0
vertex -3.46 -0.44 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.78 -0.44 -0.35
vertex -3.78 -0.76 -0.35
vertex -3.78 -0.76 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.78 -0.44 -0.35
vertex -3.78 -0.76 0
vertex -3.78 -0.44 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.46 -0.76 -0.35
vertex -3.46 -0.44 -0.35
vertex -3.46 -0.44 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -3.46 -0.76 -0.35
vertex -3.46 -0.44 0
vertex -3.46 -0.76 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.06 -2.2 0
vertex -2.74 -2.2 0
vertex -2.74 -1.88 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.06 -2.2 0
vertex -2.74 -1.88 0
vertex -3.06 -1.88 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.06 -1.88 -0.35
vertex -2.74 -1.88 -0.35
vertex -2.74 -2.2 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.06 -1.88 -0.35
vertex -2.74 -2.2 -0.35
vertex -3.06 -2.2 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.06 -2.2 -0.35
vertex -2.74 -2.2 -0.35
vertex -2.74 -2.2 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.06 -2.2 -0.35
vertex -2.74 -2.2 0
vertex -3.06 -2.2 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.74 -1.88 -0.35
vertex -3.06 -1.88 -0.35
vertex -3.06 -1.88 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.74 -1.88 -0.35
vertex -3.06 -1.88 0
vertex -2.74 -1.88 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.06 -1.88 -0.35
vertex -3.06 -2.2 -0.35
vertex -3.06 -2.2 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.06 -1.88 -0.35
vertex -3.06 -2.2 0
vertex -3.06 -1.88 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.74 -2.2 -0.35
vertex -2.74 -1.88 -0.35
vertex -2.74 -1.88 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.74 -2.2 -0.35
vertex -2.74 -1.88 0
vertex -2.74 -2.2 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.7 -2.2 0
vertex -2.38 -2.2 0
vertex -2.38 -1.88 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.7 -2.2 0
vertex -2.38 -1.88 0
vertex -2.7 -1.88 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.7 -1.88 -0.35
vertex -2.38 -1.88 -0.35
vertex -2.38 -2.2 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.7 -1.88 -0.35
vertex -2.38 -2.2 -0.35
vertex -2.7 -2.2 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.7 -2.2 -0.35
vertex -2.38 -2.2 -0.35
vertex -2.38 -2.2 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.7 -2.2 -0.35
vertex -2.38 -2.2 0
vertex -2.7 -2.2 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.38 -1.88 -0.35
vertex -2.7 -1.88 -0.35
vertex -2.7 -1.88 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.38 -1.88 -0.35
vertex -2.7 -1.88 0
vertex -2.38 -1.88 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.7 -1.88 -0.35
vertex -2.7 -2.2 -0.35
vertex -2.7 -2.2 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.7 -1.88 -0.35
vertex -2.7 -2.2 0
vertex -2.7 -1.88 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.38 -2.2 -0.35
vertex -2.38 -1.88 -0.35
vertex -2.38 -1.88 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.38 -2.2 -0.35
vertex -2.38 -1.88 0
vertex -2.38 -2.2 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.06 -1.84 0
vertex -2.74 -1.84 0
vertex -2.74 -1.52 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.06 -1.84 0
vertex -2.74 -1.52 0
vertex -3.06 -1.52 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.06 -1.52 -0.35
vertex -2.74 -1.52 -0.35
vertex -2.74 -1.84 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.06 -1.52 -0.35
vertex -2.74 -1.84 -0.35
vertex -3.06 -1.84 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.06 -1.84 -0.35
vertex -2.74 -1.84 -0.35
vertex -2.74 -1.84 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.06 -1.84 -0.35
vertex -2.74 -1.84 0
vertex -3.06 -1.84 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.74 -1.52 -0.35
vertex -3.06 -1.52 -0.35
vertex -3.06 -1.52 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.74 -1.52 -0.35
vertex -3.06 -1.52 0
vertex -2.74 -1.52 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.06 -1.52 -0.35
vertex -3.06 -1.84 -0.35
vertex -3.06 -1.84 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.06 -1.52 -0.35
vertex -3.06 -1.84 0
vertex -3.06 -1.52 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.74 -1.84 -0.35
vertex -2.74 -1.52 -0.35
vertex -2.74 -1.52 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.74 -1.84 -0.35
vertex -2.74 -1.52 0
vertex -2.74 -1.84 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.34 -1.84 0
vertex -2.02 -1.84 0
vertex -2.02 -1.52 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.34 -1.84 0
vertex -2.02 -1.52 0
vertex -2.34 -1.52 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.34 -1.52 -0.35
vertex -2.02 -1.52 -0.35
vertex -2.02 -1.84 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.34 -1.52 -0.35
vertex -2.02 -1.84 -0.35
vertex -2.34 -1.84 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.34 -1.84 -0.35
vertex -2.02 -1.84 -0.35
vertex -2.02 -1.84 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.34 -1.84 -0.35
vertex -2.02 -1.84 0
vertex -2.34 -1.84 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.02 -1.52 -0.35
vertex -2.34 -1.52 -0.35
vertex -2.34 -1.52 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.02 -1.52 -0.35
vertex -2.34 -1.52 0
vertex -2.02 -1.52 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.34 -1.52 -0.35
vertex -2.34 -1.84 -0.35
vertex -2.34 -1.84 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.34 -1.52 -0.35
vertex -2.34 -1.84 0
vertex -2.34 -1.52 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.02 -1.84 -0.35
vertex -2.02 -1.52 -0.35
vertex -2.02 -1.52 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.02 -1.84 -0.35
vertex -2.02 -1.52 0
vertex -2.02 -1.84 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.06 -1.48 0
vertex -2.74 -1.48 0
vertex -2.74 -1.16 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.06 -1.48 0
vertex -2.74 -1.16 0
vertex -3.06 -1.16 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.06 -1.16 -0.35
vertex -2.74 -1.16 -0.35
vertex -2.74 -1.48 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.06 -1.16 -0.35
vertex -2.74 -1.48 -0.35
vertex -3.06 -1.48 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.06 -1.48 -0.35
vertex -2.74 -1.48 -0.35
vertex -2.74 -1.48 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.06 -1.48 -0.35
vertex -2.74 -1.48 0
vertex -3.06 -1.48 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.74 -1.16 -0.35
vertex -3.06 -1.16 -0.35
vertex -3.06 -1.16 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.74 -1.16 -0.35
vertex -3.06 -1.16 0
vertex -2.74 -1.16 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.06 -1.16 -0.35
vertex -3.06 -1.48 -0.35
vertex -3.06 -1.48 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.06 -1.16 -0.35
vertex -3.06 -1.48 0
vertex -3.06 -1.16 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.74 -1.48 -0.35
vertex -2.74 -1.16 -0.35
vertex -2.74 -1.16 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.74 -1.48 -0.35
vertex -2.74 -1.16 0
vertex -2.74 -1.48 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.7 -1.48 0
vertex -2.38 -1.48 0
vertex -2.38 -1.16 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.7 -1.48 0
vertex -2.38 -1.16 0
vertex -2.7 -1.16 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.7 -1.16 -0.35
vertex -2.38 -1.16 -0.35
vertex -2.38 -1.48 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.7 -1.16 -0.35
vertex -2.38 -1.48 -0.35
vertex -2.7 -1.48 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.7 -1.48 -0.35
vertex -2.38 -1.48 -0.35
vertex -2.38 -1.48 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.7 -1.48 -0.35
vertex -2.38 -1.48 0
vertex -2.7 -1.48 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.38 -1.16 -0.35
vertex -2.7 -1.16 -0.35
vertex -2.7 -1.16 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.38 -1.16 -0.35
vertex -2.7 -1.16 0
vertex -2.38 -1.16 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.7 -1.16 -0.35
vertex -2.7 -1.48 -0.35
vertex -2.7 -1.48 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.7 -1.16 -0.35
vertex -2.7 -1.48 0
vertex -2.7 -1.16 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.38 -1.48 -0.35
vertex -2.38 -1.16 -0.35
vertex -2.38 -1.16 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.38 -1.48 -0.35
vertex -2.38 -1.16 0
vertex -2.38 -1.48 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.06 -1.12 0
vertex -2.74 -1.12 0
vertex -2.74 -0.8 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.06 -1.12 0
vertex -2.74 -0.8 0
vertex -3.06 -0.8 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.06 -0.8 -0.35
vertex -2.74 -0.8 -0.35
vertex -2.74 -1.12 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.06 -0.8 -0.35
vertex -2.74 -1.12 -0.35
vertex -3.06 -1.12 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.06 -1.12 -0.35
vertex -2.74 -1.12 -0.35
vertex -2.74 -1.12 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.06 -1.12 -0.35
vertex -2.74 -1.12 0
vertex -3.06 -1.12 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.74 -0.8 -0.35
vertex -3.06 -0.8 -0.35
vertex -3.06 -0.8 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.74 -0.8 -0.35
vertex -3.06 -0.8 0
vertex -2.74 -0.8 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.06 -0.8 -0.35
vertex -3.06 -1.12 -0.35
vertex -3.06 -1.12 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.06 -0.8 -0.35
vertex -3.06 -1.12 0
vertex -3.06 -0.8 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.74 -1.12 -0.35
vertex -2.74 -0.8 -0.35
vertex -2.74 -0.8 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.74 -1.12 -0.35
vertex -2.74 -0.8 0
vertex -2.74 -1.12 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.34 -1.12 0
vertex -2.02 -1.12 0
vertex -2.02 -0.8 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.34 -1.12 0
vertex -2.02 -0.8 0
vertex -2.34 -0.8 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.34 -0.8 -0.35
vertex -2.02 -0.8 -0.35
vertex -2.02 -1.12 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.34 -0.8 -0.35
vertex -2.02 -1.12 -0.35
vertex -2.34 -1.12 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.34 -1.12 -0.35
vertex -2.02 -1.12 -0.35
vertex -2.02 -1.12 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.34 -1.12 -0.35
vertex -2.02 -1.12 0
vertex -2.34 -1.12 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.02 -0.8 -0.35
vertex -2.34 -0.8 -0.35
vertex -2.34 -0.8 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.02 -0.8 -0.35
vertex -2.34 -0.8 0
vertex -2.02 -0.8 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.34 -0.8 -0.35
vertex -2.34 -1.12 -0.35
vertex -2.34 -1.12 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.34 -0.8 -0.35
vertex -2.34 -1.12 0
vertex -2.34 -0.8 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.02 -1.12 -0.35
vertex -2.02 -0.8 -0.35
vertex -2.02 -0.8 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.02 -1.12 -0.35
vertex -2.02 -0.8 0
vertex -2.02 -1.12 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.06 -0.76 0
vertex -2.74 -0.76 0
vertex -2.74 -0.44 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.06 -0.76 0
vertex -2.74 -0.44 0
vertex -3.06 -0.44 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.06 -0.44 -0.35
vertex -2.74 -0.44 -0.35
vertex -2.74 -0.76 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.06 -0.44 -0.35
vertex -2.74 -0.76 -0.35
vertex -3.06 -0.76 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.06 -0.76 -0.35
vertex -2.74 -0.76 -0.35
vertex -2.74 -0.76 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.06 -0.76 -0.35
vertex -2.74 -0.76 0
vertex -3.06 -0.76 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.74 -0.44 -0.35
vertex -3.06 -0.44 -0.35
vertex -3.06 -0.44 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.74 -0.44 -0.35
vertex -3.06 -0.44 0
vertex -2.74 -0.44 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.06 -0.44 -0.35
vertex -3.06 -0.76 -0.35
vertex -3.06 -0.76 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.06 -0.44 -0.35
vertex -3.06 -0.76 0
vertex -3.06 -0.44 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.74 -0.76 -0.35
vertex -2.74 -0.44 -0.35
vertex -2.74 -0.44 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.74 -0.76 -0.35
vertex -2.74 -0.44 0
vertex -2.74 -0.76 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.34 -0.76 0
vertex -2.02 -0.76 0
vertex -2.02 -0.44 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.34 -0.76 0
vertex -2.02 -0.44 0
vertex -2.34 -0.44 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.34 -0.44 -0.35
vertex -2.02 -0.44 -0.35
vertex -2.02 -0.76 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.34 -0.44 -0.35
vertex -2.02 -0.76 -0.35
vertex -2.34 -0.76 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.34 -0.76 -0.35
vertex -2.02 -0.76 -0.35
vertex -2.02 -0.76 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.34 -0.76 -0.35
vertex -2.02 -0.76 0
vertex -2.34 -0.76 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.02 -0.44 -0.35
vertex -2.34 -0.44 -0.35
vertex -2.34 -0.44 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.02 -0.44 -0.35
vertex -2.34 -0.44 0
vertex -2.02 -0.44 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.34 -0.44 -0.35
vertex -2.34 -0.76 -0.35
vertex -2.34 -0.76 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.34 -0.44 -0.35
vertex -2.34 -0.76 0
vertex -2.34 -0.44 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.02 -0.76 -0.35
vertex -2.02 -0.44 -0.35
vertex -2.02 -0.44 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.02 -0.76 -0.35
vertex -2.02 -0.44 0
vertex -2.02 -0.76 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.62 -2.2 0
vertex -1.3 -2.2 0
vertex -1.3 -1.88 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.62 -2.2 0
vertex -1.3 -1.88 0
vertex -1.62 -1.88 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.62 -1.88 -0.35
vertex -1.3 -1.88 -0.35
vertex -1.3 -2.2 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.62 -1.88 -0.35
vertex -1.3 -2.2 -0.35
vertex -1.62 -2.2 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.62 -2.2 -0.35
vertex -1.3 -2.2 -0.35
vertex -1.3 -2.2 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.62 -2.2 -0.35
vertex -1.3 -2.2 0
vertex -1.62 -2.2 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.3 -1.88 -0.35
vertex -1.62 -1.88 -0.35
vertex -1.62 -1.88 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.3 -1.88 -0.35
vertex -1.62 -1.88 0
vertex -1.3 -1.88 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.62 -1.88 -0.35
vertex -1.62 -2.2 -0.35
vertex -1.62 -2.2 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.62 -1.88 -0.35
vertex -1.62 -2.2 0
vertex -1.62 -1.88 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.3 -2.2 -0.35
vertex -1.3 -1.88 -0.35
vertex -1.3 -1.88 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.3 -2.2 -0.35
vertex -1.3 -1.88 0
vertex -1.3 -2.2 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.26 -2.2 0
vertex -0.94 -2.2 0
vertex -0.94 -1.88 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.26 -2.2 0
vertex -0.94 -1.88 0
vertex -1.26 -1.88 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.26 -1.88 -0.35
vertex -0.94 -1.88 -0.35
vertex -0.94 -2.2 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.26 -1.88 -0.35
vertex -0.94 -2.2 -0.35
vertex -1.26 -2.2 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.26 -2.2 -0.35
vertex -0.94 -2.2 -0.35
vertex -0.94 -2.2 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.26 -2.2 -0.35
vertex -0.94 -2.2 0
vertex -1.26 -2.2 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.94 -1.88 -0.35
vertex -1.26 -1.88 -0.35
vertex -1.26 -1.88 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.94 -1.88 -0.35
vertex -1.26 -1.88 0
vertex -0.94 -1.88 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.26 -1.88 -0.35
vertex -1.26 -2.2 -0.35
vertex -1.26 -2.2 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.26 -1.88 -0.35
vertex -1.26 -2.2 0
vertex -1.26 -1.88 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -0.94 -2.2 -0.35
vertex -0.94 -1.88 -0.35
vertex -0.94 -1.88 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -0.94 -2.2 -0.35
vertex -0.94 -1.88 0
vertex -0.94 -2.2 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.9 -2.2 0
vertex -0.58 -2.2 0
vertex -0.58 -1.88 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.9 -2.2 0
vertex -0.58 -1.88 0
vertex -0.9 -1.88 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.9 -1.88 -0.35
vertex -0.58 -1.88 -0.35
vertex -0.58 -2.2 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.9 -1.88 -0.35
vertex -0.58 -2.2 -0.35
vertex -0.9 -2.2 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.9 -2.2 -0.35
vertex -0.58 -2.2 -0.35
vertex -0.58 -2.2 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.9 -2.2 -0.35
vertex -0.58 -2.2 0
vertex -0.9 -2.2 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.58 -1.88 -0.35
vertex -0.9 -1.88 -0.35
vertex -0.9 -1.88 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.58 -1.88 -0.35
vertex -0.9 -1.88 0
vertex -0.58 -1.88 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.9 -1.88 -0.35
vertex -0.9 -2.2 -0.35
vertex -0.9 -2.2 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.9 -1.88 -0.35
vertex -0.9 -2.2 0
vertex -0.9 -1.88 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -0.58 -2.2 -0.35
vertex -0.58 -1.88 -0.35
vertex -0.58 -1.88 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -0.58 -2.2 -0.35
vertex -0.58 -1.88 0
vertex -0.58 -2.2 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.62 -1.84 0
vertex -1.3 -1.84 0
vertex -1.3 -1.52 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.62 -1.84 0
vertex -1.3 -1.52 0
vertex -1.62 -1.52 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.62 -1.52 -0.35
vertex -1.3 -1.52 -0.35
vertex -1.3 -1.84 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.62 -1.52 -0.35
vertex -1.3 -1.84 -0.35
vertex -1.62 -1.84 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.62 -1.84 -0.35
vertex -1.3 -1.84 -0.35
vertex -1.3 -1.84 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.62 -1.84 -0.35
vertex -1.3 -1.84 0
vertex -1.62 -1.84 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.3 -1.52 -0.35
vertex -1.62 -1.52 -0.35
vertex -1.62 -1.52 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.3 -1.52 -0.35
vertex -1.62 -1.52 0
vertex -1.3 -1.52 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.62 -1.52 -0.35
vertex -1.62 -1.84 -0.35
vertex -1.62 -1.84 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.62 -1.52 -0.35
vertex -1.62 -1.84 0
vertex -1.62 -1.52 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.3 -1.84 -0.35
vertex -1.3 -1.52 -0.35
vertex -1.3 -1.52 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.3 -1.84 -0.35
vertex -1.3 -1.52 0
vertex -1.3 -1.84 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.9 -1.84 0
vertex -0.58 -1.84 0
vertex -0.58 -1.52 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.9 -1.84 0
vertex -0.58 -1.52 0
vertex -0.9 -1.52 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.9 -1.52 -0.35
vertex -0.58 -1.52 -0.35
vertex -0.58 -1.84 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.9 -1.52 -0.35
vertex -0.58 -1.84 -0.35
vertex -0.9 -1.84 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.9 -1.84 -0.35
vertex -0.58 -1.84 -0.35
vertex -0.58 -1.84 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.9 -1.84 -0.35
vertex -0.58 -1.84 0
vertex -0.9 -1.84 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.58 -1.52 -0.35
vertex -0.9 -1.52 -0.35
vertex -0.9 -1.52 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.58 -1.52 -0.35
vertex -0.9 -1.52 0
vertex -0.58 -1.52 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.9 -1.52 -0.35
vertex -0.9 -1.84 -0.35
vertex -0.9 -1.84 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.9 -1.52 -0.35
vertex -0.9 -1.84 0
vertex -0.9 -1.52 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -0.58 -1.84 -0.35
vertex -0.58 -1.52 -0.35
vertex -0.58 -1.52 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -0.58 -1.84 -0.35
vertex -0.58 -1.52 0
vertex -0.58 -1.84 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.62 -1.48 0
vertex -1.3 -1.48 0
vertex -1.3 -1.16 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.62 -1.48 0
vertex -1.3 -1.16 0
vertex -1.62 -1.16 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.62 -1.16 -0.35
vertex -1.3 -1.16 -0.35
vertex -1.3 -1.48 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.62 -1.16 -0.35
vertex -1.3 -1.48 -0.35
vertex -1.62 -1.48 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.62 -1.48 -0.35
vertex -1.3 -1.48 -0.35
vertex -1.3 -1.48 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.62 -1.48 -0.35
vertex -1.3 -1.48 0
vertex -1.62 -1.48 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.3 -1.16 -0.35
vertex -1.62 -1.16 -0.35
vertex -1.62 -1.16 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.3 -1.16 -0.35
vertex -1.62 -1.16 0
vertex -1.3 -1.16 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.62 -1.16 -0.35
vertex -1.62 -1.48 -0.35
vertex -1.62 -1.48 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.62 -1.16 -0.35
vertex -1.62 -1.48 0
vertex -1.62 -1.16 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.3 -1.48 -0.35
vertex -1.3 -1.16 -0.35
vertex -1.3 -1.16 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.3 -1.48 -0.35
vertex -1.3 -1.16 0
vertex -1.3 -1.48 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.9 -1.48 0
vertex -0.58 -1.48 0
vertex -0.58 -1.16 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.9 -1.48 0
vertex -0.58 -1.16 0
vertex -0.9 -1.16 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.9 -1.16 -0.35
vertex -0.58 -1.16 -0.35
vertex -0.58 -1.48 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.9 -1.16 -0.35
vertex -0.58 -1.48 -0.35
vertex -0.9 -1.48 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.9 -1.48 -0.35
vertex -0.58 -1.48 -0.35
vertex -0.58 -1.48 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.9 -1.48 -0.35
vertex -0.58 -1.48 0
vertex -0.9 -1.48 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.58 -1.16 -0.35
vertex -0.9 -1.16 -0.35
vertex -0.9 -1.16 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.58 -1.16 -0.35
vertex -0.9 -1.16 0
vertex -0.58 -1.16 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.9 -1.16 -0.35
vertex -0.9 -1.48 -0.35
vertex -0.9 -1.48 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.9 -1.16 -0.35
vertex -0.9 -1.48 0
vertex -0.9 -1.16 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -0.58 -1.48 -0.35
vertex -0.58 -1.16 -0.35
vertex -0.58 -1.16 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -0.58 -1.48 -0.35
vertex -0.58 -1.16 0
vertex -0.58 -1.48 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.62 -1.12 0
vertex -1.3 -1.12 0
vertex -1.3 -0.8 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.62 -1.12 0
vertex -1.3 -0.8 0
vertex -1.62 -0.8 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.62 -0.8 -0.35
vertex -1.3 -0.8 -0.35
vertex -1.3 -1.12 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.62 -0.8 -0.35
vertex -1.3 -1.12 -0.35
vertex -1.62 -1.12 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.62 -1.12 -0.35
vertex -1.3 -1.12 -0.35
vertex -1.3 -1.12 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.62 -1.12 -0.35
vertex -1.3 -1.12 0
vertex -1.62 -1.12 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.3 -0.8 -0.35
vertex -1.62 -0.8 -0.35
vertex -1.62 -0.8 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.3 -0.8 -0.35
vertex -1.62 -0.8 0
vertex -1.3 -0.8 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.62 -0.8 -0.35
vertex -1.62 -1.12 -0.35
vertex -1.62 -1.12 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.62 -0.8 -0.35
vertex -1.62 -1.12 0
vertex -1.62 -0.8 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.3 -1.12 -0.35
vertex -1.3 -0.8 -0.35
vertex -1.3 -0.8 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.3 -1.12 -0.35
vertex -1.3 -0.8 0
vertex -1.3 -1.12 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.9 -1.12 0
vertex -0.58 -1.12 0
vertex -0.58 -0.8 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.9 -1.12 0
vertex -0.58 -0.8 0
vertex -0.9 -0.8 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.9 -0.8 -0.35
vertex -0.58 -0.8 -0.35
vertex -0.58 -1.12 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.9 -0.8 -0.35
vertex -0.58 -1.12 -0.35
vertex -0.9 -1.12 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.9 -1.12 -0.35
vertex -0.58 -1.12 -0.35
vertex -0.58 -1.12 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.9 -1.12 -0.35
vertex -0.58 -1.12 0
vertex -0.9 -1.12 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.58 -0.8 -0.35
vertex -0.9 -0.8 -0.35
vertex -0.9 -0.8 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.58 -0.8 -0.35
vertex -0.9 -0.8 0
vertex -0.58 -0.8 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.9 -0.8 -0.35
vertex -0.9 -1.12 -0.35
vertex -0.9 -1.12 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.9 -0.8 -0.35
vertex -0.9 -1.12 0
vertex -0.9 -0.8 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -0.58 -1.12 -0.35
vertex -0.58 -0.8 -0.35
vertex -0.58 -0.8 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -0.58 -1.12 -0.35
vertex -0.58 -0.8 0
vertex -0.58 -1.12 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.62 -0.76 0
vertex -1.3 -0.76 0
vertex -1.3 -0.44 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.62 -0.76 0
vertex -1.3 -0.44 0
vertex -1.62 -0.44 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.62 -0.44 -0.35
vertex -1.3 -0.44 -0.35
vertex -1.3 -0.76 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.62 -0.44 -0.35
vertex -1.3 -0.76 -0.35
vertex -1.62 -0.76 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.62 -0.76 -0.35
vertex -1.3 -0.76 -0.35
vertex -1.3 -0.76 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.62 -0.76 -0.35
vertex -1.3 -0.76 0
vertex -1.62 -0.76 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.3 -0.44 -0.35
vertex -1.62 -0.44 -0.35
vertex -1.62 -0.44 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.3 -0.44 -0.35
vertex -1.62 -0.44 0
vertex -1.3 -0.44 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.62 -0.44 -0.35
vertex -1.62 -0.76 -0.35
vertex -1.62 -0.76 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.62 -0.44 -0.35
vertex -1.62 -0.76 0
vertex -1.62 -0.44 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.3 -0.76 -0.35
vertex -1.3 -0.44 -0.35
vertex -1.3 -0.44 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.3 -0.76 -0.35
vertex -1.3 -0.44 0
vertex -1.3 -0.76 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.26 -0.76 0
vertex -0.94 -0.76 0
vertex -0.94 -0.44 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.26 -0.76 0
vertex -0.94 -0.44 0
vertex -1.26 -0.44 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.26 -0.44 -0.35
vertex -0.94 -0.44 -0.35
vertex -0.94 -0.76 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.26 -0.44 -0.35
vertex -0.94 -0.76 -0.35
vertex -1.26 -0.76 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.26 -0.76 -0.35
vertex -0.94 -0.76 -0.35
vertex -0.94 -0.76 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.26 -0.76 -0.35
vertex -0.94 -0.76 0
vertex -1.26 -0.76 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.94 -0.44 -0.35
vertex -1.26 -0.44 -0.35
vertex -1.26 -0.44 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.94 -0.44 -0.35
vertex -1.26 -0.44 0
vertex -0.94 -0.44 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.26 -0.44 -0.35
vertex -1.26 -0.76 -0.35
vertex -1.26 -0.76 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.26 -0.44 -0.35
vertex -1.26 -0.76 0
vertex -1.26 -0.44 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -0.94 -0.76 -0.35
vertex -0.94 -0.44 -0.35
vertex -0.94 -0.44 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -0.94 -0.76 -0.35
vertex -0.94 -0.44 0
vertex -0.94 -0.76 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.9 -0.76 0
vertex -0.58 -0.76 0
vertex -0.58 -0.44 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.9 -0.76 0
vertex -0.58 -0.44 0
vertex -0.9 -0.44 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.9 -0.44 -0.35
vertex -0.58 -0.44 -0.35
vertex -0.58 -0.76 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.9 -0.44 -0.35
vertex -0.58 -0.76 -0.35
vertex -0.9 -0.76 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.9 -0.76 -0.35
vertex -0.58 -0.76 -0.35
vertex -0.58 -0.76 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.9 -0.76 -0.35
vertex -0.58 -0.76 0
vertex -0.9 -0.76 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.58 -0.44 -0.35
vertex -0.9 -0.44 -0.35
vertex -0.9 -0.44 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.58 -0.44 -0.35
vertex -0.9 -0.44 0
vertex -0.58 -0.44 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.9 -0.44 -0.35
vertex -0.9 -0.76 -0.35
vertex -0.9 -0.76 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.9 -0.44 -0.35
vertex -0.9 -0.76 0
vertex -0.9 -0.44 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -0.58 -0.76 -0.35
vertex -0.58 -0.44 -0.35
vertex -0.58 -0.44 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -0.58 -0.76 -0.35
vertex -0.58 -0.44 0
vertex -0.58 -0.76 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.18 -2.2 0
vertex 0.14 -2.2 0
vertex 0.14 -1.88 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.18 -2.2 0
vertex 0.14 -1.88 0
vertex -0.18 -1.88 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.18 -1.88 -0.35
vertex 0.14 -1.88 -0.35
vertex 0.14 -2.2 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.18 -1.88 -0.35
vertex 0.14 -2.2 -0.35
vertex -0.18 -2.2 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.18 -2.2 -0.35
vertex 0.14 -2.2 -0.35
vertex 0.14 -2.2 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.18 -2.2 -0.35
vertex 0.14 -2.2 0
vertex -0.18 -2.2 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.14 -1.88 -0.35
vertex -0.18 -1.88 -0.35
vertex -0.18 -1.88 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.14 -1.88 -0.35
vertex -0.18 -1.88 0
vertex 0.14 -1.88 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.18 -1.88 -0.35
vertex -0.18 -2.2 -0.35
vertex -0.18 -2.2 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.18 -1.88 -0.35
vertex -0.18 -2.2 0
vertex -0.18 -1.88 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.14 -2.2 -0.35
vertex 0.14 -1.88 -0.35
vertex 0.14 -1.88 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.14 -2.2 -0.35
vertex 0.14 -1.88 0
vertex 0.14 -2.2 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.54 -2.2 0
vertex 0.86 -2.2 0
vertex 0.86 -1.88 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.54 -2.2 0
vertex 0.86 -1.88 0
vertex 0.54 -1.88 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.54 -1.88 -0.35
vertex 0.86 -1.88 -0.35
vertex 0.86 -2.2 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.54 -1.88 -0.35
vertex 0.86 -2.2 -0.35
vertex 0.54 -2.2 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.54 -2.2 -0.35
vertex 0.86 -2.2 -0.35
vertex 0.86 -2.2 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.54 -2.2 -0.35
vertex 0.86 -2.2 0
vertex 0.54 -2.2 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.86 -1.88 -0.35
vertex 0.54 -1.88 -0.35
vertex 0.54 -1.88 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.86 -1.88 -0.35
vertex 0.54 -1.88 0
vertex 0.86 -1.88 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.54 -1.88 -0.35
vertex 0.54 -2.2 -0.35
vertex 0.54 -2.2 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.54 -1.88 -0.35
vertex 0.54 -2.2 0
vertex 0.54 -1.88 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.86 -2.2 -0.35
vertex 0.86 -1.88 -0.35
vertex 0.86 -1.88 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.86 -2.2 -0.35
vertex 0.86 -1.88 0
vertex 0.86 -2.2 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.18 -1.84 0
vertex 0.14 -1.84 0
vertex 0.14 -1.52 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.18 -1.84 0
vertex 0.14 -1.52 0
vertex -0.18 -1.52 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.18 -1.52 -0.35
vertex 0.14 -1.52 -0.35
vertex 0.14 -1.84 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.18 -1.52 -0.35
vertex 0.14 -1.84 -0.35
vertex -0.18 -1.84 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.18 -1.84 -0.35
vertex 0.14 -1.84 -0.35
vertex 0.14 -1.84 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.18 -1.84 -0.35
vertex 0.14 -1.84 0
vertex -0.18 -1.84 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.14 -1.52 -0.35
vertex -0.18 -1.52 -0.35
vertex -0.18 -1.52 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.14 -1.52 -0.35
vertex -0.18 -1.52 0
vertex 0.14 -1.52 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.18 -1.52 -0.35
vertex -0.18 -1.84 -0.35
vertex -0.18 -1.84 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.18 -1.52 -0.35
vertex -0.18 -1.84 0
vertex -0.18 -1.52 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.14 -1.84 -0.35
vertex 0.14 -1.52 -0.35
vertex 0.14 -1.52 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.14 -1.84 -0.35
vertex 0.14 -1.52 0
vertex 0.14 -1.84 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.54 -1.84 0
vertex 0.86 -1.84 0
vertex 0.86 -1.52 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.54 -1.84 0
vertex 0.86 -1.52 0
vertex 0.54 -1.52 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.54 -1.52 -0.35
vertex 0.86 -1.52 -0.35
vertex 0.86 -1.84 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.54 -1.52 -0.35
vertex 0.86 -1.84 -0.35
vertex 0.54 -1.84 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.54 -1.84 -0.35
vertex 0.86 -1.84 -0.35
vertex 0.86 -1.84 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.54 -1.84 -0.35
vertex 0.86 -1.84 0
vertex 0.54 -1.84 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.86 -1.52 -0.35
vertex 0.54 -1.52 -0.35
vertex 0.54 -1.52 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.86 -1.52 -0.35
vertex 0.54 -1.52 0
vertex 0.86 -1.52 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.54 -1.52 -0.35
vertex 0.54 -1.84 -0.35
vertex 0.54 -1.84 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.54 -1.52 -0.35
vertex 0.54 -1.84 0
vertex 0.54 -1.52 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.86 -1.84 -0.35
vertex 0.86 -1.52 -0.35
vertex 0.86 -1.52 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.86 -1.84 -0.35
vertex 0.86 -1.52 0
vertex 0.86 -1.84 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.18 -1.48 0
vertex 0.14 -1.48 0
vertex 0.14 -1.16 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.18 -1.48 0
vertex 0.14 -1.16 0
vertex -0.18 -1.16 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.18 -1.16 -0.35
vertex 0.14 -1.16 -0.35
vertex 0.14 -1.48 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.18 -1.16 -0.35
vertex 0.14 -1.48 -0.35
vertex -0.18 -1.48 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.18 -1.48 -0.35
vertex 0.14 -1.48 -0.35
vertex 0.14 -1.48 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.18 -1.48 -0.35
vertex 0.14 -1.48 0
vertex -0.18 -1.48 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.14 -1.16 -0.35
vertex -0.18 -1.16 -0.35
vertex -0.18 -1.16 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.14 -1.16 -0.35
vertex -0.18 -1.16 0
vertex 0.14 -1.16 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.18 -1.16 -0.35
vertex -0.18 -1.48 -0.35
vertex -0.18 -1.48 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.18 -1.16 -0.35
vertex -0.18 -1.48 0
vertex -0.18 -1.16 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.14 -1.48 -0.35
vertex 0.14 -1.16 -0.35
vertex 0.14 -1.16 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.14 -1.48 -0.35
vertex 0.14 -1.16 0
vertex 0.14 -1.48 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.54 -1.48 0
vertex 0.86 -1.48 0
vertex 0.86 -1.16 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.54 -1.48 0
vertex 0.86 -1.16 0
vertex 0.54 -1.16 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.54 -1.16 -0.35
vertex 0.86 -1.16 -0.35
vertex 0.86 -1.48 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.54 -1.16 -0.35
vertex 0.86 -1.48 -0.35
vertex 0.54 -1.48 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.54 -1.48 -0.35
vertex 0.86 -1.48 -0.35
vertex 0.86 -1.48 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.54 -1.48 -0.35
vertex 0.86 -1.48 0
vertex 0.54 -1.48 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.86 -1.16 -0.35
vertex 0.54 -1.16 -0.35
vertex 0.54 -1.16 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.86 -1.16 -0.35
vertex 0.54 -1.16 0
vertex 0.86 -1.16 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.54 -1.16 -0.35
vertex 0.54 -1.48 -0.35
vertex 0.54 -1.48 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.54 -1.16 -0.35
vertex 0.54 -1.48 0
vertex 0.54 -1.16 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.86 -1.48 -0.35
vertex 0.86 -1.16 -0.35
vertex 0.86 -1.16 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.86 -1.48 -0.35
vertex 0.86 -1.16 0
vertex 0.86 -1.48 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.18 -1.12 0
vertex 0.14 -1.12 0
vertex 0.14 -0.8 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.18 -1.12 0
vertex 0.14 -0.8 0
vertex -0.18 -0.8 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.18 -0.8 -0.35
vertex 0.14 -0.8 -0.35
vertex 0.14 -1.12 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.18 -0.8 -0.35
vertex 0.14 -1.12 -0.35
vertex -0.18 -1.12 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.18 -1.12 -0.35
vertex 0.14 -1.12 -0.35
vertex 0.14 -1.12 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.18 -1.12 -0.35
vertex 0.14 -1.12 0
vertex -0.18 -1.12 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.14 -0.8 -0.35
vertex -0.18 -0.8 -0.35
vertex -0.18 -0.8 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.14 -0.8 -0.35
vertex -0.18 -0.8 0
vertex 0.14 -0.8 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.18 -0.8 -0.35
vertex -0.18 -1.12 -0.35
vertex -0.18 -1.12 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.18 -0.8 -0.35
vertex -0.18 -1.12 0
vertex -0.18 -0.8 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.14 -1.12 -0.35
vertex 0.14 -0.8 -0.35
vertex 0.14 -0.8 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.14 -1.12 -0.35
vertex 0.14 -0.8 0
vertex 0.14 -1.12 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.54 -1.12 0
vertex 0.86 -1.12 0
vertex 0.86 -0.8 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.54 -1.12 0
vertex 0.86 -0.8 0
vertex 0.54 -0.8 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.54 -0.8 -0.35
vertex 0.86 -0.8 -0.35
vertex 0.86 -1.12 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.54 -0.8 -0.35
vertex 0.86 -1.12 -0.35
vertex 0.54 -1.12 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.54 -1.12 -0.35
vertex 0.86 -1.12 -0.35
vertex 0.86 -1.12 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.54 -1.12 -0.35
vertex 0.86 -1.12 0
vertex 0.54 -1.12 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.86 -0.8 -0.35
vertex 0.54 -0.8 -0.35
vertex 0.54 -0.8 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.86 -0.8 -0.35
vertex 0.54 -0.8 0
vertex 0.86 -0.8 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.54 -0.8 -0.35
vertex 0.54 -1.12 -0.35
vertex 0.54 -1.12 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.54 -0.8 -0.35
vertex 0.54 -1.12 0
vertex 0.54 -0.8 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.86 -1.12 -0.35
vertex 0.86 -0.8 -0.35
vertex 0.86 -0.8 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.86 -1.12 -0.35
vertex 0.86 -0.8 0
vertex 0.86 -1.12 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.18 -0.76 0
vertex 0.14 -0.76 0
vertex 0.14 -0.44 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.18 -0.76 0
vertex 0.14 -0.44 0
vertex -0.18 -0.44 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.18 -0.44 -0.35
vertex 0.14 -0.44 -0.35
vertex 0.14 -0.76 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.18 -0.44 -0.35
vertex 0.14 -0.76 -0.35
vertex -0.18 -0.76 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.18 -0.76 -0.35
vertex 0.14 -0.76 -0.35
vertex 0.14 -0.76 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.18 -0.76 -0.35
vertex 0.14 -0.76 0
vertex -0.18 -0.76 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.14 -0.44 -0.35
vertex -0.18 -0.44 -0.35
vertex -0.18 -0.44 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.14 -0.44 -0.35
vertex -0.18 -0.44 0
vertex 0.14 -0.44 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.18 -0.44 -0.35
vertex -0.18 -0.76 -0.35
vertex -0.18 -0.76 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.18 -0.44 -0.35
vertex -0.18 -0.76 0
vertex -0.18 -0.44 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.14 -0.76 -0.35
vertex 0.14 -0.44 -0.35
vertex 0.14 -0.44 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.14 -0.76 -0.35
vertex 0.14 -0.44 0
vertex 0.14 -0.76 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.18 -0.76 0
vertex 0.5 -0.76 0
vertex 0.5 -0.44 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.18 -0.76 0
vertex 0.5 -0.44 0
vertex 0.18 -0.44 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.18 -0.44 -0.35
vertex 0.5 -0.44 -0.35
vertex 0.5 -0.76 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.18 -0.44 -0.35
vertex 0.5 -0.76 -0.35
vertex 0.18 -0.76 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.18 -0.76 -0.35
vertex 0.5 -0.76 -0.35
vertex 0.5 -0.76 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.18 -0.76 -0.35
vertex 0.5 -0.76 0
vertex 0.18 -0.76 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.5 -0.44 -0.35
vertex 0.18 -0.44 -0.35
vertex 0.18 -0.44 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.5 -0.44 -0.35
vertex 0.18 -0.44 0
vertex 0.5 -0.44 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.18 -0.44 -0.35
vertex 0.18 -0.76 -0.35
vertex 0.18 -0.76 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.18 -0.44 -0.35
vertex 0.18 -0.76 0
vertex 0.18 -0.44 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.5 -0.76 -0.35
vertex 0.5 -0.44 -0.35
vertex 0.5 -0.44 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.5 -0.76 -0.35
vertex 0.5 -0.44 0
vertex 0.5 -0.76 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.54 -0.76 0
vertex 0.86 -0.76 0
vertex 0.86 -0.44 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.54 -0.76 0
vertex 0.86 -0.44 0
vertex 0.54 -0.44 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.54 -0.44 -0.35
vertex 0.86 -0.44 -0.35
vertex 0.86 -0.76 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.54 -0.44 -0.35
vertex 0.86 -0.76 -0.35
vertex 0.54 -0.76 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.54 -0.76 -0.35
vertex 0.86 -0.76 -0.35
vertex 0.86 -0.76 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.54 -0.76 -0.35
vertex 0.86 -0.76 0
vertex 0.54 -0.76 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.86 -0.44 -0.35
vertex 0.54 -0.44 -0.35
vertex 0.54 -0.44 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.86 -0.44 -0.35
vertex 0.54 -0.44 0
vertex 0.86 -0.44 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.54 -0.44 -0.35
vertex 0.54 -0.76 -0.35
vertex 0.54 -0.76 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.54 -0.44 -0.35
vertex 0.54 -0.76 0
vertex 0.54 -0.44 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.86 -0.76 -0.35
vertex 0.86 -0.44 -0.35
vertex 0.86 -0.44 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.86 -0.76 -0.35
vertex 0.86 -0.44 0
vertex 0.86 -0.76 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.26 -2.2 0
vertex 1.58 -2.2 0
vertex 1.58 -1.88 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.26 -2.2 0
vertex 1.58 -1.88 0
vertex 1.26 -1.88 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.26 -1.88 -0.35
vertex 1.58 -1.88 -0.35
vertex 1.58 -2.2 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.26 -1.88 -0.35
vertex 1.58 -2.2 -0.35
vertex 1.26 -2.2 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.26 -2.2 -0.35
vertex 1.58 -2.2 -0.35
vertex 1.58 -2.2 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.26 -2.2 -0.35
vertex 1.58 -2.2 0
vertex 1.26 -2.2 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.58 -1.88 -0.35
vertex 1.26 -1.88 -0.35
vertex 1.26 -1.88 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.58 -1.88 -0.35
vertex 1.26 -1.88 0
vertex 1.58 -1.88 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.26 -1.88 -0.35
vertex 1.26 -2.2 -0.35
vertex 1.26 -2.2 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.26 -1.88 -0.35
vertex 1.26 -2.2 0
vertex 1.26 -1.88 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.58 -2.2 -0.35
vertex 1.58 -1.88 -0.35
vertex 1.58 -1.88 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.58 -2.2 -0.35
vertex 1.58 -1.88 0
vertex 1.58 -2.2 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.98 -2.2 0
vertex 2.3 -2.2 0
vertex 2.3 -1.88 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.98 -2.2 0
vertex 2.3 -1.88 0
vertex 1.98 -1.88 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.98 -1.88 -0.35
vertex 2.3 -1.88 -0.35
vertex 2.3 -2.2 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.98 -1.88 -0.35
vertex 2.3 -2.2 -0.35
vertex 1.98 -2.2 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.98 -2.2 -0.35
vertex 2.3 -2.2 -0.35
vertex 2.3 -2.2 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.98 -2.2 -0.35
vertex 2.3 -2.2 0
vertex 1.98 -2.2 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.3 -1.88 -0.35
vertex 1.98 -1.88 -0.35
vertex 1.98 -1.88 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.3 -1.88 -0.35
vertex 1.98 -1.88 0
vertex 2.3 -1.88 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.98 -1.88 -0.35
vertex 1.98 -2.2 -0.35
vertex 1.98 -2.2 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.98 -1.88 -0.35
vertex 1.98 -2.2 0
vertex 1.98 -1.88 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.3 -2.2 -0.35
vertex 2.3 -1.88 -0.35
vertex 2.3 -1.88 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.3 -2.2 -0.35
vertex 2.3 -1.88 0
vertex 2.3 -2.2 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.26 -1.84 0
vertex 1.58 -1.84 0
vertex 1.58 -1.52 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.26 -1.84 0
vertex 1.58 -1.52 0
vertex 1.26 -1.52 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.26 -1.52 -0.35
vertex 1.58 -1.52 -0.35
vertex 1.58 -1.84 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.26 -1.52 -0.35
vertex 1.58 -1.84 -0.35
vertex 1.26 -1.84 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.26 -1.84 -0.35
vertex 1.58 -1.84 -0.35
vertex 1.58 -1.84 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.26 -1.84 -0.35
vertex 1.58 -1.84 0
vertex 1.26 -1.84 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.58 -1.52 -0.35
vertex 1.26 -1.52 -0.35
vertex 1.26 -1.52 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.58 -1.52 -0.35
vertex 1.26 -1.52 0
vertex 1.58 -1.52 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.26 -1.52 -0.35
vertex 1.26 -1.84 -0.35
vertex 1.26 -1.84 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.26 -1.52 -0.35
vertex 1.26 -1.84 0
vertex 1.26 -1.52 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.58 -1.84 -0.35
vertex 1.58 -1.52 -0.35
vertex 1.58 -1.52 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.58 -1.84 -0.35
vertex 1.58 -1.52 0
vertex 1.58 -1.84 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.62 -1.84 0
vertex 1.94 -1.84 0
vertex 1.94 -1.52 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.62 -1.84 0
vertex 1.94 -1.52 0
vertex 1.62 -1.52 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.62 -1.52 -0.35
vertex 1.94 -1.52 -0.35
vertex 1.94 -1.84 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.62 -1.52 -0.35
vertex 1.94 -1.84 -0.35
vertex 1.62 -1.84 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.62 -1.84 -0.35
vertex 1.94 -1.84 -0.35
vertex 1.94 -1.84 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.62 -1.84 -0.35
vertex 1.94 -1.84 0
vertex 1.62 -1.84 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.94 -1.52 -0.35
vertex 1.62 -1.52 -0.35
vertex 1.62 -1.52 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.94 -1.52 -0.35
vertex 1.62 -1.52 0
vertex 1.94 -1.52 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.62 -1.52 -0.35
vertex 1.62 -1.84 -0.35
vertex 1.62 -1.84 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.62 -1.52 -0.35
vertex 1.62 -1.84 0
vertex 1.62 -1.52 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.94 -1.84 -0.35
vertex 1.94 -1.52 -0.35
vertex 1.94 -1.52 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.94 -1.84 -0.35
vertex 1.94 -1.52 0
vertex 1.94 -1.84 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.98 -1.84 0
vertex 2.3 -1.84 0
vertex 2.3 -1.52 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.98 -1.84 0
vertex 2.3 -1.52 0
vertex 1.98 -1.52 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.98 -1.52 -0.35
vertex 2.3 -1.52 -0.35
vertex 2.3 -1.84 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.98 -1.52 -0.35
vertex 2.3 -1.84 -0.35
vertex 1.98 -1.84 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.98 -1.84 -0.35
vertex 2.3 -1.84 -0.35
vertex 2.3 -1.84 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.98 -1.84 -0.35
vertex 2.3 -1.84 0
vertex 1.98 -1.84 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.3 -1.52 -0.35
vertex 1.98 -1.52 -0.35
vertex 1.98 -1.52 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.3 -1.52 -0.35
vertex 1.98 -1.52 0
vertex 2.3 -1.52 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.98 -1.52 -0.35
vertex 1.98 -1.84 -0.35
vertex 1.98 -1.84 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.98 -1.52 -0.35
vertex 1.98 -1.84 0
vertex 1.98 -1.52 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.3 -1.84 -0.35
vertex 2.3 -1.52 -0.35
vertex 2.3 -1.52 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.3 -1.84 -0.35
vertex 2.3 -1.52 0
vertex 2.3 -1.84 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.26 -1.48 0
vertex 1.58 -1.48 0
vertex 1.58 -1.16 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.26 -1.48 0
vertex 1.58 -1.16 0
vertex 1.26 -1.16 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.26 -1.16 -0.35
vertex 1.58 -1.16 -0.35
vertex 1.58 -1.48 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.26 -1.16 -0.35
vertex 1.58 -1.48 -0.35
vertex 1.26 -1.48 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.26 -1.48 -0.35
vertex 1.58 -1.48 -0.35
vertex 1.58 -1.48 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.26 -1.48 -0.35
vertex 1.58 -1.48 0
vertex 1.26 -1.48 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.58 -1.16 -0.35
vertex 1.26 -1.16 -0.35
vertex 1.26 -1.16 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.58 -1.16 -0.35
vertex 1.26 -1.16 0
vertex 1.58 -1.16 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.26 -1.16 -0.35
vertex 1.26 -1.48 -0.35
vertex 1.26 -1.48 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.26 -1.16 -0.35
vertex 1.26 -1.48 0
vertex 1.26 -1.16 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.58 -1.48 -0.35
vertex 1.58 -1.16 -0.35
vertex 1.58 -1.16 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.58 -1.48 -0.35
vertex 1.58 -1.16 0
vertex 1.58 -1.48 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.62 -1.48 0
vertex 1.94 -1.48 0
vertex 1.94 -1.16 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.62 -1.48 0
vertex 1.94 -1.16 0
vertex 1.62 -1.16 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.62 -1.16 -0.35
vertex 1.94 -1.16 -0.35
vertex 1.94 -1.48 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.62 -1.16 -0.35
vertex 1.94 -1.48 -0.35
vertex 1.62 -1.48 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.62 -1.48 -0.35
vertex 1.94 -1.48 -0.35
vertex 1.94 -1.48 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.62 -1.48 -0.35
vertex 1.94 -1.48 0
vertex 1.62 -1.48 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.94 -1.16 -0.35
vertex 1.62 -1.16 -0.35
vertex 1.62 -1.16 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.94 -1.16 -0.35
vertex 1.62 -1.16 0
vertex 1.94 -1.16 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.62 -1.16 -0.35
vertex 1.62 -1.48 -0.35
vertex 1.62 -1.48 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.62 -1.16 -0.35
vertex 1.62 -1.48 0
vertex 1.62 -1.16 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.94 -1.48 -0.35
vertex 1.94 -1.16 -0.35
vertex 1.94 -1.16 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.94 -1.48 -0.35
vertex 1.94 -1.16 0
vertex 1.94 -1.48 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.98 -1.48 0
vertex 2.3 -1.48 0
vertex 2.3 -1.16 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.98 -1.48 0
vertex 2.3 -1.16 0
vertex 1.98 -1.16 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.98 -1.16 -0.35
vertex 2.3 -1.16 -0.35
vertex 2.3 -1.48 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.98 -1.16 -0.35
vertex 2.3 -1.48 -0.35
vertex 1.98 -1.48 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.98 -1.48 -0.35
vertex 2.3 -1.48 -0.35
vertex 2.3 -1.48 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.98 -1.48 -0.35
vertex 2.3 -1.48 0
vertex 1.98 -1.48 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.3 -1.16 -0.35
vertex 1.98 -1.16 -0.35
vertex 1.98 -1.16 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.3 -1.16 -0.35
vertex 1.98 -1.16 0
vertex 2.3 -1.16 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.98 -1.16 -0.35
vertex 1.98 -1.48 -0.35
vertex 1.98 -1.48 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.98 -1.16 -0.35
vertex 1.98 -1.48 0
vertex 1.98 -1.16 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.3 -1.48 -0.35
vertex 2.3 -1.16 -0.35
vertex 2.3 -1.16 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.3 -1.48 -0.35
vertex 2.3 -1.16 0
vertex 2.3 -1.48 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.26 -1.12 0
vertex 1.58 -1.12 0
vertex 1.58 -0.8 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.26 -1.12 0
vertex 1.58 -0.8 0
vertex 1.26 -0.8 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.26 -0.8 -0.35
vertex 1.58 -0.8 -0.35
vertex 1.58 -1.12 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.26 -0.8 -0.35
vertex 1.58 -1.12 -0.35
vertex 1.26 -1.12 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.26 -1.12 -0.35
vertex 1.58 -1.12 -0.35
vertex 1.58 -1.12 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.26 -1.12 -0.35
vertex 1.58 -1.12 0
vertex 1.26 -1.12 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.58 -0.8 -0.35
vertex 1.26 -0.8 -0.35
vertex 1.26 -0.8 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.58 -0.8 -0.35
vertex 1.26 -0.8 0
vertex 1.58 -0.8 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.26 -0.8 -0.35
vertex 1.26 -1.12 -0.35
vertex 1.26 -1.12 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.26 -0.8 -0.35
vertex 1.26 -1.12 0
vertex 1.26 -0.8 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.58 -1.12 -0.35
vertex 1.58 -0.8 -0.35
vertex 1.58 -0.8 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.58 -1.12 -0.35
vertex 1.58 -0.8 0
vertex 1.58 -1.12 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.98 -1.12 0
vertex 2.3 -1.12 0
vertex 2.3 -0.8 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.98 -1.12 0
vertex 2.3 -0.8 0
vertex 1.98 -0.8 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.98 -0.8 -0.35
vertex 2.3 -0.8 -0.35
vertex 2.3 -1.12 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.98 -0.8 -0.35
vertex 2.3 -1.12 -0.35
vertex 1.98 -1.12 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.98 -1.12 -0.35
vertex 2.3 -1.12 -0.35
vertex 2.3 -1.12 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.98 -1.12 -0.35
vertex 2.3 -1.12 0
vertex 1.98 -1.12 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.3 -0.8 -0.35
vertex 1.98 -0.8 -0.35
vertex 1.98 -0.8 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.3 -0.8 -0.35
vertex 1.98 -0.8 0
vertex 2.3 -0.8 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.98 -0.8 -0.35
vertex 1.98 -1.12 -0.35
vertex 1.98 -1.12 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.98 -0.8 -0.35
vertex 1.98 -1.12 0
vertex 1.98 -0.8 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.3 -1.12 -0.35
vertex 2.3 -0.8 -0.35
vertex 2.3 -0.8 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.3 -1.12 -0.35
vertex 2.3 -0.8 0
vertex 2.3 -1.12 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.26 -0.76 0
vertex 1.58 -0.76 0
vertex 1.58 -0.44 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.26 -0.76 0
vertex 1.58 -0.44 0
vertex 1.26 -0.44 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.26 -0.44 -0.35
vertex 1.58 -0.44 -0.35
vertex 1.58 -0.76 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.26 -0.44 -0.35
vertex 1.58 -0.76 -0.35
vertex 1.26 -0.76 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.26 -0.76 -0.35
vertex 1.58 -0.76 -0.35
vertex 1.58 -0.76 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.26 -0.76 -0.35
vertex 1.58 -0.76 0
vertex 1.26 -0.76 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.58 -0.44 -0.35
vertex 1.26 -0.44 -0.35
vertex 1.26 -0.44 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.58 -0.44 -0.35
vertex 1.26 -0.44 0
vertex 1.58 -0.44 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.26 -0.44 -0.35
vertex 1.26 -0.76 -0.35
vertex 1.26 -0.76 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.26 -0.44 -0.35
vertex 1.26 -0.76 0
vertex 1.26 -0.44 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.58 -0.76 -0.35
vertex 1.58 -0.44 -0.35
vertex 1.58 -0.44 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.58 -0.76 -0.35
vertex 1.58 -0.44 0
vertex 1.58 -0.76 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.98 -0.76 0
vertex 2.3 -0.76 0
vertex 2.3 -0.44 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.98 -0.76 0
vertex 2.3 -0.44 0
vertex 1.98 -0.44 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.98 -0.44 -0.35
vertex 2.3 -0.44 -0.35
vertex 2.3 -0.76 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.98 -0.44 -0.35
vertex 2.3 -0.76 -0.35
vertex 1.98 -0.76 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.98 -0.76 -0.35
vertex 2.3 -0.76 -0.35
vertex 2.3 -0.76 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.98 -0.76 -0.35
vertex 2.3 -0.76 0
vertex 1.98 -0.76 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.3 -0.44 -0.35
vertex 1.98 -0.44 -0.35
vertex 1.98 -0.44 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.3 -0.44 -0.35
vertex 1.98 -0.44 0
vertex 2.3 -0.44 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.98 -0.44 -0.35
vertex 1.98 -0.76 -0.35
vertex 1.98 -0.76 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.98 -0.44 -0.35
vertex 1.98 -0.76 0
vertex 1.98 -0.44 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.3 -0.76 -0.35
vertex 2.3 -0.44 -0.35
vertex 2.3 -0.44 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.3 -0.76 -0.35
vertex 2.3 -0.44 0
vertex 2.3 -0.76 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.7 -2.2 0
vertex 3.02 -2.2 0
vertex 3.02 -1.88 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.7 -2.2 0
vertex 3.02 -1.88 0
vertex 2.7 -1.88 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.7 -1.88 -0.35
vertex 3.02 -1.88 -0.35
vertex 3.02 -2.2 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.7 -1.88 -0.35
vertex 3.02 -2.2 -0.35
vertex 2.7 -2.2 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.7 -2.2 -0.35
vertex 3.02 -2.2 -0.35
vertex 3.02 -2.2 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.7 -2.2 -0.35
vertex 3.02 -2.2 0
vertex 2.7 -2.2 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.02 -1.88 -0.35
vertex 2.7 -1.88 -0.35
vertex 2.7 -1.88 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.02 -1.88 -0.35
vertex 2.7 -1.88 0
vertex 3.02 -1.88 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.7 -1.88 -0.35
vertex 2.7 -2.2 -0.35
vertex 2.7 -2.2 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.7 -1.88 -0.35
vertex 2.7 -2.2 0
vertex 2.7 -1.88 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.02 -2.2 -0.35
vertex 3.02 -1.88 -0.35
vertex 3.02 -1.88 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.02 -2.2 -0.35
vertex 3.02 -1.88 0
vertex 3.02 -2.2 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.06 -2.2 0
vertex 3.38 -2.2 0
vertex 3.38 -1.88 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.06 -2.2 0
vertex 3.38 -1.88 0
vertex 3.06 -1.88 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.06 -1.88 -0.35
vertex 3.38 -1.88 -0.35
vertex 3.38 -2.2 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.06 -1.88 -0.35
vertex 3.38 -2.2 -0.35
vertex 3.06 -2.2 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.06 -2.2 -0.35
vertex 3.38 -2.2 -0.35
vertex 3.38 -2.2 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.06 -2.2 -0.35
vertex 3.38 -2.2 0
vertex 3.06 -2.2 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.38 -1.88 -0.35
vertex 3.06 -1.88 -0.35
vertex 3.06 -1.88 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.38 -1.88 -0.35
vertex 3.06 -1.88 0
vertex 3.38 -1.88 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3.06 -1.88 -0.35
vertex 3.06 -2.2 -0.35
vertex 3.06 -2.2 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3.06 -1.88 -0.35
vertex 3.06 -2.2 0
vertex 3.06 -1.88 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.38 -2.2 -0.35
vertex 3.38 -1.88 -0.35
vertex 3.38 -1.88 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.38 -2.2 -0.35
vertex 3.38 -1.88 0
vertex 3.38 -2.2 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.7 -1.84 0
vertex 3.02 -1.84 0
vertex 3.02 -1.52 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.7 -1.84 0
vertex 3.02 -1.52 0
vertex 2.7 -1.52 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.7 -1.52 -0.35
vertex 3.02 -1.52 -0.35
vertex 3.02 -1.84 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.7 -1.52 -0.35
vertex 3.02 -1.84 -0.35
vertex 2.7 -1.84 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.7 -1.84 -0.35
vertex 3.02 -1.84 -0.35
vertex 3.02 -1.84 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.7 -1.84 -0.35
vertex 3.02 -1.84 0
vertex 2.7 -1.84 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.02 -1.52 -0.35
vertex 2.7 -1.52 -0.35
vertex 2.7 -1.52 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.02 -1.52 -0.35
vertex 2.7 -1.52 0
vertex 3.02 -1.52 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.7 -1.52 -0.35
vertex 2.7 -1.84 -0.35
vertex 2.7 -1.84 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.7 -1.52 -0.35
vertex 2.7 -1.84 0
vertex 2.7 -1.52 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.02 -1.84 -0.35
vertex 3.02 -1.52 -0.35
vertex 3.02 -1.52 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.02 -1.84 -0.35
vertex 3.02 -1.52 0
vertex 3.02 -1.84 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.42 -1.84 0
vertex 3.74 -1.84 0
vertex 3.74 -1.52 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.42 -1.84 0
vertex 3.74 -1.52 0
vertex 3.42 -1.52 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.42 -1.52 -0.35
vertex 3.74 -1.52 -0.35
vertex 3.74 -1.84 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.42 -1.52 -0.35
vertex 3.74 -1.84 -0.35
vertex 3.42 -1.84 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.42 -1.84 -0.35
vertex 3.74 -1.84 -0.35
vertex 3.74 -1.84 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.42 -1.84 -0.35
vertex 3.74 -1.84 0
vertex 3.42 -1.84 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.74 -1.52 -0.35
vertex 3.42 -1.52 -0.35
vertex 3.42 -1.52 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.74 -1.52 -0.35
vertex 3.42 -1.52 0
vertex 3.74 -1.52 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3.42 -1.52 -0.35
vertex 3.42 -1.84 -0.35
vertex 3.42 -1.84 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3.42 -1.52 -0.35
vertex 3.42 -1.84 0
vertex 3.42 -1.52 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.74 -1.84 -0.35
vertex 3.74 -1.52 -0.35
vertex 3.74 -1.52 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.74 -1.84 -0.35
vertex 3.74 -1.52 0
vertex 3.74 -1.84 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.7 -1.48 0
vertex 3.02 -1.48 0
vertex 3.02 -1.16 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.7 -1.48 0
vertex 3.02 -1.16 0
vertex 2.7 -1.16 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.7 -1.16 -0.35
vertex 3.02 -1.16 -0.35
vertex 3.02 -1.48 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.7 -1.16 -0.35
vertex 3.02 -1.48 -0.35
vertex 2.7 -1.48 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.7 -1.48 -0.35
vertex 3.02 -1.48 -0.35
vertex 3.02 -1.48 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.7 -1.48 -0.35
vertex 3.02 -1.48 0
vertex 2.7 -1.48 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.02 -1.16 -0.35
vertex 2.7 -1.16 -0.35
vertex 2.7 -1.16 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.02 -1.16 -0.35
vertex 2.7 -1.16 0
vertex 3.02 -1.16 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.7 -1.16 -0.35
vertex 2.7 -1.48 -0.35
vertex 2.7 -1.48 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.7 -1.16 -0.35
vertex 2.7 -1.48 0
vertex 2.7 -1.16 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.02 -1.48 -0.35
vertex 3.02 -1.16 -0.35
vertex 3.02 -1.16 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.02 -1.48 -0.35
vertex 3.02 -1.16 0
vertex 3.02 -1.48 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.42 -1.48 0
vertex 3.74 -1.48 0
vertex 3.74 -1.16 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.42 -1.48 0
vertex 3.74 -1.16 0
vertex 3.42 -1.16 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.42 -1.16 -0.35
vertex 3.74 -1.16 -0.35
vertex 3.74 -1.48 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.42 -1.16 -0.35
vertex 3.74 -1.48 -0.35
vertex 3.42 -1.48 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.42 -1.48 -0.35
vertex 3.74 -1.48 -0.35
vertex 3.74 -1.48 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.42 -1.48 -0.35
vertex 3.74 -1.48 0
vertex 3.42 -1.48 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.74 -1.16 -0.35
vertex 3.42 -1.16 -0.35
vertex 3.42 -1.16 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.74 -1.16 -0.35
vertex 3.42 -1.16 0
vertex 3.74 -1.16 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3.42 -1.16 -0.35
vertex 3.42 -1.48 -0.35
vertex 3.42 -1.48 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3.42 -1.16 -0.35
vertex 3.42 -1.48 0
vertex 3.42 -1.16 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.74 -1.48 -0.35
vertex 3.74 -1.16 -0.35
vertex 3.74 -1.16 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.74 -1.48 -0.35
vertex 3.74 -1.16 0
vertex 3.74 -1.48 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.7 -1.12 0
vertex 3.02 -1.12 0
vertex 3.02 -0.8 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.7 -1.12 0
vertex 3.02 -0.8 0
vertex 2.7 -0.8 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.7 -0.8 -0.35
vertex 3.02 -0.8 -0.35
vertex 3.02 -1.12 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.7 -0.8 -0.35
vertex 3.02 -1.12 -0.35
vertex 2.7 -1.12 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.7 -1.12 -0.35
vertex 3.02 -1.12 -0.35
vertex 3.02 -1.12 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.7 -1.12 -0.35
vertex 3.02 -1.12 0
vertex 2.7 -1.12 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.02 -0.8 -0.35
vertex 2.7 -0.8 -0.35
vertex 2.7 -0.8 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.02 -0.8 -0.35
vertex 2.7 -0.8 0
vertex 3.02 -0.8 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.7 -0.8 -0.35
vertex 2.7 -1.12 -0.35
vertex 2.7 -1.12 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.7 -0.8 -0.35
vertex 2.7 -1.12 0
vertex 2.7 -0.8 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.02 -1.12 -0.35
vertex 3.02 -0.8 -0.35
vertex 3.02 -0.8 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.02 -1.12 -0.35
vertex 3.02 -0.8 0
vertex 3.02 -1.12 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.42 -1.12 0
vertex 3.74 -1.12 0
vertex 3.74 -0.8 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.42 -1.12 0
vertex 3.74 -0.8 0
vertex 3.42 -0.8 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.42 -0.8 -0.35
vertex 3.74 -0.8 -0.35
vertex 3.74 -1.12 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.42 -0.8 -0.35
vertex 3.74 -1.12 -0.35
vertex 3.42 -1.12 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.42 -1.12 -0.35
vertex 3.74 -1.12 -0.35
vertex 3.74 -1.12 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.42 -1.12 -0.35
vertex 3.74 -1.12 0
vertex 3.42 -1.12 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.74 -0.8 -0.35
vertex 3.42 -0.8 -0.35
vertex 3.42 -0.8 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.74 -0.8 -0.35
vertex 3.42 -0.8 0
vertex 3.74 -0.8 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3.42 -0.8 -0.35
vertex 3.42 -1.12 -0.35
vertex 3.42 -1.12 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3.42 -0.8 -0.35
vertex 3.42 -1.12 0
vertex 3.42 -0.8 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.74 -1.12 -0.35
vertex 3.74 -0.8 -0.35
vertex 3.74 -0.8 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.74 -1.12 -0.35
vertex 3.74 -0.8 0
vertex 3.74 -1.12 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.7 -0.76 0
vertex 3.02 -0.76 0
vertex 3.02 -0.44 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.7 -0.76 0
vertex 3.02 -0.44 0
vertex 2.7 -0.44 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.7 -0.44 -0.35
vertex 3.02 -0.44 -0.35
vertex 3.02 -0.76 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.7 -0.44 -0.35
vertex 3.02 -0.76 -0.35
vertex 2.7 -0.76 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.7 -0.76 -0.35
vertex 3.02 -0.76 -0.35
vertex 3.02 -0.76 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.7 -0.76 -0.35
vertex 3.02 -0.76 0
vertex 2.7 -0.76 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.02 -0.44 -0.35
vertex 2.7 -0.44 -0.35
vertex 2.7 -0.44 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.02 -0.44 -0.35
vertex 2.7 -0.44 0
vertex 3.02 -0.44 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.7 -0.44 -0.35
vertex 2.7 -0.76 -0.35
vertex 2.7 -0.76 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.7 -0.44 -0.35
vertex 2.7 -0.76 0
vertex 2.7 -0.44 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.02 -0.76 -0.35
vertex 3.02 -0.44 -0.35
vertex 3.02 -0.44 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.02 -0.76 -0.35
vertex 3.02 -0.44 0
vertex 3.02 -0.76 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.06 -0.76 0
vertex 3.38 -0.76 0
vertex 3.38 -0.44 0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.06 -0.76 0
vertex 3.38 -0.44 0
vertex 3.06 -0.44 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.06 -0.44 -0.35
vertex 3.38 -0.44 -0.35
vertex 3.38 -0.76 -0.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.06 -0.44 -0.35
vertex 3.38 -0.76 -0.35
vertex 3.06 -0.76 -0.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.06 -0.76 -0.35
vertex 3.38 -0.76 -0.35
vertex 3.38 -0.76 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.06 -0.76 -0.35
vertex 3.38 -0.76 0
vertex 3.06 -0.76 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.38 -0.44 -0.35
vertex 3.06 -0.44 -0.35
vertex 3.06 -0.44 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.38 -0.44 -0.35
vertex 3.06 -0.44 0
vertex 3.38 -0.44 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3.06 -0.44 -0.35
vertex 3.06 -0.76 -0.35
vertex 3.06 -0.76 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3.06 -0.44 -0.35
vertex 3.06 -0.76 0
vertex 3.06 -0.44 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.38 -0.76 -0.35
vertex 3.38 -0.44 -0.35
vertex 3.38 -0.44 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.38 -0.76 -0.35
vertex 3.38 -0.44 0
vertex 3.38 -0.76 0
endloop
endfacet
endsolid room02
```

</details>

<details name="corridor">
<summary><b>ROOM 03 // TURN AROUND — (Do not open this room)</b></summary>

```stl
solid room03
facet normal -0.12 -0.1 0.99
outer loop
vertex -2.91 -1.94 6.01
vertex 2.16 -1.94 6.62
vertex 2.1 2.63 7.07
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex -2.91 -1.94 6.01
vertex 2.1 2.63 7.07
vertex -2.96 2.63 6.46
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex -2.7 2.85 4.28
vertex 2.36 2.85 4.89
vertex 2.42 -1.72 4.44
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex -2.7 2.85 4.28
vertex 2.42 -1.72 4.44
vertex -2.64 -1.72 3.83
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex -2.64 -1.72 3.83
vertex 2.42 -1.72 4.44
vertex 2.16 -1.94 6.62
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex -2.64 -1.72 3.83
vertex 2.16 -1.94 6.62
vertex -2.91 -1.94 6.01
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex 2.36 2.85 4.89
vertex -2.7 2.85 4.28
vertex -2.96 2.63 6.46
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex 2.36 2.85 4.89
vertex -2.96 2.63 6.46
vertex 2.1 2.63 7.07
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -2.7 2.85 4.28
vertex -2.64 -1.72 3.83
vertex -2.91 -1.94 6.01
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -2.7 2.85 4.28
vertex -2.91 -1.94 6.01
vertex -2.96 2.63 6.46
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 2.42 -1.72 4.44
vertex 2.36 2.85 4.89
vertex 2.1 2.63 7.07
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 2.42 -1.72 4.44
vertex 2.1 2.63 7.07
vertex 2.16 -1.94 6.62
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex -2.61 0.24 4.97
vertex 2.11 0.24 5.54
vertex 2.09 2.6 5.78
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex -2.61 0.24 4.97
vertex 2.09 2.6 5.78
vertex -2.64 2.6 5.21
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex -2.11 3.05 0.84
vertex 2.61 3.05 1.41
vertex 2.64 0.68 1.18
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex -2.11 3.05 0.84
vertex 2.64 0.68 1.18
vertex -2.08 0.68 0.61
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex -2.08 0.68 0.61
vertex 2.64 0.68 1.18
vertex 2.11 0.24 5.54
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex -2.08 0.68 0.61
vertex 2.11 0.24 5.54
vertex -2.61 0.24 4.97
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex 2.61 3.05 1.41
vertex -2.11 3.05 0.84
vertex -2.64 2.6 5.21
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex 2.61 3.05 1.41
vertex -2.64 2.6 5.21
vertex 2.09 2.6 5.78
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -2.11 3.05 0.84
vertex -2.08 0.68 0.61
vertex -2.61 0.24 4.97
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -2.11 3.05 0.84
vertex -2.61 0.24 4.97
vertex -2.64 2.6 5.21
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 2.64 0.68 1.18
vertex 2.61 3.05 1.41
vertex 2.09 2.6 5.78
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 2.64 0.68 1.18
vertex 2.09 2.6 5.78
vertex 2.11 0.24 5.54
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex -2.77 -1.71 4.59
vertex -1.82 -1.71 4.7
vertex -1.86 1.34 5
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex -2.77 -1.71 4.59
vertex -1.86 1.34 5
vertex -2.81 1.34 4.89
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex -2.4 1.68 1.53
vertex -1.46 1.68 1.64
vertex -1.42 -1.37 1.34
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex -2.4 1.68 1.53
vertex -1.42 -1.37 1.34
vertex -2.36 -1.37 1.23
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex -2.36 -1.37 1.23
vertex -1.42 -1.37 1.34
vertex -1.82 -1.71 4.7
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex -2.36 -1.37 1.23
vertex -1.82 -1.71 4.7
vertex -2.77 -1.71 4.59
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex -1.46 1.68 1.64
vertex -2.4 1.68 1.53
vertex -2.81 1.34 4.89
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex -1.46 1.68 1.64
vertex -2.81 1.34 4.89
vertex -1.86 1.34 5
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -2.4 1.68 1.53
vertex -2.36 -1.37 1.23
vertex -2.77 -1.71 4.59
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -2.4 1.68 1.53
vertex -2.77 -1.71 4.59
vertex -2.81 1.34 4.89
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex -1.42 -1.37 1.34
vertex -1.46 1.68 1.64
vertex -1.86 1.34 5
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex -1.42 -1.37 1.34
vertex -1.86 1.34 5
vertex -1.82 -1.71 4.7
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex 1.42 -1.71 5.09
vertex 2.36 -1.71 5.2
vertex 2.32 1.34 5.51
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex 1.42 -1.71 5.09
vertex 2.32 1.34 5.51
vertex 1.38 1.34 5.39
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex 1.78 1.68 2.04
vertex 2.73 1.68 2.15
vertex 2.77 -1.37 1.85
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex 1.78 1.68 2.04
vertex 2.77 -1.37 1.85
vertex 1.82 -1.37 1.73
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex 1.82 -1.37 1.73
vertex 2.77 -1.37 1.85
vertex 2.36 -1.71 5.2
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex 1.82 -1.37 1.73
vertex 2.36 -1.71 5.2
vertex 1.42 -1.71 5.09
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex 2.73 1.68 2.15
vertex 1.78 1.68 2.04
vertex 1.38 1.34 5.39
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex 2.73 1.68 2.15
vertex 1.38 1.34 5.39
vertex 2.32 1.34 5.51
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 1.78 1.68 2.04
vertex 1.82 -1.37 1.73
vertex 1.42 -1.71 5.09
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 1.78 1.68 2.04
vertex 1.42 -1.71 5.09
vertex 1.38 1.34 5.39
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 2.77 -1.37 1.85
vertex 2.73 1.68 2.15
vertex 2.32 1.34 5.51
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 2.77 -1.37 1.85
vertex 2.32 1.34 5.51
vertex 2.36 -1.71 5.2
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex -0.54 -2.04 4.56
vertex 0.2 -2.04 4.65
vertex 0.17 0.5 4.91
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex -0.54 -2.04 4.56
vertex 0.17 0.5 4.91
vertex -0.57 0.5 4.82
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex -0.31 0.72 2.63
vertex 0.43 0.72 2.72
vertex 0.46 -1.82 2.47
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex -0.31 0.72 2.63
vertex 0.46 -1.82 2.47
vertex -0.28 -1.82 2.38
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex -0.28 -1.82 2.38
vertex 0.46 -1.82 2.47
vertex 0.2 -2.04 4.65
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex -0.28 -1.82 2.38
vertex 0.2 -2.04 4.65
vertex -0.54 -2.04 4.56
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex 0.43 0.72 2.72
vertex -0.31 0.72 2.63
vertex -0.57 0.5 4.82
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex 0.43 0.72 2.72
vertex -0.57 0.5 4.82
vertex 0.17 0.5 4.91
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -0.31 0.72 2.63
vertex -0.28 -1.82 2.38
vertex -0.54 -2.04 4.56
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -0.31 0.72 2.63
vertex -0.54 -2.04 4.56
vertex -0.57 0.5 4.82
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.46 -1.82 2.47
vertex 0.43 0.72 2.72
vertex 0.17 0.5 4.91
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.46 -1.82 2.47
vertex 0.17 0.5 4.91
vertex 0.2 -2.04 4.65
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex -2.29 -1.57 2.42
vertex -0.43 -1.57 2.65
vertex -0.45 -0.05 2.8
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex -2.29 -1.57 2.42
vertex -0.45 -0.05 2.8
vertex -2.3 -0.05 2.57
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex -2.21 0.03 1.77
vertex -0.35 0.03 1.99
vertex -0.33 -1.49 1.84
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex -2.21 0.03 1.77
vertex -0.33 -1.49 1.84
vertex -2.19 -1.49 1.62
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex -2.19 -1.49 1.62
vertex -0.33 -1.49 1.84
vertex -0.43 -1.57 2.65
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex -2.19 -1.49 1.62
vertex -0.43 -1.57 2.65
vertex -2.29 -1.57 2.42
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex -0.35 0.03 1.99
vertex -2.21 0.03 1.77
vertex -2.3 -0.05 2.57
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex -0.35 0.03 1.99
vertex -2.3 -0.05 2.57
vertex -0.45 -0.05 2.8
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -2.21 0.03 1.77
vertex -2.19 -1.49 1.62
vertex -2.29 -1.57 2.42
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -2.21 0.03 1.77
vertex -2.29 -1.57 2.42
vertex -2.3 -0.05 2.57
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex -0.33 -1.49 1.84
vertex -0.35 0.03 1.99
vertex -0.45 -0.05 2.8
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex -0.33 -1.49 1.84
vertex -0.45 -0.05 2.8
vertex -0.43 -1.57 2.65
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex 0.55 -1.57 2.76
vertex 2.41 -1.57 2.99
vertex 2.39 -0.05 3.14
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex 0.55 -1.57 2.76
vertex 2.39 -0.05 3.14
vertex 0.53 -0.05 2.91
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex 0.63 0.03 2.11
vertex 2.48 0.03 2.33
vertex 2.5 -1.49 2.18
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex 0.63 0.03 2.11
vertex 2.5 -1.49 2.18
vertex 0.65 -1.49 1.96
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex 0.65 -1.49 1.96
vertex 2.5 -1.49 2.18
vertex 2.41 -1.57 2.99
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex 0.65 -1.49 1.96
vertex 2.41 -1.57 2.99
vertex 0.55 -1.57 2.76
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex 2.48 0.03 2.33
vertex 0.63 0.03 2.11
vertex 0.53 -0.05 2.91
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex 2.48 0.03 2.33
vertex 0.53 -0.05 2.91
vertex 2.39 -0.05 3.14
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 0.63 0.03 2.11
vertex 0.65 -1.49 1.96
vertex 0.55 -1.57 2.76
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 0.63 0.03 2.11
vertex 0.55 -1.57 2.76
vertex 0.53 -0.05 2.91
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 2.5 -1.49 2.18
vertex 2.48 0.03 2.33
vertex 2.39 -0.05 3.14
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 2.5 -1.49 2.18
vertex 2.39 -0.05 3.14
vertex 2.41 -1.57 2.99
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex -1.47 -0.14 3.73
vertex -1 -0.14 3.79
vertex -1 0.33 3.84
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex -1.47 -0.14 3.73
vertex -1 0.33 3.84
vertex -1.47 0.33 3.78
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex -1.42 0.38 3.31
vertex -0.94 0.38 3.37
vertex -0.94 -0.09 3.32
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex -1.42 0.38 3.31
vertex -0.94 -0.09 3.32
vertex -1.41 -0.09 3.26
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex -1.41 -0.09 3.26
vertex -0.94 -0.09 3.32
vertex -1 -0.14 3.79
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex -1.41 -0.09 3.26
vertex -1 -0.14 3.79
vertex -1.47 -0.14 3.73
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex -0.94 0.38 3.37
vertex -1.42 0.38 3.31
vertex -1.47 0.33 3.78
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex -0.94 0.38 3.37
vertex -1.47 0.33 3.78
vertex -1 0.33 3.84
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -1.42 0.38 3.31
vertex -1.41 -0.09 3.26
vertex -1.47 -0.14 3.73
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -1.42 0.38 3.31
vertex -1.47 -0.14 3.73
vertex -1.47 0.33 3.78
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex -0.94 -0.09 3.32
vertex -0.94 0.38 3.37
vertex -1 0.33 3.84
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex -0.94 -0.09 3.32
vertex -1 0.33 3.84
vertex -1 -0.14 3.79
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex 0.83 -0.14 4.01
vertex 1.3 -0.14 4.07
vertex 1.29 0.33 4.11
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex 0.83 -0.14 4.01
vertex 1.29 0.33 4.11
vertex 0.82 0.33 4.06
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex 0.88 0.38 3.59
vertex 1.35 0.38 3.64
vertex 1.36 -0.09 3.6
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex 0.88 0.38 3.59
vertex 1.36 -0.09 3.6
vertex 0.88 -0.09 3.54
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex 0.88 -0.09 3.54
vertex 1.36 -0.09 3.6
vertex 1.3 -0.14 4.07
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex 0.88 -0.09 3.54
vertex 1.3 -0.14 4.07
vertex 0.83 -0.14 4.01
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex 1.35 0.38 3.64
vertex 0.88 0.38 3.59
vertex 0.82 0.33 4.06
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex 1.35 0.38 3.64
vertex 0.82 0.33 4.06
vertex 1.29 0.33 4.11
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 0.88 0.38 3.59
vertex 0.88 -0.09 3.54
vertex 0.83 -0.14 4.01
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 0.88 0.38 3.59
vertex 0.83 -0.14 4.01
vertex 0.82 0.33 4.06
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 1.36 -0.09 3.6
vertex 1.35 0.38 3.64
vertex 1.29 0.33 4.11
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 1.36 -0.09 3.6
vertex 1.29 0.33 4.11
vertex 1.3 -0.14 4.07
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex -1.47 -1.71 0.48
vertex 2.07 -1.71 0.9
vertex 2.04 1.16 1.19
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex -1.47 -1.71 0.48
vertex 2.04 1.16 1.19
vertex -1.5 1.16 0.76
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex -1.4 1.25 -0.11
vertex 2.15 1.25 0.32
vertex 2.18 -1.62 0.03
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex -1.4 1.25 -0.11
vertex 2.18 -1.62 0.03
vertex -1.36 -1.62 -0.4
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex -1.36 -1.62 -0.4
vertex 2.18 -1.62 0.03
vertex 2.07 -1.71 0.9
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex -1.36 -1.62 -0.4
vertex 2.07 -1.71 0.9
vertex -1.47 -1.71 0.48
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex 2.15 1.25 0.32
vertex -1.4 1.25 -0.11
vertex -1.5 1.16 0.76
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex 2.15 1.25 0.32
vertex -1.5 1.16 0.76
vertex 2.04 1.16 1.19
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -1.4 1.25 -0.11
vertex -1.36 -1.62 -0.4
vertex -1.47 -1.71 0.48
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -1.4 1.25 -0.11
vertex -1.47 -1.71 0.48
vertex -1.5 1.16 0.76
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 2.18 -1.62 0.03
vertex 2.15 1.25 0.32
vertex 2.04 1.16 1.19
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 2.18 -1.62 0.03
vertex 2.04 1.16 1.19
vertex 2.07 -1.71 0.9
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex -1.77 -0.67 1.97
vertex -1.09 -0.67 2.05
vertex -1.12 1.19 2.24
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex -1.77 -0.67 1.97
vertex -1.12 1.19 2.24
vertex -1.79 1.19 2.16
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex -1.57 1.38 0.31
vertex -0.89 1.38 0.39
vertex -0.87 -0.48 0.21
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex -1.57 1.38 0.31
vertex -0.87 -0.48 0.21
vertex -1.55 -0.48 0.13
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex -1.55 -0.48 0.13
vertex -0.87 -0.48 0.21
vertex -1.09 -0.67 2.05
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex -1.55 -0.48 0.13
vertex -1.09 -0.67 2.05
vertex -1.77 -0.67 1.97
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex -0.89 1.38 0.39
vertex -1.57 1.38 0.31
vertex -1.79 1.19 2.16
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex -0.89 1.38 0.39
vertex -1.79 1.19 2.16
vertex -1.12 1.19 2.24
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -1.57 1.38 0.31
vertex -1.55 -0.48 0.13
vertex -1.77 -0.67 1.97
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -1.57 1.38 0.31
vertex -1.77 -0.67 1.97
vertex -1.79 1.19 2.16
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex -0.87 -0.48 0.21
vertex -0.89 1.38 0.39
vertex -1.12 1.19 2.24
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex -0.87 -0.48 0.21
vertex -1.12 1.19 2.24
vertex -1.09 -0.67 2.05
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex 1.34 -0.67 2.35
vertex 2.01 -0.67 2.43
vertex 1.99 1.19 2.61
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex 1.34 -0.67 2.35
vertex 1.99 1.19 2.61
vertex 1.31 1.19 2.53
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex 1.54 1.38 0.69
vertex 2.21 1.38 0.77
vertex 2.23 -0.48 0.58
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex 1.54 1.38 0.69
vertex 2.23 -0.48 0.58
vertex 1.56 -0.48 0.5
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex 1.56 -0.48 0.5
vertex 2.23 -0.48 0.58
vertex 2.01 -0.67 2.43
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex 1.56 -0.48 0.5
vertex 2.01 -0.67 2.43
vertex 1.34 -0.67 2.35
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex 2.21 1.38 0.77
vertex 1.54 1.38 0.69
vertex 1.31 1.19 2.53
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex 2.21 1.38 0.77
vertex 1.31 1.19 2.53
vertex 1.99 1.19 2.61
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 1.54 1.38 0.69
vertex 1.56 -0.48 0.5
vertex 1.34 -0.67 2.35
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 1.54 1.38 0.69
vertex 1.34 -0.67 2.35
vertex 1.31 1.19 2.53
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 2.23 -0.48 0.58
vertex 2.21 1.38 0.77
vertex 1.99 1.19 2.61
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 2.23 -0.48 0.58
vertex 1.99 1.19 2.61
vertex 2.01 -0.67 2.43
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex -1.16 -1.26 2
vertex -0.89 -1.26 2.04
vertex -0.89 -0.86 2.08
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex -1.16 -1.26 2
vertex -0.89 -0.86 2.08
vertex -1.16 -0.86 2.04
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex -1.09 -0.79 1.44
vertex -0.82 -0.79 1.47
vertex -0.81 -1.2 1.43
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex -1.09 -0.79 1.44
vertex -0.81 -1.2 1.43
vertex -1.08 -1.2 1.4
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex -1.08 -1.2 1.4
vertex -0.81 -1.2 1.43
vertex -0.89 -1.26 2.04
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex -1.08 -1.2 1.4
vertex -0.89 -1.26 2.04
vertex -1.16 -1.26 2
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex -0.82 -0.79 1.47
vertex -1.09 -0.79 1.44
vertex -1.16 -0.86 2.04
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex -0.82 -0.79 1.47
vertex -1.16 -0.86 2.04
vertex -0.89 -0.86 2.08
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -1.09 -0.79 1.44
vertex -1.08 -1.2 1.4
vertex -1.16 -1.26 2
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -1.09 -0.79 1.44
vertex -1.16 -1.26 2
vertex -1.16 -0.86 2.04
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex -0.81 -1.2 1.43
vertex -0.82 -0.79 1.47
vertex -0.89 -0.86 2.08
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex -0.81 -1.2 1.43
vertex -0.89 -0.86 2.08
vertex -0.89 -1.26 2.04
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex -0.9 -1.09 0.99
vertex -0.63 -1.09 1.02
vertex -0.63 -0.68 1.06
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex -0.9 -1.09 0.99
vertex -0.63 -0.68 1.06
vertex -0.9 -0.68 1.03
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex -0.84 -0.63 0.49
vertex -0.57 -0.63 0.52
vertex -0.56 -1.03 0.48
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex -0.84 -0.63 0.49
vertex -0.56 -1.03 0.48
vertex -0.83 -1.03 0.45
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex -0.83 -1.03 0.45
vertex -0.56 -1.03 0.48
vertex -0.63 -1.09 1.02
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex -0.83 -1.03 0.45
vertex -0.63 -1.09 1.02
vertex -0.9 -1.09 0.99
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex -0.57 -0.63 0.52
vertex -0.84 -0.63 0.49
vertex -0.9 -0.68 1.03
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex -0.57 -0.63 0.52
vertex -0.9 -0.68 1.03
vertex -0.63 -0.68 1.06
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -0.84 -0.63 0.49
vertex -0.83 -1.03 0.45
vertex -0.9 -1.09 0.99
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -0.84 -0.63 0.49
vertex -0.9 -1.09 0.99
vertex -0.9 -0.68 1.03
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex -0.56 -1.03 0.48
vertex -0.57 -0.63 0.52
vertex -0.63 -0.68 1.06
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex -0.56 -1.03 0.48
vertex -0.63 -0.68 1.06
vertex -0.63 -1.09 1.02
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex -0.58 -1.26 2.07
vertex -0.31 -1.26 2.11
vertex -0.32 -0.86 2.15
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex -0.58 -1.26 2.07
vertex -0.32 -0.86 2.15
vertex -0.59 -0.86 2.11
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex -0.52 -0.79 1.51
vertex -0.25 -0.79 1.54
vertex -0.24 -1.2 1.5
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex -0.52 -0.79 1.51
vertex -0.24 -1.2 1.5
vertex -0.51 -1.2 1.47
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex -0.51 -1.2 1.47
vertex -0.24 -1.2 1.5
vertex -0.31 -1.26 2.11
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex -0.51 -1.2 1.47
vertex -0.31 -1.26 2.11
vertex -0.58 -1.26 2.07
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex -0.25 -0.79 1.54
vertex -0.52 -0.79 1.51
vertex -0.59 -0.86 2.11
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex -0.25 -0.79 1.54
vertex -0.59 -0.86 2.11
vertex -0.32 -0.86 2.15
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -0.52 -0.79 1.51
vertex -0.51 -1.2 1.47
vertex -0.58 -1.26 2.07
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -0.52 -0.79 1.51
vertex -0.58 -1.26 2.07
vertex -0.59 -0.86 2.11
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex -0.24 -1.2 1.5
vertex -0.25 -0.79 1.54
vertex -0.32 -0.86 2.15
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex -0.24 -1.2 1.5
vertex -0.32 -0.86 2.15
vertex -0.31 -1.26 2.11
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex -0.32 -1.09 1.05
vertex -0.05 -1.09 1.09
vertex -0.06 -0.68 1.13
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex -0.32 -1.09 1.05
vertex -0.06 -0.68 1.13
vertex -0.33 -0.68 1.1
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex -0.26 -0.63 0.56
vertex 0.01 -0.63 0.59
vertex 0.01 -1.03 0.55
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex -0.26 -0.63 0.56
vertex 0.01 -1.03 0.55
vertex -0.26 -1.03 0.52
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex -0.26 -1.03 0.52
vertex 0.01 -1.03 0.55
vertex -0.05 -1.09 1.09
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex -0.26 -1.03 0.52
vertex -0.05 -1.09 1.09
vertex -0.32 -1.09 1.05
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex 0.01 -0.63 0.59
vertex -0.26 -0.63 0.56
vertex -0.33 -0.68 1.1
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex 0.01 -0.63 0.59
vertex -0.33 -0.68 1.1
vertex -0.06 -0.68 1.13
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -0.26 -0.63 0.56
vertex -0.26 -1.03 0.52
vertex -0.32 -1.09 1.05
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex -0.26 -0.63 0.56
vertex -0.32 -1.09 1.05
vertex -0.33 -0.68 1.1
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.01 -1.03 0.55
vertex 0.01 -0.63 0.59
vertex -0.06 -0.68 1.13
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.01 -1.03 0.55
vertex -0.06 -0.68 1.13
vertex -0.05 -1.09 1.09
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex -0.01 -1.26 2.14
vertex 0.26 -1.26 2.17
vertex 0.26 -0.86 2.22
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex -0.01 -1.26 2.14
vertex 0.26 -0.86 2.22
vertex -0.01 -0.86 2.18
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex 0.06 -0.79 1.58
vertex 0.33 -0.79 1.61
vertex 0.33 -1.2 1.57
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex 0.06 -0.79 1.58
vertex 0.33 -1.2 1.57
vertex 0.06 -1.2 1.54
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex 0.06 -1.2 1.54
vertex 0.33 -1.2 1.57
vertex 0.26 -1.26 2.17
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex 0.06 -1.2 1.54
vertex 0.26 -1.26 2.17
vertex -0.01 -1.26 2.14
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex 0.33 -0.79 1.61
vertex 0.06 -0.79 1.58
vertex -0.01 -0.86 2.18
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex 0.33 -0.79 1.61
vertex -0.01 -0.86 2.18
vertex 0.26 -0.86 2.22
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 0.06 -0.79 1.58
vertex 0.06 -1.2 1.54
vertex -0.01 -1.26 2.14
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 0.06 -0.79 1.58
vertex -0.01 -1.26 2.14
vertex -0.01 -0.86 2.18
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.33 -1.2 1.57
vertex 0.33 -0.79 1.61
vertex 0.26 -0.86 2.22
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.33 -1.2 1.57
vertex 0.26 -0.86 2.22
vertex 0.26 -1.26 2.17
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex 0.25 -1.09 1.12
vertex 0.52 -1.09 1.16
vertex 0.52 -0.68 1.2
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex 0.25 -1.09 1.12
vertex 0.52 -0.68 1.2
vertex 0.25 -0.68 1.16
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex 0.31 -0.63 0.63
vertex 0.58 -0.63 0.66
vertex 0.59 -1.03 0.62
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex 0.31 -0.63 0.63
vertex 0.59 -1.03 0.62
vertex 0.32 -1.03 0.59
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex 0.32 -1.03 0.59
vertex 0.59 -1.03 0.62
vertex 0.52 -1.09 1.16
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex 0.32 -1.03 0.59
vertex 0.52 -1.09 1.16
vertex 0.25 -1.09 1.12
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex 0.58 -0.63 0.66
vertex 0.31 -0.63 0.63
vertex 0.25 -0.68 1.16
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex 0.58 -0.63 0.66
vertex 0.25 -0.68 1.16
vertex 0.52 -0.68 1.2
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 0.31 -0.63 0.63
vertex 0.32 -1.03 0.59
vertex 0.25 -1.09 1.12
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 0.31 -0.63 0.63
vertex 0.25 -1.09 1.12
vertex 0.25 -0.68 1.16
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.59 -1.03 0.62
vertex 0.58 -0.63 0.66
vertex 0.52 -0.68 1.2
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.59 -1.03 0.62
vertex 0.52 -0.68 1.2
vertex 0.52 -1.09 1.16
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex 0.56 -1.26 2.21
vertex 0.83 -1.26 2.24
vertex 0.83 -0.86 2.28
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex 0.56 -1.26 2.21
vertex 0.83 -0.86 2.28
vertex 0.56 -0.86 2.25
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex 0.63 -0.79 1.65
vertex 0.9 -0.79 1.68
vertex 0.91 -1.2 1.64
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex 0.63 -0.79 1.65
vertex 0.91 -1.2 1.64
vertex 0.64 -1.2 1.61
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex 0.64 -1.2 1.61
vertex 0.91 -1.2 1.64
vertex 0.83 -1.26 2.24
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex 0.64 -1.2 1.61
vertex 0.83 -1.26 2.24
vertex 0.56 -1.26 2.21
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex 0.9 -0.79 1.68
vertex 0.63 -0.79 1.65
vertex 0.56 -0.86 2.25
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex 0.9 -0.79 1.68
vertex 0.56 -0.86 2.25
vertex 0.83 -0.86 2.28
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 0.63 -0.79 1.65
vertex 0.64 -1.2 1.61
vertex 0.56 -1.26 2.21
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 0.63 -0.79 1.65
vertex 0.56 -1.26 2.21
vertex 0.56 -0.86 2.25
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.91 -1.2 1.64
vertex 0.9 -0.79 1.68
vertex 0.83 -0.86 2.28
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 0.91 -1.2 1.64
vertex 0.83 -0.86 2.28
vertex 0.83 -1.26 2.24
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex 0.82 -1.09 1.19
vertex 1.09 -1.09 1.23
vertex 1.09 -0.68 1.27
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex 0.82 -1.09 1.19
vertex 1.09 -0.68 1.27
vertex 0.82 -0.68 1.23
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex 0.88 -0.63 0.7
vertex 1.15 -0.63 0.73
vertex 1.16 -1.03 0.69
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex 0.88 -0.63 0.7
vertex 1.16 -1.03 0.69
vertex 0.89 -1.03 0.66
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex 0.89 -1.03 0.66
vertex 1.16 -1.03 0.69
vertex 1.09 -1.09 1.23
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex 0.89 -1.03 0.66
vertex 1.09 -1.09 1.23
vertex 0.82 -1.09 1.19
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex 1.15 -0.63 0.73
vertex 0.88 -0.63 0.7
vertex 0.82 -0.68 1.23
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex 1.15 -0.63 0.73
vertex 0.82 -0.68 1.23
vertex 1.09 -0.68 1.27
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 0.88 -0.63 0.7
vertex 0.89 -1.03 0.66
vertex 0.82 -1.09 1.19
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 0.88 -0.63 0.7
vertex 0.82 -1.09 1.19
vertex 0.82 -0.68 1.23
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 1.16 -1.03 0.69
vertex 1.15 -0.63 0.73
vertex 1.09 -0.68 1.27
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 1.16 -1.03 0.69
vertex 1.09 -0.68 1.27
vertex 1.09 -1.09 1.23
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex 1.14 -1.26 2.28
vertex 1.41 -1.26 2.31
vertex 1.4 -0.86 2.35
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex 1.14 -1.26 2.28
vertex 1.4 -0.86 2.35
vertex 1.13 -0.86 2.32
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex 1.21 -0.79 1.72
vertex 1.48 -0.79 1.75
vertex 1.48 -1.2 1.71
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex 1.21 -0.79 1.72
vertex 1.48 -1.2 1.71
vertex 1.21 -1.2 1.68
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex 1.21 -1.2 1.68
vertex 1.48 -1.2 1.71
vertex 1.41 -1.26 2.31
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex 1.21 -1.2 1.68
vertex 1.41 -1.26 2.31
vertex 1.14 -1.26 2.28
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex 1.48 -0.79 1.75
vertex 1.21 -0.79 1.72
vertex 1.13 -0.86 2.32
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex 1.48 -0.79 1.75
vertex 1.13 -0.86 2.32
vertex 1.4 -0.86 2.35
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 1.21 -0.79 1.72
vertex 1.21 -1.2 1.68
vertex 1.14 -1.26 2.28
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 1.21 -0.79 1.72
vertex 1.14 -1.26 2.28
vertex 1.13 -0.86 2.32
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 1.48 -1.2 1.71
vertex 1.48 -0.79 1.75
vertex 1.4 -0.86 2.35
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 1.48 -1.2 1.71
vertex 1.4 -0.86 2.35
vertex 1.41 -1.26 2.31
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex 1.4 -1.09 1.26
vertex 1.67 -1.09 1.29
vertex 1.66 -0.68 1.34
endloop
endfacet
facet normal -0.12 -0.1 0.99
outer loop
vertex 1.4 -1.09 1.26
vertex 1.66 -0.68 1.34
vertex 1.39 -0.68 1.3
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex 1.46 -0.63 0.77
vertex 1.73 -0.63 0.8
vertex 1.73 -1.03 0.76
endloop
endfacet
facet normal 0.12 0.1 -0.99
outer loop
vertex 1.46 -0.63 0.77
vertex 1.73 -1.03 0.76
vertex 1.46 -1.03 0.72
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex 1.46 -1.03 0.72
vertex 1.73 -1.03 0.76
vertex 1.67 -1.09 1.29
endloop
endfacet
facet normal 0.01 -1 -0.1
outer loop
vertex 1.46 -1.03 0.72
vertex 1.67 -1.09 1.29
vertex 1.4 -1.09 1.26
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex 1.73 -0.63 0.8
vertex 1.46 -0.63 0.77
vertex 1.39 -0.68 1.3
endloop
endfacet
facet normal -0.01 1 0.1
outer loop
vertex 1.73 -0.63 0.8
vertex 1.39 -0.68 1.3
vertex 1.66 -0.68 1.34
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 1.46 -0.63 0.77
vertex 1.46 -1.03 0.72
vertex 1.4 -1.09 1.26
endloop
endfacet
facet normal -0.99 0 -0.12
outer loop
vertex 1.46 -0.63 0.77
vertex 1.4 -1.09 1.26
vertex 1.39 -0.68 1.3
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 1.73 -1.03 0.76
vertex 1.73 -0.63 0.8
vertex 1.66 -0.68 1.34
endloop
endfacet
facet normal 0.99 0 0.12
outer loop
vertex 1.73 -1.03 0.76
vertex 1.66 -0.68 1.34
vertex 1.67 -1.09 1.29
endloop
endfacet
facet normal -0.31 0.84 0.45
outer loop
vertex -6.32 -2.07 2.9
vertex -4.63 -1.45 2.9
vertex -4.71 -1.22 2.43
endloop
endfacet
facet normal -0.31 0.84 0.45
outer loop
vertex -6.32 -2.07 2.9
vertex -4.71 -1.22 2.43
vertex -6.4 -1.84 2.43
endloop
endfacet
facet normal 0.31 -0.84 -0.45
outer loop
vertex -5.77 -3.55 1.5
vertex -4.08 -2.93 1.5
vertex -4 -3.16 1.97
endloop
endfacet
facet normal 0.31 -0.84 -0.45
outer loop
vertex -5.77 -3.55 1.5
vertex -4 -3.16 1.97
vertex -5.69 -3.78 1.97
endloop
endfacet
facet normal 0.16 -0.43 0.89
outer loop
vertex -5.69 -3.78 1.97
vertex -4 -3.16 1.97
vertex -4.63 -1.45 2.9
endloop
endfacet
facet normal 0.16 -0.43 0.89
outer loop
vertex -5.69 -3.78 1.97
vertex -4.63 -1.45 2.9
vertex -6.32 -2.07 2.9
endloop
endfacet
facet normal -0.16 0.43 -0.89
outer loop
vertex -4.08 -2.93 1.5
vertex -5.77 -3.55 1.5
vertex -6.4 -1.84 2.43
endloop
endfacet
facet normal -0.16 0.43 -0.89
outer loop
vertex -4.08 -2.93 1.5
vertex -6.4 -1.84 2.43
vertex -4.71 -1.22 2.43
endloop
endfacet
facet normal -0.94 -0.34 0
outer loop
vertex -5.77 -3.55 1.5
vertex -5.69 -3.78 1.97
vertex -6.32 -2.07 2.9
endloop
endfacet
facet normal -0.94 -0.34 0
outer loop
vertex -5.77 -3.55 1.5
vertex -6.32 -2.07 2.9
vertex -6.4 -1.84 2.43
endloop
endfacet
facet normal 0.94 0.34 0
outer loop
vertex -4 -3.16 1.97
vertex -4.08 -2.93 1.5
vertex -4.71 -1.22 2.43
endloop
endfacet
facet normal 0.94 0.34 0
outer loop
vertex -4 -3.16 1.97
vertex -4.71 -1.22 2.43
vertex -4.63 -1.45 2.9
endloop
endfacet
facet normal 0.12 0.96 -0.26
outer loop
vertex -6.09 -2.03 2.53
vertex -6.32 -2.03 2.43
vertex -6.79 -1.65 3.61
endloop
endfacet
facet normal 0.12 0.96 -0.26
outer loop
vertex -6.09 -2.03 2.53
vertex -6.79 -1.65 3.61
vertex -6.61 -1.65 3.68
endloop
endfacet
facet normal -0.84 0.32 -0.43
outer loop
vertex -6.32 -2.03 2.43
vertex -6.43 -2.25 2.47
vertex -6.87 -1.83 3.64
endloop
endfacet
facet normal -0.84 0.32 -0.43
outer loop
vertex -6.32 -2.03 2.43
vertex -6.87 -1.83 3.64
vertex -6.79 -1.65 3.61
endloop
endfacet
facet normal -0.66 -0.75 0.03
outer loop
vertex -6.43 -2.25 2.47
vertex -6.26 -2.4 2.59
vertex -6.74 -1.94 3.73
endloop
endfacet
facet normal -0.66 -0.75 0.03
outer loop
vertex -6.43 -2.25 2.47
vertex -6.74 -1.94 3.73
vertex -6.87 -1.83 3.64
endloop
endfacet
facet normal 0.42 -0.77 0.48
outer loop
vertex -6.26 -2.4 2.59
vertex -6.05 -2.26 2.63
vertex -6.58 -1.83 3.76
endloop
endfacet
facet normal 0.42 -0.77 0.48
outer loop
vertex -6.26 -2.4 2.59
vertex -6.58 -1.83 3.76
vertex -6.74 -1.94 3.73
endloop
endfacet
facet normal 0.91 0.29 0.31
outer loop
vertex -6.05 -2.26 2.63
vertex -6.09 -2.03 2.53
vertex -6.61 -1.65 3.68
endloop
endfacet
facet normal 0.91 0.29 0.31
outer loop
vertex -6.05 -2.26 2.63
vertex -6.61 -1.65 3.68
vertex -6.58 -1.83 3.76
endloop
endfacet
facet normal 0.37 -0.31 -0.88
outer loop
vertex -6.09 -2.03 2.53
vertex -6.43 -2.25 2.47
vertex -6.32 -2.03 2.43
endloop
endfacet
facet normal -0.37 0.31 0.88
outer loop
vertex -6.61 -1.65 3.68
vertex -6.79 -1.65 3.61
vertex -6.87 -1.83 3.64
endloop
endfacet
facet normal 0.37 -0.31 -0.88
outer loop
vertex -6.09 -2.03 2.53
vertex -6.26 -2.4 2.59
vertex -6.43 -2.25 2.47
endloop
endfacet
facet normal -0.37 0.31 0.88
outer loop
vertex -6.61 -1.65 3.68
vertex -6.87 -1.83 3.64
vertex -6.74 -1.94 3.73
endloop
endfacet
facet normal 0.37 -0.31 -0.88
outer loop
vertex -6.09 -2.03 2.53
vertex -6.05 -2.26 2.63
vertex -6.26 -2.4 2.59
endloop
endfacet
facet normal -0.37 0.31 0.88
outer loop
vertex -6.61 -1.65 3.68
vertex -6.74 -1.94 3.73
vertex -6.58 -1.83 3.76
endloop
endfacet
facet normal -0.15 0.88 -0.45
outer loop
vertex -6.66 -1.62 3.68
vertex -6.77 -1.71 3.54
vertex -7.11 -1.63 3.81
endloop
endfacet
facet normal -0.15 0.88 -0.45
outer loop
vertex -6.66 -1.62 3.68
vertex -7.11 -1.63 3.81
vertex -7.07 -1.59 3.87
endloop
endfacet
facet normal -0.63 -0.12 -0.77
outer loop
vertex -6.77 -1.71 3.54
vertex -6.8 -1.9 3.6
vertex -7.13 -1.71 3.84
endloop
endfacet
facet normal -0.63 -0.12 -0.77
outer loop
vertex -6.77 -1.71 3.54
vertex -7.13 -1.71 3.84
vertex -7.11 -1.63 3.81
endloop
endfacet
facet normal -0.45 -0.89 0.08
outer loop
vertex -6.8 -1.9 3.6
vertex -6.72 -1.92 3.77
vertex -7.09 -1.72 3.91
endloop
endfacet
facet normal -0.45 -0.89 0.08
outer loop
vertex -6.8 -1.9 3.6
vertex -7.09 -1.72 3.91
vertex -7.13 -1.71 3.84
endloop
endfacet
facet normal 0.15 -0.36 0.92
outer loop
vertex -6.72 -1.92 3.77
vertex -6.63 -1.75 3.83
vertex -7.06 -1.65 3.94
endloop
endfacet
facet normal 0.15 -0.36 0.92
outer loop
vertex -6.72 -1.92 3.77
vertex -7.06 -1.65 3.94
vertex -7.09 -1.72 3.91
endloop
endfacet
facet normal 0.33 0.73 0.6
outer loop
vertex -6.63 -1.75 3.83
vertex -6.66 -1.62 3.68
vertex -7.07 -1.59 3.87
endloop
endfacet
facet normal 0.33 0.73 0.6
outer loop
vertex -6.63 -1.75 3.83
vertex -7.07 -1.59 3.87
vertex -7.06 -1.65 3.94
endloop
endfacet
facet normal 0.86 -0.27 -0.43
outer loop
vertex -6.66 -1.62 3.68
vertex -6.8 -1.9 3.6
vertex -6.77 -1.71 3.54
endloop
endfacet
facet normal -0.86 0.27 0.43
outer loop
vertex -7.07 -1.59 3.87
vertex -7.11 -1.63 3.81
vertex -7.13 -1.71 3.84
endloop
endfacet
facet normal 0.86 -0.27 -0.43
outer loop
vertex -6.66 -1.62 3.68
vertex -6.72 -1.92 3.77
vertex -6.8 -1.9 3.6
endloop
endfacet
facet normal -0.86 0.27 0.43
outer loop
vertex -7.07 -1.59 3.87
vertex -7.13 -1.71 3.84
vertex -7.09 -1.72 3.91
endloop
endfacet
facet normal 0.86 -0.27 -0.43
outer loop
vertex -6.66 -1.62 3.68
vertex -6.63 -1.75 3.83
vertex -6.72 -1.92 3.77
endloop
endfacet
facet normal -0.86 0.27 0.43
outer loop
vertex -7.07 -1.59 3.87
vertex -7.09 -1.72 3.91
vertex -7.06 -1.65 3.94
endloop
endfacet
facet normal 0.48 0.82 -0.3
outer loop
vertex -5.8 -1.78 2.64
vertex -6.01 -1.69 2.53
vertex -6.44 -0.9 4.03
endloop
endfacet
facet normal 0.48 0.82 -0.3
outer loop
vertex -5.8 -1.78 2.64
vertex -6.44 -0.9 4.03
vertex -6.27 -0.97 4.12
endloop
endfacet
facet normal -0.65 0.58 -0.49
outer loop
vertex -6.01 -1.69 2.53
vertex -6.19 -1.86 2.57
vertex -6.58 -1.03 4.07
endloop
endfacet
facet normal -0.65 0.58 -0.49
outer loop
vertex -6.01 -1.69 2.53
vertex -6.58 -1.03 4.07
vertex -6.44 -0.9 4.03
endloop
endfacet
facet normal -0.89 -0.45 0.02
outer loop
vertex -6.19 -1.86 2.57
vertex -6.1 -2.05 2.7
vertex -6.5 -1.18 4.17
endloop
endfacet
facet normal -0.89 -0.45 0.02
outer loop
vertex -6.19 -1.86 2.57
vertex -6.5 -1.18 4.17
vertex -6.58 -1.03 4.07
endloop
endfacet
facet normal 0.09 -0.85 0.53
outer loop
vertex -6.1 -2.05 2.7
vertex -5.85 -2 2.75
vertex -6.31 -1.14 4.2
endloop
endfacet
facet normal 0.09 -0.85 0.53
outer loop
vertex -6.1 -2.05 2.7
vertex -6.31 -1.14 4.2
vertex -6.5 -1.18 4.17
endloop
endfacet
facet normal 0.94 -0.06 0.33
outer loop
vertex -5.85 -2 2.75
vertex -5.8 -1.78 2.64
vertex -6.27 -0.97 4.12
endloop
endfacet
facet normal 0.94 -0.06 0.33
outer loop
vertex -5.85 -2 2.75
vertex -6.27 -0.97 4.12
vertex -6.31 -1.14 4.2
endloop
endfacet
facet normal 0.25 -0.47 -0.85
outer loop
vertex -5.8 -1.78 2.64
vertex -6.19 -1.86 2.57
vertex -6.01 -1.69 2.53
endloop
endfacet
facet normal -0.25 0.47 0.85
outer loop
vertex -6.27 -0.97 4.12
vertex -6.44 -0.9 4.03
vertex -6.58 -1.03 4.07
endloop
endfacet
facet normal 0.25 -0.47 -0.85
outer loop
vertex -5.8 -1.78 2.64
vertex -6.1 -2.05 2.7
vertex -6.19 -1.86 2.57
endloop
endfacet
facet normal -0.25 0.47 0.85
outer loop
vertex -6.27 -0.97 4.12
vertex -6.58 -1.03 4.07
vertex -6.5 -1.18 4.17
endloop
endfacet
facet normal 0.25 -0.47 -0.85
outer loop
vertex -5.8 -1.78 2.64
vertex -5.85 -2 2.75
vertex -6.1 -2.05 2.7
endloop
endfacet
facet normal -0.25 0.47 0.85
outer loop
vertex -6.27 -0.97 4.12
vertex -6.5 -1.18 4.17
vertex -6.31 -1.14 4.2
endloop
endfacet
facet normal 0.46 0.8 -0.39
outer loop
vertex -6.28 -0.96 4.12
vertex -6.43 -0.93 3.99
vertex -6.75 -0.46 4.58
endloop
endfacet
facet normal 0.46 0.8 -0.39
outer loop
vertex -6.28 -0.96 4.12
vertex -6.75 -0.46 4.58
vertex -6.68 -0.47 4.63
endloop
endfacet
facet normal -0.61 0.42 -0.67
outer loop
vertex -6.43 -0.93 3.99
vertex -6.57 -1.06 4.04
vertex -6.81 -0.52 4.6
endloop
endfacet
facet normal -0.61 0.42 -0.67
outer loop
vertex -6.43 -0.93 3.99
vertex -6.81 -0.52 4.6
vertex -6.75 -0.46 4.58
endloop
endfacet
facet normal -0.89 -0.45 0.06
outer loop
vertex -6.57 -1.06 4.04
vertex -6.5 -1.17 4.19
vertex -6.78 -0.56 4.66
endloop
endfacet
facet normal -0.89 -0.45 0.06
outer loop
vertex -6.57 -1.06 4.04
vertex -6.78 -0.56 4.66
vertex -6.81 -0.52 4.6
endloop
endfacet
facet normal 0.01 -0.61 0.79
outer loop
vertex -6.5 -1.17 4.19
vertex -6.32 -1.11 4.24
vertex -6.7 -0.54 4.69
endloop
endfacet
facet normal 0.01 -0.61 0.79
outer loop
vertex -6.5 -1.17 4.19
vertex -6.7 -0.54 4.69
vertex -6.78 -0.56 4.66
endloop
endfacet
facet normal 0.84 0.16 0.51
outer loop
vertex -6.32 -1.11 4.24
vertex -6.28 -0.96 4.12
vertex -6.68 -0.47 4.63
endloop
endfacet
facet normal 0.84 0.16 0.51
outer loop
vertex -6.32 -1.11 4.24
vertex -6.68 -0.47 4.63
vertex -6.7 -0.54 4.69
endloop
endfacet
facet normal 0.4 -0.66 -0.64
outer loop
vertex -6.28 -0.96 4.12
vertex -6.57 -1.06 4.04
vertex -6.43 -0.93 3.99
endloop
endfacet
facet normal -0.4 0.66 0.64
outer loop
vertex -6.68 -0.47 4.63
vertex -6.75 -0.46 4.58
vertex -6.81 -0.52 4.6
endloop
endfacet
facet normal 0.4 -0.66 -0.64
outer loop
vertex -6.28 -0.96 4.12
vertex -6.5 -1.17 4.19
vertex -6.57 -1.06 4.04
endloop
endfacet
facet normal -0.4 0.66 0.64
outer loop
vertex -6.68 -0.47 4.63
vertex -6.81 -0.52 4.6
vertex -6.78 -0.56 4.66
endloop
endfacet
facet normal 0.4 -0.66 -0.64
outer loop
vertex -6.28 -0.96 4.12
vertex -6.32 -1.11 4.24
vertex -6.5 -1.17 4.19
endloop
endfacet
facet normal -0.4 0.66 0.64
outer loop
vertex -6.68 -0.47 4.63
vertex -6.78 -0.56 4.66
vertex -6.7 -0.54 4.69
endloop
endfacet
facet normal 0.59 0.75 -0.3
outer loop
vertex -5.31 -1.58 2.66
vertex -5.5 -1.47 2.55
vertex -5.86 -0.54 4.18
endloop
endfacet
facet normal 0.59 0.75 -0.3
outer loop
vertex -5.31 -1.58 2.66
vertex -5.86 -0.54 4.18
vertex -5.71 -0.62 4.26
endloop
endfacet
facet normal -0.57 0.65 -0.5
outer loop
vertex -5.5 -1.47 2.55
vertex -5.71 -1.62 2.59
vertex -6.02 -0.65 4.21
endloop
endfacet
facet normal -0.57 0.65 -0.5
outer loop
vertex -5.5 -1.47 2.55
vertex -6.02 -0.65 4.21
vertex -5.86 -0.54 4.18
endloop
endfacet
facet normal -0.94 -0.33 0.02
outer loop
vertex -5.71 -1.62 2.59
vertex -5.64 -1.82 2.73
vertex -5.96 -0.8 4.32
endloop
endfacet
facet normal -0.94 -0.33 0.02
outer loop
vertex -5.71 -1.62 2.59
vertex -5.96 -0.8 4.32
vertex -6.02 -0.65 4.21
endloop
endfacet
facet normal -0.02 -0.85 0.53
outer loop
vertex -5.64 -1.82 2.73
vertex -5.39 -1.8 2.77
vertex -5.77 -0.79 4.35
endloop
endfacet
facet normal -0.02 -0.85 0.53
outer loop
vertex -5.64 -1.82 2.73
vertex -5.77 -0.79 4.35
vertex -5.96 -0.8 4.32
endloop
endfacet
facet normal 0.93 -0.18 0.34
outer loop
vertex -5.39 -1.8 2.77
vertex -5.31 -1.58 2.66
vertex -5.71 -0.62 4.26
endloop
endfacet
facet normal 0.93 -0.18 0.34
outer loop
vertex -5.39 -1.8 2.77
vertex -5.71 -0.62 4.26
vertex -5.77 -0.79 4.35
endloop
endfacet
facet normal 0.19 -0.51 -0.84
outer loop
vertex -5.31 -1.58 2.66
vertex -5.71 -1.62 2.59
vertex -5.5 -1.47 2.55
endloop
endfacet
facet normal -0.19 0.51 0.84
outer loop
vertex -5.71 -0.62 4.26
vertex -5.86 -0.54 4.18
vertex -6.02 -0.65 4.21
endloop
endfacet
facet normal 0.19 -0.51 -0.84
outer loop
vertex -5.31 -1.58 2.66
vertex -5.64 -1.82 2.73
vertex -5.71 -1.62 2.59
endloop
endfacet
facet normal -0.19 0.51 0.84
outer loop
vertex -5.71 -0.62 4.26
vertex -6.02 -0.65 4.21
vertex -5.96 -0.8 4.32
endloop
endfacet
facet normal 0.19 -0.51 -0.84
outer loop
vertex -5.31 -1.58 2.66
vertex -5.39 -1.8 2.77
vertex -5.64 -1.82 2.73
endloop
endfacet
facet normal -0.19 0.51 0.84
outer loop
vertex -5.71 -0.62 4.26
vertex -5.96 -0.8 4.32
vertex -5.77 -0.79 4.35
endloop
endfacet
facet normal 0.6 0.7 -0.39
outer loop
vertex -5.71 -0.62 4.26
vertex -5.85 -0.56 4.14
vertex -6.11 0.05 4.85
endloop
endfacet
facet normal 0.6 0.7 -0.39
outer loop
vertex -5.71 -0.62 4.26
vertex -6.11 0.05 4.85
vertex -6.05 0.03 4.9
endloop
endfacet
facet normal -0.52 0.54 -0.66
outer loop
vertex -5.85 -0.56 4.14
vertex -6.01 -0.66 4.19
vertex -6.18 0.01 4.87
endloop
endfacet
facet normal -0.52 0.54 -0.66
outer loop
vertex -5.85 -0.56 4.14
vertex -6.18 0.01 4.87
vertex -6.11 0.05 4.85
endloop
endfacet
facet normal -0.96 -0.29 0.05
outer loop
vertex -6.01 -0.66 4.19
vertex -5.97 -0.79 4.34
vertex -6.16 -0.04 4.93
endloop
endfacet
facet normal -0.96 -0.29 0.05
outer loop
vertex -6.01 -0.66 4.19
vertex -6.16 -0.04 4.93
vertex -6.18 0.01 4.87
endloop
endfacet
facet normal -0.1 -0.64 0.76
outer loop
vertex -5.97 -0.79 4.34
vertex -5.78 -0.76 4.38
vertex -6.08 -0.03 4.95
endloop
endfacet
facet normal -0.1 -0.64 0.76
outer loop
vertex -5.97 -0.79 4.34
vertex -6.08 -0.03 4.95
vertex -6.16 -0.04 4.93
endloop
endfacet
facet normal 0.87 -0.03 0.49
outer loop
vertex -5.78 -0.76 4.38
vertex -5.71 -0.62 4.26
vertex -6.05 0.03 4.9
endloop
endfacet
facet normal 0.87 -0.03 0.49
outer loop
vertex -5.78 -0.76 4.38
vertex -6.05 0.03 4.9
vertex -6.08 -0.03 4.95
endloop
endfacet
facet normal 0.26 -0.71 -0.66
outer loop
vertex -5.71 -0.62 4.26
vertex -6.01 -0.66 4.19
vertex -5.85 -0.56 4.14
endloop
endfacet
facet normal -0.26 0.71 0.66
outer loop
vertex -6.05 0.03 4.9
vertex -6.11 0.05 4.85
vertex -6.18 0.01 4.87
endloop
endfacet
facet normal 0.26 -0.71 -0.66
outer loop
vertex -5.71 -0.62 4.26
vertex -5.97 -0.79 4.34
vertex -6.01 -0.66 4.19
endloop
endfacet
facet normal -0.26 0.71 0.66
outer loop
vertex -6.05 0.03 4.9
vertex -6.18 0.01 4.87
vertex -6.16 -0.04 4.93
endloop
endfacet
facet normal 0.26 -0.71 -0.66
outer loop
vertex -5.71 -0.62 4.26
vertex -5.78 -0.76 4.38
vertex -5.97 -0.79 4.34
endloop
endfacet
facet normal -0.26 0.71 0.66
outer loop
vertex -6.05 0.03 4.9
vertex -6.16 -0.04 4.93
vertex -6.08 -0.03 4.95
endloop
endfacet
facet normal 0.66 0.69 -0.29
outer loop
vertex -4.79 -1.46 2.64
vertex -4.98 -1.33 2.53
vertex -5.21 -0.47 4.03
endloop
endfacet
facet normal 0.66 0.69 -0.29
outer loop
vertex -4.79 -1.46 2.64
vertex -5.21 -0.47 4.03
vertex -5.06 -0.57 4.12
endloop
endfacet
facet normal -0.5 0.72 -0.49
outer loop
vertex -4.98 -1.33 2.53
vertex -5.19 -1.45 2.57
vertex -5.38 -0.56 4.07
endloop
endfacet
facet normal -0.5 0.72 -0.49
outer loop
vertex -4.98 -1.33 2.53
vertex -5.38 -0.56 4.07
vertex -5.21 -0.47 4.03
endloop
endfacet
facet normal -0.97 -0.23 0.02
outer loop
vertex -5.19 -1.45 2.57
vertex -5.14 -1.66 2.7
vertex -5.34 -0.72 4.17
endloop
endfacet
facet normal -0.97 -0.23 0.02
outer loop
vertex -5.19 -1.45 2.57
vertex -5.34 -0.72 4.17
vertex -5.38 -0.56 4.07
endloop
endfacet
facet normal -0.11 -0.84 0.53
outer loop
vertex -5.14 -1.66 2.7
vertex -4.89 -1.67 2.74
vertex -5.14 -0.73 4.2
endloop
endfacet
facet normal -0.11 -0.84 0.53
outer loop
vertex -5.14 -1.66 2.7
vertex -5.14 -0.73 4.2
vertex -5.34 -0.72 4.17
endloop
endfacet
facet normal 0.9 -0.27 0.33
outer loop
vertex -4.89 -1.67 2.74
vertex -4.79 -1.46 2.64
vertex -5.06 -0.57 4.12
endloop
endfacet
facet normal 0.9 -0.27 0.33
outer loop
vertex -4.89 -1.67 2.74
vertex -5.06 -0.57 4.12
vertex -5.14 -0.73 4.2
endloop
endfacet
facet normal 0.13 -0.52 -0.85
outer loop
vertex -4.79 -1.46 2.64
vertex -5.19 -1.45 2.57
vertex -4.98 -1.33 2.53
endloop
endfacet
facet normal -0.13 0.52 0.85
outer loop
vertex -5.06 -0.57 4.12
vertex -5.21 -0.47 4.03
vertex -5.38 -0.56 4.07
endloop
endfacet
facet normal 0.13 -0.52 -0.85
outer loop
vertex -4.79 -1.46 2.64
vertex -5.14 -1.66 2.7
vertex -5.19 -1.45 2.57
endloop
endfacet
facet normal -0.13 0.52 0.85
outer loop
vertex -5.06 -0.57 4.12
vertex -5.38 -0.56 4.07
vertex -5.34 -0.72 4.17
endloop
endfacet
facet normal 0.13 -0.52 -0.85
outer loop
vertex -4.79 -1.46 2.64
vertex -4.89 -1.67 2.74
vertex -5.14 -1.66 2.7
endloop
endfacet
facet normal -0.13 0.52 0.85
outer loop
vertex -5.06 -0.57 4.12
vertex -5.34 -0.72 4.17
vertex -5.14 -0.73 4.2
endloop
endfacet
facet normal 0.7 0.59 -0.39
outer loop
vertex -5.06 -0.58 4.12
vertex -5.19 -0.5 3.99
vertex -5.33 0.05 4.58
endloop
endfacet
facet normal 0.7 0.59 -0.39
outer loop
vertex -5.06 -0.58 4.12
vertex -5.33 0.05 4.58
vertex -5.28 0.01 4.63
endloop
endfacet
facet normal -0.43 0.61 -0.67
outer loop
vertex -5.19 -0.5 3.99
vertex -5.37 -0.57 4.04
vertex -5.41 0.01 4.6
endloop
endfacet
facet normal -0.43 0.61 -0.67
outer loop
vertex -5.19 -0.5 3.99
vertex -5.41 0.01 4.6
vertex -5.33 0.05 4.58
endloop
endfacet
facet normal -0.99 -0.12 0.06
outer loop
vertex -5.37 -0.57 4.04
vertex -5.35 -0.7 4.19
vertex -5.4 -0.04 4.66
endloop
endfacet
facet normal -0.99 -0.12 0.06
outer loop
vertex -5.37 -0.57 4.04
vertex -5.4 -0.04 4.66
vertex -5.41 0.01 4.6
endloop
endfacet
facet normal -0.2 -0.58 0.79
outer loop
vertex -5.35 -0.7 4.19
vertex -5.15 -0.7 4.24
vertex -5.32 -0.04 4.68
endloop
endfacet
facet normal -0.2 -0.58 0.79
outer loop
vertex -5.35 -0.7 4.19
vertex -5.32 -0.04 4.68
vertex -5.4 -0.04 4.66
endloop
endfacet
facet normal 0.85 -0.14 0.51
outer loop
vertex -5.15 -0.7 4.24
vertex -5.06 -0.58 4.12
vertex -5.28 0.01 4.63
endloop
endfacet
facet normal 0.85 -0.14 0.51
outer loop
vertex -5.15 -0.7 4.24
vertex -5.28 0.01 4.63
vertex -5.32 -0.04 4.68
endloop
endfacet
facet normal 0.15 -0.76 -0.64
outer loop
vertex -5.06 -0.58 4.12
vertex -5.37 -0.57 4.04
vertex -5.19 -0.5 3.99
endloop
endfacet
facet normal -0.15 0.76 0.64
outer loop
vertex -5.28 0.01 4.63
vertex -5.33 0.05 4.58
vertex -5.41 0.01 4.6
endloop
endfacet
facet normal 0.15 -0.76 -0.64
outer loop
vertex -5.06 -0.58 4.12
vertex -5.35 -0.7 4.19
vertex -5.37 -0.57 4.04
endloop
endfacet
facet normal -0.15 0.76 0.64
outer loop
vertex -5.28 0.01 4.63
vertex -5.41 0.01 4.6
vertex -5.4 -0.04 4.66
endloop
endfacet
facet normal 0.15 -0.76 -0.64
outer loop
vertex -5.06 -0.58 4.12
vertex -5.15 -0.7 4.24
vertex -5.35 -0.7 4.19
endloop
endfacet
facet normal -0.15 0.76 0.64
outer loop
vertex -5.28 0.01 4.63
vertex -5.4 -0.04 4.66
vertex -5.32 -0.04 4.68
endloop
endfacet
facet normal 0.79 0.53 -0.32
outer loop
vertex -4.38 -1.63 2.5
vertex -4.53 -1.47 2.39
vertex -4.58 -0.65 3.64
endloop
endfacet
facet normal 0.79 0.53 -0.32
outer loop
vertex -4.38 -1.63 2.5
vertex -4.58 -0.65 3.64
vertex -4.46 -0.78 3.73
endloop
endfacet
facet normal -0.34 0.78 -0.52
outer loop
vertex -4.53 -1.47 2.39
vertex -4.77 -1.54 2.43
vertex -4.77 -0.71 3.67
endloop
endfacet
facet normal -0.34 0.78 -0.52
outer loop
vertex -4.53 -1.47 2.39
vertex -4.77 -0.71 3.67
vertex -4.58 -0.65 3.64
endloop
endfacet
facet normal -1 -0.02 0.02
outer loop
vertex -4.77 -1.54 2.43
vertex -4.76 -1.75 2.58
vertex -4.76 -0.87 3.79
endloop
endfacet
facet normal -1 -0.02 0.02
outer loop
vertex -4.77 -1.54 2.43
vertex -4.76 -0.87 3.79
vertex -4.77 -0.71 3.67
endloop
endfacet
facet normal -0.28 -0.77 0.57
outer loop
vertex -4.76 -1.75 2.58
vertex -4.52 -1.81 2.62
vertex -4.57 -0.91 3.82
endloop
endfacet
facet normal -0.28 -0.77 0.57
outer loop
vertex -4.76 -1.75 2.58
vertex -4.57 -0.91 3.82
vertex -4.76 -0.87 3.79
endloop
endfacet
facet normal 0.83 -0.44 0.36
outer loop
vertex -4.52 -1.81 2.62
vertex -4.38 -1.63 2.5
vertex -4.46 -0.78 3.73
endloop
endfacet
facet normal 0.83 -0.44 0.36
outer loop
vertex -4.52 -1.81 2.62
vertex -4.46 -0.78 3.73
vertex -4.57 -0.91 3.82
endloop
endfacet
facet normal 0.02 -0.57 -0.82
outer loop
vertex -4.38 -1.63 2.5
vertex -4.77 -1.54 2.43
vertex -4.53 -1.47 2.39
endloop
endfacet
facet normal -0.02 0.57 0.82
outer loop
vertex -4.46 -0.78 3.73
vertex -4.58 -0.65 3.64
vertex -4.77 -0.71 3.67
endloop
endfacet
facet normal 0.02 -0.57 -0.82
outer loop
vertex -4.38 -1.63 2.5
vertex -4.76 -1.75 2.58
vertex -4.77 -1.54 2.43
endloop
endfacet
facet normal -0.02 0.57 0.82
outer loop
vertex -4.46 -0.78 3.73
vertex -4.77 -0.71 3.67
vertex -4.76 -0.87 3.79
endloop
endfacet
facet normal 0.02 -0.57 -0.82
outer loop
vertex -4.38 -1.63 2.5
vertex -4.52 -1.81 2.62
vertex -4.76 -1.75 2.58
endloop
endfacet
facet normal -0.02 0.57 0.82
outer loop
vertex -4.46 -0.78 3.73
vertex -4.76 -0.87 3.79
vertex -4.57 -0.91 3.82
endloop
endfacet
facet normal 0.84 0.24 -0.48
outer loop
vertex -4.46 -0.8 3.73
vertex -4.57 -0.72 3.58
vertex -4.52 -0.19 3.92
endloop
endfacet
facet normal 0.84 0.24 -0.48
outer loop
vertex -4.46 -0.8 3.73
vertex -4.52 -0.19 3.92
vertex -4.48 -0.23 3.98
endloop
endfacet
facet normal -0.24 0.54 -0.81
outer loop
vertex -4.57 -0.72 3.58
vertex -4.76 -0.72 3.64
vertex -4.61 -0.19 3.95
endloop
endfacet
facet normal -0.24 0.54 -0.81
outer loop
vertex -4.57 -0.72 3.58
vertex -4.61 -0.19 3.95
vertex -4.52 -0.19 3.92
endloop
endfacet
facet normal -0.97 0.24 0.05
outer loop
vertex -4.76 -0.72 3.64
vertex -4.77 -0.8 3.82
vertex -4.61 -0.23 4.02
endloop
endfacet
facet normal -0.97 0.24 0.05
outer loop
vertex -4.76 -0.72 3.64
vertex -4.61 -0.23 4.02
vertex -4.61 -0.19 3.95
endloop
endfacet
facet normal -0.34 -0.23 0.91
outer loop
vertex -4.77 -0.8 3.82
vertex -4.58 -0.85 3.87
vertex -4.53 -0.25 4.05
endloop
endfacet
facet normal -0.34 -0.23 0.91
outer loop
vertex -4.77 -0.8 3.82
vertex -4.53 -0.25 4.05
vertex -4.61 -0.23 4.02
endloop
endfacet
facet normal 0.78 -0.23 0.58
outer loop
vertex -4.58 -0.85 3.87
vertex -4.46 -0.8 3.73
vertex -4.48 -0.23 3.98
endloop
endfacet
facet normal 0.78 -0.23 0.58
outer loop
vertex -4.58 -0.85 3.87
vertex -4.48 -0.23 3.98
vertex -4.53 -0.25 4.05
endloop
endfacet
facet normal -0.12 -0.9 -0.41
outer loop
vertex -4.46 -0.8 3.73
vertex -4.76 -0.72 3.64
vertex -4.57 -0.72 3.58
endloop
endfacet
facet normal 0.12 0.9 0.41
outer loop
vertex -4.48 -0.23 3.98
vertex -4.52 -0.19 3.92
vertex -4.61 -0.19 3.95
endloop
endfacet
facet normal -0.12 -0.9 -0.41
outer loop
vertex -4.46 -0.8 3.73
vertex -4.77 -0.8 3.82
vertex -4.76 -0.72 3.64
endloop
endfacet
facet normal 0.12 0.9 0.41
outer loop
vertex -4.48 -0.23 3.98
vertex -4.61 -0.19 3.95
vertex -4.61 -0.23 4.02
endloop
endfacet
facet normal -0.12 -0.9 -0.41
outer loop
vertex -4.46 -0.8 3.73
vertex -4.58 -0.85 3.87
vertex -4.77 -0.8 3.82
endloop
endfacet
facet normal 0.12 0.9 0.41
outer loop
vertex -4.48 -0.23 3.98
vertex -4.61 -0.23 4.02
vertex -4.53 -0.25 4.05
endloop
endfacet
facet normal 0.31 0.84 0.45
outer loop
vertex 4.63 -1.45 2.9
vertex 6.32 -2.07 2.9
vertex 6.4 -1.84 2.43
endloop
endfacet
facet normal 0.31 0.84 0.45
outer loop
vertex 4.63 -1.45 2.9
vertex 6.4 -1.84 2.43
vertex 4.71 -1.22 2.43
endloop
endfacet
facet normal -0.31 -0.84 -0.45
outer loop
vertex 4.08 -2.93 1.5
vertex 5.77 -3.55 1.5
vertex 5.69 -3.78 1.97
endloop
endfacet
facet normal -0.31 -0.84 -0.45
outer loop
vertex 4.08 -2.93 1.5
vertex 5.69 -3.78 1.97
vertex 4 -3.16 1.97
endloop
endfacet
facet normal -0.16 -0.43 0.89
outer loop
vertex 4 -3.16 1.97
vertex 5.69 -3.78 1.97
vertex 6.32 -2.07 2.9
endloop
endfacet
facet normal -0.16 -0.43 0.89
outer loop
vertex 4 -3.16 1.97
vertex 6.32 -2.07 2.9
vertex 4.63 -1.45 2.9
endloop
endfacet
facet normal 0.16 0.43 -0.89
outer loop
vertex 5.77 -3.55 1.5
vertex 4.08 -2.93 1.5
vertex 4.71 -1.22 2.43
endloop
endfacet
facet normal 0.16 0.43 -0.89
outer loop
vertex 5.77 -3.55 1.5
vertex 4.71 -1.22 2.43
vertex 6.4 -1.84 2.43
endloop
endfacet
facet normal -0.94 0.34 0
outer loop
vertex 4.08 -2.93 1.5
vertex 4 -3.16 1.97
vertex 4.63 -1.45 2.9
endloop
endfacet
facet normal -0.94 0.34 0
outer loop
vertex 4.08 -2.93 1.5
vertex 4.63 -1.45 2.9
vertex 4.71 -1.22 2.43
endloop
endfacet
facet normal 0.94 -0.34 0
outer loop
vertex 5.69 -3.78 1.97
vertex 5.77 -3.55 1.5
vertex 6.4 -1.84 2.43
endloop
endfacet
facet normal 0.94 -0.34 0
outer loop
vertex 5.69 -3.78 1.97
vertex 6.4 -1.84 2.43
vertex 6.32 -2.07 2.9
endloop
endfacet
facet normal 0.71 0.65 -0.26
outer loop
vertex 4.82 -1.57 2.53
vertex 4.65 -1.41 2.43
vertex 4.53 -0.83 3.61
endloop
endfacet
facet normal 0.71 0.65 -0.26
outer loop
vertex 4.82 -1.57 2.53
vertex 4.53 -0.83 3.61
vertex 4.67 -0.95 3.68
endloop
endfacet
facet normal -0.44 0.79 -0.43
outer loop
vertex 4.65 -1.41 2.43
vertex 4.42 -1.52 2.47
vertex 4.36 -0.91 3.64
endloop
endfacet
facet normal -0.44 0.79 -0.43
outer loop
vertex 4.65 -1.41 2.43
vertex 4.36 -0.91 3.64
vertex 4.53 -0.83 3.61
endloop
endfacet
facet normal -0.99 -0.15 0.03
outer loop
vertex 4.42 -1.52 2.47
vertex 4.45 -1.74 2.59
vertex 4.39 -1.08 3.73
endloop
endfacet
facet normal -0.99 -0.15 0.03
outer loop
vertex 4.42 -1.52 2.47
vertex 4.39 -1.08 3.73
vertex 4.36 -0.91 3.64
endloop
endfacet
facet normal -0.17 -0.86 0.48
outer loop
vertex 4.45 -1.74 2.59
vertex 4.7 -1.77 2.63
vertex 4.58 -1.1 3.76
endloop
endfacet
facet normal -0.17 -0.86 0.48
outer loop
vertex 4.45 -1.74 2.59
vertex 4.58 -1.1 3.76
vertex 4.39 -1.08 3.73
endloop
endfacet
facet normal 0.88 -0.36 0.31
outer loop
vertex 4.7 -1.77 2.63
vertex 4.82 -1.57 2.53
vertex 4.67 -0.95 3.68
endloop
endfacet
facet normal 0.88 -0.36 0.31
outer loop
vertex 4.7 -1.77 2.63
vertex 4.67 -0.95 3.68
vertex 4.58 -1.1 3.76
endloop
endfacet
facet normal 0.08 -0.48 -0.88
outer loop
vertex 4.82 -1.57 2.53
vertex 4.42 -1.52 2.47
vertex 4.65 -1.41 2.43
endloop
endfacet
facet normal -0.08 0.48 0.88
outer loop
vertex 4.67 -0.95 3.68
vertex 4.53 -0.83 3.61
vertex 4.36 -0.91 3.64
endloop
endfacet
facet normal 0.08 -0.48 -0.88
outer loop
vertex 4.82 -1.57 2.53
vertex 4.45 -1.74 2.59
vertex 4.42 -1.52 2.47
endloop
endfacet
facet normal -0.08 0.48 0.88
outer loop
vertex 4.67 -0.95 3.68
vertex 4.36 -0.91 3.64
vertex 4.39 -1.08 3.73
endloop
endfacet
facet normal 0.08 -0.48 -0.88
outer loop
vertex 4.82 -1.57 2.53
vertex 4.7 -1.77 2.63
vertex 4.45 -1.74 2.59
endloop
endfacet
facet normal -0.08 0.48 0.88
outer loop
vertex 4.67 -0.95 3.68
vertex 4.39 -1.08 3.73
vertex 4.58 -1.1 3.76
endloop
endfacet
facet normal 0.45 0.77 -0.45
outer loop
vertex 4.65 -0.88 3.68
vertex 4.51 -0.89 3.54
vertex 4.3 -0.6 3.81
endloop
endfacet
facet normal 0.45 0.77 -0.45
outer loop
vertex 4.65 -0.88 3.68
vertex 4.3 -0.6 3.81
vertex 4.36 -0.6 3.87
endloop
endfacet
facet normal -0.56 0.31 -0.77
outer loop
vertex 4.51 -0.89 3.54
vertex 4.37 -1.01 3.6
vertex 4.24 -0.66 3.84
endloop
endfacet
facet normal -0.56 0.31 -0.77
outer loop
vertex 4.51 -0.89 3.54
vertex 4.24 -0.66 3.84
vertex 4.3 -0.6 3.81
endloop
endfacet
facet normal -0.92 -0.39 0.08
outer loop
vertex 4.37 -1.01 3.6
vertex 4.41 -1.08 3.77
vertex 4.26 -0.69 3.91
endloop
endfacet
facet normal -0.92 -0.39 0.08
outer loop
vertex 4.37 -1.01 3.6
vertex 4.26 -0.69 3.91
vertex 4.24 -0.66 3.84
endloop
endfacet
facet normal -0.12 -0.37 0.92
outer loop
vertex 4.41 -1.08 3.77
vertex 4.59 -1 3.83
vertex 4.33 -0.65 3.94
endloop
endfacet
facet normal -0.12 -0.37 0.92
outer loop
vertex 4.41 -1.08 3.77
vertex 4.33 -0.65 3.94
vertex 4.26 -0.69 3.91
endloop
endfacet
facet normal 0.72 0.35 0.6
outer loop
vertex 4.59 -1 3.83
vertex 4.65 -0.88 3.68
vertex 4.36 -0.6 3.87
endloop
endfacet
facet normal 0.72 0.35 0.6
outer loop
vertex 4.59 -1 3.83
vertex 4.36 -0.6 3.87
vertex 4.33 -0.65 3.94
endloop
endfacet
facet normal 0.48 -0.76 -0.43
outer loop
vertex 4.65 -0.88 3.68
vertex 4.37 -1.01 3.6
vertex 4.51 -0.89 3.54
endloop
endfacet
facet normal -0.48 0.76 0.43
outer loop
vertex 4.36 -0.6 3.87
vertex 4.3 -0.6 3.81
vertex 4.24 -0.66 3.84
endloop
endfacet
facet normal 0.48 -0.76 -0.43
outer loop
vertex 4.65 -0.88 3.68
vertex 4.41 -1.08 3.77
vertex 4.37 -1.01 3.6
endloop
endfacet
facet normal -0.48 0.76 0.43
outer loop
vertex 4.36 -0.6 3.87
vertex 4.24 -0.66 3.84
vertex 4.26 -0.69 3.91
endloop
endfacet
facet normal 0.48 -0.76 -0.43
outer loop
vertex 4.65 -0.88 3.68
vertex 4.59 -1 3.83
vertex 4.41 -1.08 3.77
endloop
endfacet
facet normal -0.48 0.76 0.43
outer loop
vertex 4.36 -0.6 3.87
vertex 4.26 -0.69 3.91
vertex 4.33 -0.65 3.94
endloop
endfacet
facet normal 0.9 0.32 -0.3
outer loop
vertex 5.21 -1.56 2.64
vertex 5.1 -1.36 2.53
vertex 5.28 -0.48 4.03
endloop
endfacet
facet normal 0.9 0.32 -0.3
outer loop
vertex 5.21 -1.56 2.64
vertex 5.28 -0.48 4.03
vertex 5.37 -0.64 4.12
endloop
endfacet
facet normal -0.12 0.86 -0.49
outer loop
vertex 5.1 -1.36 2.53
vertex 4.85 -1.37 2.57
vertex 5.09 -0.49 4.07
endloop
endfacet
facet normal -0.12 0.86 -0.49
outer loop
vertex 5.1 -1.36 2.53
vertex 5.09 -0.49 4.07
vertex 5.28 -0.48 4.03
endloop
endfacet
facet normal -0.97 0.23 0.02
outer loop
vertex 4.85 -1.37 2.57
vertex 4.8 -1.58 2.7
vertex 5.05 -0.65 4.17
endloop
endfacet
facet normal -0.97 0.23 0.02
outer loop
vertex 4.85 -1.37 2.57
vertex 5.05 -0.65 4.17
vertex 5.09 -0.49 4.07
endloop
endfacet
facet normal -0.48 -0.7 0.53
outer loop
vertex 4.8 -1.58 2.7
vertex 5.02 -1.7 2.75
vertex 5.22 -0.75 4.2
endloop
endfacet
facet normal -0.48 -0.7 0.53
outer loop
vertex 4.8 -1.58 2.7
vertex 5.22 -0.75 4.2
vertex 5.05 -0.65 4.17
endloop
endfacet
facet normal 0.68 -0.65 0.33
outer loop
vertex 5.02 -1.7 2.75
vertex 5.21 -1.56 2.64
vertex 5.37 -0.64 4.12
endloop
endfacet
facet normal 0.68 -0.65 0.33
outer loop
vertex 5.02 -1.7 2.75
vertex 5.37 -0.64 4.12
vertex 5.22 -0.75 4.2
endloop
endfacet
facet normal -0.12 -0.52 -0.85
outer loop
vertex 5.21 -1.56 2.64
vertex 4.85 -1.37 2.57
vertex 5.1 -1.36 2.53
endloop
endfacet
facet normal 0.12 0.52 0.85
outer loop
vertex 5.37 -0.64 4.12
vertex 5.28 -0.48 4.03
vertex 5.09 -0.49 4.07
endloop
endfacet
facet normal -0.12 -0.52 -0.85
outer loop
vertex 5.21 -1.56 2.64
vertex 4.8 -1.58 2.7
vertex 4.85 -1.37 2.57
endloop
endfacet
facet normal 0.12 0.52 0.85
outer loop
vertex 5.37 -0.64 4.12
vertex 5.09 -0.49 4.07
vertex 5.05 -0.65 4.17
endloop
endfacet
facet normal -0.12 -0.52 -0.85
outer loop
vertex 5.21 -1.56 2.64
vertex 5.02 -1.7 2.75
vertex 4.8 -1.58 2.7
endloop
endfacet
facet normal 0.12 0.52 0.85
outer loop
vertex 5.37 -0.64 4.12
vertex 5.05 -0.65 4.17
vertex 5.22 -0.75 4.2
endloop
endfacet
facet normal 0.87 0.31 -0.39
outer loop
vertex 5.37 -0.63 4.12
vertex 5.27 -0.51 3.99
vertex 5.33 0.06 4.58
endloop
endfacet
facet normal 0.87 0.31 -0.39
outer loop
vertex 5.37 -0.63 4.12
vertex 5.33 0.06 4.58
vertex 5.37 0 4.63
endloop
endfacet
facet normal -0.2 0.71 -0.67
outer loop
vertex 5.27 -0.51 3.99
vertex 5.08 -0.52 4.04
vertex 5.25 0.05 4.6
endloop
endfacet
facet normal -0.2 0.71 -0.67
outer loop
vertex 5.27 -0.51 3.99
vertex 5.25 0.05 4.6
vertex 5.33 0.06 4.58
endloop
endfacet
facet normal -0.97 0.23 0.06
outer loop
vertex 5.08 -0.52 4.04
vertex 5.06 -0.64 4.19
vertex 5.24 0 4.66
endloop
endfacet
facet normal -0.97 0.23 0.06
outer loop
vertex 5.08 -0.52 4.04
vertex 5.24 0 4.66
vertex 5.25 0.05 4.6
endloop
endfacet
facet normal -0.39 -0.47 0.79
outer loop
vertex 5.06 -0.64 4.19
vertex 5.24 -0.71 4.24
vertex 5.32 -0.03 4.69
endloop
endfacet
facet normal -0.39 -0.47 0.79
outer loop
vertex 5.06 -0.64 4.19
vertex 5.32 -0.03 4.69
vertex 5.24 0 4.66
endloop
endfacet
facet normal 0.75 -0.42 0.51
outer loop
vertex 5.24 -0.71 4.24
vertex 5.37 -0.63 4.12
vertex 5.37 0 4.63
endloop
endfacet
facet normal 0.75 -0.42 0.51
outer loop
vertex 5.24 -0.71 4.24
vertex 5.37 0 4.63
vertex 5.32 -0.03 4.69
endloop
endfacet
facet normal -0.12 -0.76 -0.64
outer loop
vertex 5.37 -0.63 4.12
vertex 5.08 -0.52 4.04
vertex 5.27 -0.51 3.99
endloop
endfacet
facet normal 0.12 0.76 0.64
outer loop
vertex 5.37 0 4.63
vertex 5.33 0.06 4.58
vertex 5.25 0.05 4.6
endloop
endfacet
facet normal -0.12 -0.76 -0.64
outer loop
vertex 5.37 -0.63 4.12
vertex 5.06 -0.64 4.19
vertex 5.08 -0.52 4.04
endloop
endfacet
facet normal 0.12 0.76 0.64
outer loop
vertex 5.37 0 4.63
vertex 5.25 0.05 4.6
vertex 5.24 0 4.66
endloop
endfacet
facet normal -0.12 -0.76 -0.64
outer loop
vertex 5.37 -0.63 4.12
vertex 5.24 -0.71 4.24
vertex 5.06 -0.64 4.19
endloop
endfacet
facet normal 0.12 0.76 0.64
outer loop
vertex 5.37 0 4.63
vertex 5.24 0 4.66
vertex 5.32 -0.03 4.69
endloop
endfacet
facet normal 0.93 0.2 -0.3
outer loop
vertex 5.71 -1.73 2.66
vertex 5.63 -1.52 2.55
vertex 5.96 -0.57 4.18
endloop
endfacet
facet normal 0.93 0.2 -0.3
outer loop
vertex 5.71 -1.73 2.66
vertex 5.96 -0.57 4.18
vertex 6.02 -0.74 4.26
endloop
endfacet
facet normal -0.01 0.87 -0.5
outer loop
vertex 5.63 -1.52 2.55
vertex 5.38 -1.5 2.59
vertex 5.77 -0.55 4.21
endloop
endfacet
facet normal -0.01 0.87 -0.5
outer loop
vertex 5.63 -1.52 2.55
vertex 5.77 -0.55 4.21
vertex 5.96 -0.57 4.18
endloop
endfacet
facet normal -0.94 0.35 0.02
outer loop
vertex 5.38 -1.5 2.59
vertex 5.31 -1.7 2.73
vertex 5.71 -0.71 4.32
endloop
endfacet
facet normal -0.94 0.35 0.02
outer loop
vertex 5.38 -1.5 2.59
vertex 5.71 -0.71 4.32
vertex 5.77 -0.55 4.21
endloop
endfacet
facet normal -0.56 -0.63 0.53
outer loop
vertex 5.31 -1.7 2.73
vertex 5.51 -1.84 2.77
vertex 5.87 -0.82 4.35
endloop
endfacet
facet normal -0.56 -0.63 0.53
outer loop
vertex 5.31 -1.7 2.73
vertex 5.87 -0.82 4.35
vertex 5.71 -0.71 4.32
endloop
endfacet
facet normal 0.59 -0.73 0.34
outer loop
vertex 5.51 -1.84 2.77
vertex 5.71 -1.73 2.66
vertex 6.02 -0.74 4.26
endloop
endfacet
facet normal 0.59 -0.73 0.34
outer loop
vertex 5.51 -1.84 2.77
vertex 6.02 -0.74 4.26
vertex 5.87 -0.82 4.35
endloop
endfacet
facet normal -0.19 -0.51 -0.84
outer loop
vertex 5.71 -1.73 2.66
vertex 5.38 -1.5 2.59
vertex 5.63 -1.52 2.55
endloop
endfacet
facet normal 0.19 0.51 0.84
outer loop
vertex 6.02 -0.74 4.26
vertex 5.96 -0.57 4.18
vertex 5.77 -0.55 4.21
endloop
endfacet
facet normal -0.19 -0.51 -0.84
outer loop
vertex 5.71 -1.73 2.66
vertex 5.31 -1.7 2.73
vertex 5.38 -1.5 2.59
endloop
endfacet
facet normal 0.19 0.51 0.84
outer loop
vertex 6.02 -0.74 4.26
vertex 5.77 -0.55 4.21
vertex 5.71 -0.71 4.32
endloop
endfacet
facet normal -0.19 -0.51 -0.84
outer loop
vertex 5.71 -1.73 2.66
vertex 5.51 -1.84 2.77
vertex 5.31 -1.7 2.73
endloop
endfacet
facet normal 0.19 0.51 0.84
outer loop
vertex 6.02 -0.74 4.26
vertex 5.71 -0.71 4.32
vertex 5.87 -0.82 4.35
endloop
endfacet
facet normal 0.91 0.14 -0.39
outer loop
vertex 6.02 -0.74 4.26
vertex 5.95 -0.6 4.14
vertex 6.15 0.04 4.85
endloop
endfacet
facet normal 0.91 0.14 -0.39
outer loop
vertex 6.02 -0.74 4.26
vertex 6.15 0.04 4.85
vertex 6.18 -0.02 4.9
endloop
endfacet
facet normal -0.05 0.75 -0.66
outer loop
vertex 5.95 -0.6 4.14
vertex 5.76 -0.57 4.19
vertex 6.07 0.05 4.87
endloop
endfacet
facet normal -0.05 0.75 -0.66
outer loop
vertex 5.95 -0.6 4.14
vertex 6.07 0.05 4.87
vertex 6.15 0.04 4.85
endloop
endfacet
facet normal -0.92 0.4 0.05
outer loop
vertex 5.76 -0.57 4.19
vertex 5.71 -0.69 4.34
vertex 6.05 0 4.93
endloop
endfacet
facet normal -0.92 0.4 0.05
outer loop
vertex 5.76 -0.57 4.19
vertex 6.05 0 4.93
vertex 6.07 0.05 4.87
endloop
endfacet
facet normal -0.48 -0.43 0.76
outer loop
vertex 5.71 -0.69 4.34
vertex 5.88 -0.8 4.38
vertex 6.12 -0.05 4.95
endloop
endfacet
facet normal -0.48 -0.43 0.76
outer loop
vertex 5.71 -0.69 4.34
vertex 6.12 -0.05 4.95
vertex 6.05 0 4.93
endloop
endfacet
facet normal 0.65 -0.58 0.49
outer loop
vertex 5.88 -0.8 4.38
vertex 6.02 -0.74 4.26
vertex 6.18 -0.02 4.9
endloop
endfacet
facet normal 0.65 -0.58 0.49
outer loop
vertex 5.88 -0.8 4.38
vertex 6.18 -0.02 4.9
vertex 6.12 -0.05 4.95
endloop
endfacet
facet normal -0.26 -0.71 -0.66
outer loop
vertex 6.02 -0.74 4.26
vertex 5.76 -0.57 4.19
vertex 5.95 -0.6 4.14
endloop
endfacet
facet normal 0.26 0.71 0.66
outer loop
vertex 6.18 -0.02 4.9
vertex 6.15 0.04 4.85
vertex 6.07 0.05 4.87
endloop
endfacet
facet normal -0.26 -0.71 -0.66
outer loop
vertex 6.02 -0.74 4.26
vertex 5.71 -0.69 4.34
vertex 5.76 -0.57 4.19
endloop
endfacet
facet normal 0.26 0.71 0.66
outer loop
vertex 6.18 -0.02 4.9
vertex 6.07 0.05 4.87
vertex 6.05 0 4.93
endloop
endfacet
facet normal -0.26 -0.71 -0.66
outer loop
vertex 6.02 -0.74 4.26
vertex 5.88 -0.8 4.38
vertex 5.71 -0.69 4.34
endloop
endfacet
facet normal 0.26 0.71 0.66
outer loop
vertex 6.18 -0.02 4.9
vertex 6.05 0 4.93
vertex 6.12 -0.05 4.95
endloop
endfacet
facet normal 0.95 0.1 -0.29
outer loop
vertex 6.18 -1.97 2.64
vertex 6.13 -1.75 2.53
vertex 6.5 -0.94 4.03
endloop
endfacet
facet normal 0.95 0.1 -0.29
outer loop
vertex 6.18 -1.97 2.64
vertex 6.5 -0.94 4.03
vertex 6.55 -1.11 4.12
endloop
endfacet
facet normal 0.08 0.87 -0.49
outer loop
vertex 6.13 -1.75 2.53
vertex 5.88 -1.7 2.57
vertex 6.31 -0.9 4.07
endloop
endfacet
facet normal 0.08 0.87 -0.49
outer loop
vertex 6.13 -1.75 2.53
vertex 6.31 -0.9 4.07
vertex 6.5 -0.94 4.03
endloop
endfacet
facet normal -0.89 0.45 0.02
outer loop
vertex 5.88 -1.7 2.57
vertex 5.79 -1.9 2.7
vertex 6.24 -1.05 4.17
endloop
endfacet
facet normal -0.89 0.45 0.02
outer loop
vertex 5.88 -1.7 2.57
vertex 6.24 -1.05 4.17
vertex 6.31 -0.9 4.07
endloop
endfacet
facet normal -0.62 -0.58 0.53
outer loop
vertex 5.79 -1.9 2.7
vertex 5.97 -2.06 2.74
vertex 6.39 -1.18 4.2
endloop
endfacet
facet normal -0.62 -0.58 0.53
outer loop
vertex 5.79 -1.9 2.7
vertex 6.39 -1.18 4.2
vertex 6.24 -1.05 4.17
endloop
endfacet
facet normal 0.51 -0.79 0.33
outer loop
vertex 5.97 -2.06 2.74
vertex 6.18 -1.97 2.64
vertex 6.55 -1.11 4.12
endloop
endfacet
facet normal 0.51 -0.79 0.33
outer loop
vertex 5.97 -2.06 2.74
vertex 6.55 -1.11 4.12
vertex 6.39 -1.18 4.2
endloop
endfacet
facet normal -0.23 -0.48 -0.85
outer loop
vertex 6.18 -1.97 2.64
vertex 5.88 -1.7 2.57
vertex 6.13 -1.75 2.53
endloop
endfacet
facet normal 0.23 0.48 0.85
outer loop
vertex 6.55 -1.11 4.12
vertex 6.5 -0.94 4.03
vertex 6.31 -0.9 4.07
endloop
endfacet
facet normal -0.23 -0.48 -0.85
outer loop
vertex 6.18 -1.97 2.64
vertex 5.79 -1.9 2.7
vertex 5.88 -1.7 2.57
endloop
endfacet
facet normal 0.23 0.48 0.85
outer loop
vertex 6.55 -1.11 4.12
vertex 6.31 -0.9 4.07
vertex 6.24 -1.05 4.17
endloop
endfacet
facet normal -0.23 -0.48 -0.85
outer loop
vertex 6.18 -1.97 2.64
vertex 5.97 -2.06 2.74
vertex 5.79 -1.9 2.7
endloop
endfacet
facet normal 0.23 0.48 0.85
outer loop
vertex 6.55 -1.11 4.12
vertex 6.24 -1.05 4.17
vertex 6.39 -1.18 4.2
endloop
endfacet
facet normal 0.92 0 -0.39
outer loop
vertex 6.54 -1.12 4.12
vertex 6.49 -0.97 3.99
vertex 6.74 -0.47 4.58
endloop
endfacet
facet normal 0.92 0 -0.39
outer loop
vertex 6.54 -1.12 4.12
vertex 6.74 -0.47 4.58
vertex 6.76 -0.53 4.63
endloop
endfacet
facet normal 0.06 0.74 -0.67
outer loop
vertex 6.49 -0.97 3.99
vertex 6.31 -0.92 4.04
vertex 6.66 -0.44 4.6
endloop
endfacet
facet normal 0.06 0.74 -0.67
outer loop
vertex 6.49 -0.97 3.99
vertex 6.66 -0.44 4.6
vertex 6.74 -0.47 4.58
endloop
endfacet
facet normal -0.84 0.55 0.06
outer loop
vertex 6.31 -0.92 4.04
vertex 6.25 -1.03 4.19
vertex 6.63 -0.49 4.66
endloop
endfacet
facet normal -0.84 0.55 0.06
outer loop
vertex 6.31 -0.92 4.04
vertex 6.63 -0.49 4.66
vertex 6.66 -0.44 4.6
endloop
endfacet
facet normal -0.53 -0.31 0.79
outer loop
vertex 6.25 -1.03 4.19
vertex 6.39 -1.15 4.24
vertex 6.7 -0.54 4.68
endloop
endfacet
facet normal -0.53 -0.31 0.79
outer loop
vertex 6.25 -1.03 4.19
vertex 6.7 -0.54 4.68
vertex 6.63 -0.49 4.66
endloop
endfacet
facet normal 0.56 -0.65 0.51
outer loop
vertex 6.39 -1.15 4.24
vertex 6.54 -1.12 4.12
vertex 6.76 -0.53 4.63
endloop
endfacet
facet normal 0.56 -0.65 0.51
outer loop
vertex 6.39 -1.15 4.24
vertex 6.76 -0.53 4.63
vertex 6.7 -0.54 4.68
endloop
endfacet
facet normal -0.37 -0.67 -0.64
outer loop
vertex 6.54 -1.12 4.12
vertex 6.31 -0.92 4.04
vertex 6.49 -0.97 3.99
endloop
endfacet
facet normal 0.37 0.67 0.64
outer loop
vertex 6.76 -0.53 4.63
vertex 6.74 -0.47 4.58
vertex 6.66 -0.44 4.6
endloop
endfacet
facet normal -0.37 -0.67 -0.64
outer loop
vertex 6.54 -1.12 4.12
vertex 6.25 -1.03 4.19
vertex 6.31 -0.92 4.04
endloop
endfacet
facet normal 0.37 0.67 0.64
outer loop
vertex 6.76 -0.53 4.63
vertex 6.66 -0.44 4.6
vertex 6.63 -0.49 4.66
endloop
endfacet
facet normal -0.37 -0.67 -0.64
outer loop
vertex 6.54 -1.12 4.12
vertex 6.39 -1.15 4.24
vertex 6.25 -1.03 4.19
endloop
endfacet
facet normal 0.37 0.67 0.64
outer loop
vertex 6.76 -0.53 4.63
vertex 6.63 -0.49 4.66
vertex 6.7 -0.54 4.68
endloop
endfacet
facet normal 0.94 -0.11 -0.32
outer loop
vertex 6.39 -2.37 2.5
vertex 6.37 -2.14 2.39
vertex 6.87 -1.48 3.64
endloop
endfacet
facet normal 0.94 -0.11 -0.32
outer loop
vertex 6.39 -2.37 2.5
vertex 6.87 -1.48 3.64
vertex 6.88 -1.66 3.73
endloop
endfacet
facet normal 0.24 0.82 -0.52
outer loop
vertex 6.37 -2.14 2.39
vertex 6.14 -2.04 2.43
vertex 6.69 -1.41 3.67
endloop
endfacet
facet normal 0.24 0.82 -0.52
outer loop
vertex 6.37 -2.14 2.39
vertex 6.69 -1.41 3.67
vertex 6.87 -1.48 3.64
endloop
endfacet
facet normal -0.78 0.63 0.02
outer loop
vertex 6.14 -2.04 2.43
vertex 6.02 -2.21 2.58
vertex 6.59 -1.54 3.79
endloop
endfacet
facet normal -0.78 0.63 0.02
outer loop
vertex 6.14 -2.04 2.43
vertex 6.59 -1.54 3.79
vertex 6.69 -1.41 3.67
endloop
endfacet
facet normal -0.71 -0.41 0.57
outer loop
vertex 6.02 -2.21 2.58
vertex 6.17 -2.41 2.62
vertex 6.71 -1.69 3.82
endloop
endfacet
facet normal -0.71 -0.41 0.57
outer loop
vertex 6.02 -2.21 2.58
vertex 6.71 -1.69 3.82
vertex 6.59 -1.54 3.79
endloop
endfacet
facet normal 0.35 -0.86 0.36
outer loop
vertex 6.17 -2.41 2.62
vertex 6.39 -2.37 2.5
vertex 6.88 -1.66 3.73
endloop
endfacet
facet normal 0.35 -0.86 0.36
outer loop
vertex 6.17 -2.41 2.62
vertex 6.88 -1.66 3.73
vertex 6.71 -1.69 3.82
endloop
endfacet
facet normal -0.35 -0.45 -0.82
outer loop
vertex 6.39 -2.37 2.5
vertex 6.14 -2.04 2.43
vertex 6.37 -2.14 2.39
endloop
endfacet
facet normal 0.35 0.45 0.82
outer loop
vertex 6.88 -1.66 3.73
vertex 6.87 -1.48 3.64
vertex 6.69 -1.41 3.67
endloop
endfacet
facet normal -0.35 -0.45 -0.82
outer loop
vertex 6.39 -2.37 2.5
vertex 6.02 -2.21 2.58
vertex 6.14 -2.04 2.43
endloop
endfacet
facet normal 0.35 0.45 0.82
outer loop
vertex 6.88 -1.66 3.73
vertex 6.69 -1.41 3.67
vertex 6.59 -1.54 3.79
endloop
endfacet
facet normal -0.35 -0.45 -0.82
outer loop
vertex 6.39 -2.37 2.5
vertex 6.17 -2.41 2.62
vertex 6.02 -2.21 2.58
endloop
endfacet
facet normal 0.35 0.45 0.82
outer loop
vertex 6.88 -1.66 3.73
vertex 6.59 -1.54 3.79
vertex 6.71 -1.69 3.82
endloop
endfacet
facet normal 0.8 -0.36 -0.48
outer loop
vertex 6.86 -1.68 3.73
vertex 6.83 -1.55 3.58
vertex 7.2 -1.17 3.92
endloop
endfacet
facet normal 0.8 -0.36 -0.48
outer loop
vertex 6.86 -1.68 3.73
vertex 7.2 -1.17 3.92
vertex 7.21 -1.23 3.98
endloop
endfacet
facet normal 0.16 0.56 -0.81
outer loop
vertex 6.83 -1.55 3.58
vertex 6.68 -1.43 3.64
vertex 7.14 -1.12 3.95
endloop
endfacet
facet normal 0.16 0.56 -0.81
outer loop
vertex 6.83 -1.55 3.58
vertex 7.14 -1.12 3.95
vertex 7.2 -1.17 3.92
endloop
endfacet
facet normal -0.58 0.81 0.05
outer loop
vertex 6.68 -1.43 3.64
vertex 6.62 -1.48 3.82
vertex 7.11 -1.14 4.02
endloop
endfacet
facet normal -0.58 0.81 0.05
outer loop
vertex 6.68 -1.43 3.64
vertex 7.11 -1.14 4.02
vertex 7.14 -1.12 3.95
endloop
endfacet
facet normal -0.41 0.04 0.91
outer loop
vertex 6.62 -1.48 3.82
vertex 6.73 -1.64 3.87
vertex 7.16 -1.21 4.05
endloop
endfacet
facet normal -0.41 0.04 0.91
outer loop
vertex 6.62 -1.48 3.82
vertex 7.16 -1.21 4.05
vertex 7.11 -1.14 4.02
endloop
endfacet
facet normal 0.45 -0.68 0.58
outer loop
vertex 6.73 -1.64 3.87
vertex 6.86 -1.68 3.73
vertex 7.21 -1.23 3.98
endloop
endfacet
facet normal 0.45 -0.68 0.58
outer loop
vertex 6.73 -1.64 3.87
vertex 7.21 -1.23 3.98
vertex 7.16 -1.21 4.05
endloop
endfacet
facet normal -0.68 -0.61 -0.41
outer loop
vertex 6.86 -1.68 3.73
vertex 6.68 -1.43 3.64
vertex 6.83 -1.55 3.58
endloop
endfacet
facet normal 0.68 0.61 0.41
outer loop
vertex 7.21 -1.23 3.98
vertex 7.2 -1.17 3.92
vertex 7.14 -1.12 3.95
endloop
endfacet
facet normal -0.68 -0.61 -0.41
outer loop
vertex 6.86 -1.68 3.73
vertex 6.62 -1.48 3.82
vertex 6.68 -1.43 3.64
endloop
endfacet
facet normal 0.68 0.61 0.41
outer loop
vertex 7.21 -1.23 3.98
vertex 7.14 -1.12 3.95
vertex 7.11 -1.14 4.02
endloop
endfacet
facet normal -0.68 -0.61 -0.41
outer loop
vertex 6.86 -1.68 3.73
vertex 6.73 -1.64 3.87
vertex 6.62 -1.48 3.82
endloop
endfacet
facet normal 0.68 0.61 0.41
outer loop
vertex 7.21 -1.23 3.98
vertex 7.11 -1.14 4.02
vertex 7.16 -1.21 4.05
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.2 4.28 3.2
vertex -2.82 4.28 3.2
vertex -2.82 4.66 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.2 4.28 3.2
vertex -2.82 4.66 3.2
vertex -3.2 4.66 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.2 4.66 2.5
vertex -2.82 4.66 2.5
vertex -2.82 4.28 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.2 4.66 2.5
vertex -2.82 4.28 2.5
vertex -3.2 4.28 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.2 4.28 2.5
vertex -2.82 4.28 2.5
vertex -2.82 4.28 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.2 4.28 2.5
vertex -2.82 4.28 3.2
vertex -3.2 4.28 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.82 4.66 2.5
vertex -3.2 4.66 2.5
vertex -3.2 4.66 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.82 4.66 2.5
vertex -3.2 4.66 3.2
vertex -2.82 4.66 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.2 4.66 2.5
vertex -3.2 4.28 2.5
vertex -3.2 4.28 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.2 4.66 2.5
vertex -3.2 4.28 3.2
vertex -3.2 4.66 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.82 4.28 2.5
vertex -2.82 4.66 2.5
vertex -2.82 4.66 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.82 4.28 2.5
vertex -2.82 4.66 3.2
vertex -2.82 4.28 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.36 4.28 3.2
vertex -1.98 4.28 3.2
vertex -1.98 4.66 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.36 4.28 3.2
vertex -1.98 4.66 3.2
vertex -2.36 4.66 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.36 4.66 2.5
vertex -1.98 4.66 2.5
vertex -1.98 4.28 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.36 4.66 2.5
vertex -1.98 4.28 2.5
vertex -2.36 4.28 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.36 4.28 2.5
vertex -1.98 4.28 2.5
vertex -1.98 4.28 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.36 4.28 2.5
vertex -1.98 4.28 3.2
vertex -2.36 4.28 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.98 4.66 2.5
vertex -2.36 4.66 2.5
vertex -2.36 4.66 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.98 4.66 2.5
vertex -2.36 4.66 3.2
vertex -1.98 4.66 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.36 4.66 2.5
vertex -2.36 4.28 2.5
vertex -2.36 4.28 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.36 4.66 2.5
vertex -2.36 4.28 3.2
vertex -2.36 4.66 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.98 4.28 2.5
vertex -1.98 4.66 2.5
vertex -1.98 4.66 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.98 4.28 2.5
vertex -1.98 4.66 3.2
vertex -1.98 4.28 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.2 3.86 3.2
vertex -2.82 3.86 3.2
vertex -2.82 4.24 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.2 3.86 3.2
vertex -2.82 4.24 3.2
vertex -3.2 4.24 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.2 4.24 2.5
vertex -2.82 4.24 2.5
vertex -2.82 3.86 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.2 4.24 2.5
vertex -2.82 3.86 2.5
vertex -3.2 3.86 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.2 3.86 2.5
vertex -2.82 3.86 2.5
vertex -2.82 3.86 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.2 3.86 2.5
vertex -2.82 3.86 3.2
vertex -3.2 3.86 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.82 4.24 2.5
vertex -3.2 4.24 2.5
vertex -3.2 4.24 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.82 4.24 2.5
vertex -3.2 4.24 3.2
vertex -2.82 4.24 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.2 4.24 2.5
vertex -3.2 3.86 2.5
vertex -3.2 3.86 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.2 4.24 2.5
vertex -3.2 3.86 3.2
vertex -3.2 4.24 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.82 3.86 2.5
vertex -2.82 4.24 2.5
vertex -2.82 4.24 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.82 3.86 2.5
vertex -2.82 4.24 3.2
vertex -2.82 3.86 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.36 3.86 3.2
vertex -1.98 3.86 3.2
vertex -1.98 4.24 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.36 3.86 3.2
vertex -1.98 4.24 3.2
vertex -2.36 4.24 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.36 4.24 2.5
vertex -1.98 4.24 2.5
vertex -1.98 3.86 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.36 4.24 2.5
vertex -1.98 3.86 2.5
vertex -2.36 3.86 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.36 3.86 2.5
vertex -1.98 3.86 2.5
vertex -1.98 3.86 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.36 3.86 2.5
vertex -1.98 3.86 3.2
vertex -2.36 3.86 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.98 4.24 2.5
vertex -2.36 4.24 2.5
vertex -2.36 4.24 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.98 4.24 2.5
vertex -2.36 4.24 3.2
vertex -1.98 4.24 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.36 4.24 2.5
vertex -2.36 3.86 2.5
vertex -2.36 3.86 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.36 4.24 2.5
vertex -2.36 3.86 3.2
vertex -2.36 4.24 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.98 3.86 2.5
vertex -1.98 4.24 2.5
vertex -1.98 4.24 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.98 3.86 2.5
vertex -1.98 4.24 3.2
vertex -1.98 3.86 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.2 3.44 3.2
vertex -2.82 3.44 3.2
vertex -2.82 3.82 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.2 3.44 3.2
vertex -2.82 3.82 3.2
vertex -3.2 3.82 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.2 3.82 2.5
vertex -2.82 3.82 2.5
vertex -2.82 3.44 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.2 3.82 2.5
vertex -2.82 3.44 2.5
vertex -3.2 3.44 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.2 3.44 2.5
vertex -2.82 3.44 2.5
vertex -2.82 3.44 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.2 3.44 2.5
vertex -2.82 3.44 3.2
vertex -3.2 3.44 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.82 3.82 2.5
vertex -3.2 3.82 2.5
vertex -3.2 3.82 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.82 3.82 2.5
vertex -3.2 3.82 3.2
vertex -2.82 3.82 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.2 3.82 2.5
vertex -3.2 3.44 2.5
vertex -3.2 3.44 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.2 3.82 2.5
vertex -3.2 3.44 3.2
vertex -3.2 3.82 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.82 3.44 2.5
vertex -2.82 3.82 2.5
vertex -2.82 3.82 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.82 3.44 2.5
vertex -2.82 3.82 3.2
vertex -2.82 3.44 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.78 3.44 3.2
vertex -2.4 3.44 3.2
vertex -2.4 3.82 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.78 3.44 3.2
vertex -2.4 3.82 3.2
vertex -2.78 3.82 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.78 3.82 2.5
vertex -2.4 3.82 2.5
vertex -2.4 3.44 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.78 3.82 2.5
vertex -2.4 3.44 2.5
vertex -2.78 3.44 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.78 3.44 2.5
vertex -2.4 3.44 2.5
vertex -2.4 3.44 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.78 3.44 2.5
vertex -2.4 3.44 3.2
vertex -2.78 3.44 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.4 3.82 2.5
vertex -2.78 3.82 2.5
vertex -2.78 3.82 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.4 3.82 2.5
vertex -2.78 3.82 3.2
vertex -2.4 3.82 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.78 3.82 2.5
vertex -2.78 3.44 2.5
vertex -2.78 3.44 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.78 3.82 2.5
vertex -2.78 3.44 3.2
vertex -2.78 3.82 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.4 3.44 2.5
vertex -2.4 3.82 2.5
vertex -2.4 3.82 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.4 3.44 2.5
vertex -2.4 3.82 3.2
vertex -2.4 3.44 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.36 3.44 3.2
vertex -1.98 3.44 3.2
vertex -1.98 3.82 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.36 3.44 3.2
vertex -1.98 3.82 3.2
vertex -2.36 3.82 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.36 3.82 2.5
vertex -1.98 3.82 2.5
vertex -1.98 3.44 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.36 3.82 2.5
vertex -1.98 3.44 2.5
vertex -2.36 3.44 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.36 3.44 2.5
vertex -1.98 3.44 2.5
vertex -1.98 3.44 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.36 3.44 2.5
vertex -1.98 3.44 3.2
vertex -2.36 3.44 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.98 3.82 2.5
vertex -2.36 3.82 2.5
vertex -2.36 3.82 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.98 3.82 2.5
vertex -2.36 3.82 3.2
vertex -1.98 3.82 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.36 3.82 2.5
vertex -2.36 3.44 2.5
vertex -2.36 3.44 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.36 3.82 2.5
vertex -2.36 3.44 3.2
vertex -2.36 3.82 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.98 3.44 2.5
vertex -1.98 3.82 2.5
vertex -1.98 3.82 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.98 3.44 2.5
vertex -1.98 3.82 3.2
vertex -1.98 3.44 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.2 3.02 3.2
vertex -2.82 3.02 3.2
vertex -2.82 3.4 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.2 3.02 3.2
vertex -2.82 3.4 3.2
vertex -3.2 3.4 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.2 3.4 2.5
vertex -2.82 3.4 2.5
vertex -2.82 3.02 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.2 3.4 2.5
vertex -2.82 3.02 2.5
vertex -3.2 3.02 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.2 3.02 2.5
vertex -2.82 3.02 2.5
vertex -2.82 3.02 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.2 3.02 2.5
vertex -2.82 3.02 3.2
vertex -3.2 3.02 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.82 3.4 2.5
vertex -3.2 3.4 2.5
vertex -3.2 3.4 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.82 3.4 2.5
vertex -3.2 3.4 3.2
vertex -2.82 3.4 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.2 3.4 2.5
vertex -3.2 3.02 2.5
vertex -3.2 3.02 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.2 3.4 2.5
vertex -3.2 3.02 3.2
vertex -3.2 3.4 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.82 3.02 2.5
vertex -2.82 3.4 2.5
vertex -2.82 3.4 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.82 3.02 2.5
vertex -2.82 3.4 3.2
vertex -2.82 3.02 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.36 3.02 3.2
vertex -1.98 3.02 3.2
vertex -1.98 3.4 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.36 3.02 3.2
vertex -1.98 3.4 3.2
vertex -2.36 3.4 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.36 3.4 2.5
vertex -1.98 3.4 2.5
vertex -1.98 3.02 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.36 3.4 2.5
vertex -1.98 3.02 2.5
vertex -2.36 3.02 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.36 3.02 2.5
vertex -1.98 3.02 2.5
vertex -1.98 3.02 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.36 3.02 2.5
vertex -1.98 3.02 3.2
vertex -2.36 3.02 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.98 3.4 2.5
vertex -2.36 3.4 2.5
vertex -2.36 3.4 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.98 3.4 2.5
vertex -2.36 3.4 3.2
vertex -1.98 3.4 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.36 3.4 2.5
vertex -2.36 3.02 2.5
vertex -2.36 3.02 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.36 3.4 2.5
vertex -2.36 3.02 3.2
vertex -2.36 3.4 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.98 3.02 2.5
vertex -1.98 3.4 2.5
vertex -1.98 3.4 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.98 3.02 2.5
vertex -1.98 3.4 3.2
vertex -1.98 3.02 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.2 2.6 3.2
vertex -2.82 2.6 3.2
vertex -2.82 2.98 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.2 2.6 3.2
vertex -2.82 2.98 3.2
vertex -3.2 2.98 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.2 2.98 2.5
vertex -2.82 2.98 2.5
vertex -2.82 2.6 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.2 2.98 2.5
vertex -2.82 2.6 2.5
vertex -3.2 2.6 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.2 2.6 2.5
vertex -2.82 2.6 2.5
vertex -2.82 2.6 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.2 2.6 2.5
vertex -2.82 2.6 3.2
vertex -3.2 2.6 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.82 2.98 2.5
vertex -3.2 2.98 2.5
vertex -3.2 2.98 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.82 2.98 2.5
vertex -3.2 2.98 3.2
vertex -2.82 2.98 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.2 2.98 2.5
vertex -3.2 2.6 2.5
vertex -3.2 2.6 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.2 2.98 2.5
vertex -3.2 2.6 3.2
vertex -3.2 2.98 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.82 2.6 2.5
vertex -2.82 2.98 2.5
vertex -2.82 2.98 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.82 2.6 2.5
vertex -2.82 2.98 3.2
vertex -2.82 2.6 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.36 2.6 3.2
vertex -1.98 2.6 3.2
vertex -1.98 2.98 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.36 2.6 3.2
vertex -1.98 2.98 3.2
vertex -2.36 2.98 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.36 2.98 2.5
vertex -1.98 2.98 2.5
vertex -1.98 2.6 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.36 2.98 2.5
vertex -1.98 2.6 2.5
vertex -2.36 2.6 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.36 2.6 2.5
vertex -1.98 2.6 2.5
vertex -1.98 2.6 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -2.36 2.6 2.5
vertex -1.98 2.6 3.2
vertex -2.36 2.6 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.98 2.98 2.5
vertex -2.36 2.98 2.5
vertex -2.36 2.98 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.98 2.98 2.5
vertex -2.36 2.98 3.2
vertex -1.98 2.98 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.36 2.98 2.5
vertex -2.36 2.6 2.5
vertex -2.36 2.6 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.36 2.98 2.5
vertex -2.36 2.6 3.2
vertex -2.36 2.98 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.98 2.6 2.5
vertex -1.98 2.98 2.5
vertex -1.98 2.98 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.98 2.6 2.5
vertex -1.98 2.98 3.2
vertex -1.98 2.6 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.52 4.28 3.2
vertex -1.14 4.28 3.2
vertex -1.14 4.66 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.52 4.28 3.2
vertex -1.14 4.66 3.2
vertex -1.52 4.66 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.52 4.66 2.5
vertex -1.14 4.66 2.5
vertex -1.14 4.28 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.52 4.66 2.5
vertex -1.14 4.28 2.5
vertex -1.52 4.28 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.52 4.28 2.5
vertex -1.14 4.28 2.5
vertex -1.14 4.28 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.52 4.28 2.5
vertex -1.14 4.28 3.2
vertex -1.52 4.28 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.14 4.66 2.5
vertex -1.52 4.66 2.5
vertex -1.52 4.66 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.14 4.66 2.5
vertex -1.52 4.66 3.2
vertex -1.14 4.66 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.52 4.66 2.5
vertex -1.52 4.28 2.5
vertex -1.52 4.28 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.52 4.66 2.5
vertex -1.52 4.28 3.2
vertex -1.52 4.66 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.14 4.28 2.5
vertex -1.14 4.66 2.5
vertex -1.14 4.66 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.14 4.28 2.5
vertex -1.14 4.66 3.2
vertex -1.14 4.28 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.1 4.28 3.2
vertex -0.72 4.28 3.2
vertex -0.72 4.66 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.1 4.28 3.2
vertex -0.72 4.66 3.2
vertex -1.1 4.66 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.1 4.66 2.5
vertex -0.72 4.66 2.5
vertex -0.72 4.28 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.1 4.66 2.5
vertex -0.72 4.28 2.5
vertex -1.1 4.28 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.1 4.28 2.5
vertex -0.72 4.28 2.5
vertex -0.72 4.28 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.1 4.28 2.5
vertex -0.72 4.28 3.2
vertex -1.1 4.28 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.72 4.66 2.5
vertex -1.1 4.66 2.5
vertex -1.1 4.66 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.72 4.66 2.5
vertex -1.1 4.66 3.2
vertex -0.72 4.66 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.1 4.66 2.5
vertex -1.1 4.28 2.5
vertex -1.1 4.28 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.1 4.66 2.5
vertex -1.1 4.28 3.2
vertex -1.1 4.66 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -0.72 4.28 2.5
vertex -0.72 4.66 2.5
vertex -0.72 4.66 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -0.72 4.28 2.5
vertex -0.72 4.66 3.2
vertex -0.72 4.28 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.68 4.28 3.2
vertex -0.3 4.28 3.2
vertex -0.3 4.66 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.68 4.28 3.2
vertex -0.3 4.66 3.2
vertex -0.68 4.66 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.68 4.66 2.5
vertex -0.3 4.66 2.5
vertex -0.3 4.28 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.68 4.66 2.5
vertex -0.3 4.28 2.5
vertex -0.68 4.28 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.68 4.28 2.5
vertex -0.3 4.28 2.5
vertex -0.3 4.28 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.68 4.28 2.5
vertex -0.3 4.28 3.2
vertex -0.68 4.28 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.3 4.66 2.5
vertex -0.68 4.66 2.5
vertex -0.68 4.66 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.3 4.66 2.5
vertex -0.68 4.66 3.2
vertex -0.3 4.66 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.68 4.66 2.5
vertex -0.68 4.28 2.5
vertex -0.68 4.28 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.68 4.66 2.5
vertex -0.68 4.28 3.2
vertex -0.68 4.66 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -0.3 4.28 2.5
vertex -0.3 4.66 2.5
vertex -0.3 4.66 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -0.3 4.28 2.5
vertex -0.3 4.66 3.2
vertex -0.3 4.28 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.52 3.86 3.2
vertex -1.14 3.86 3.2
vertex -1.14 4.24 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.52 3.86 3.2
vertex -1.14 4.24 3.2
vertex -1.52 4.24 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.52 4.24 2.5
vertex -1.14 4.24 2.5
vertex -1.14 3.86 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.52 4.24 2.5
vertex -1.14 3.86 2.5
vertex -1.52 3.86 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.52 3.86 2.5
vertex -1.14 3.86 2.5
vertex -1.14 3.86 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.52 3.86 2.5
vertex -1.14 3.86 3.2
vertex -1.52 3.86 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.14 4.24 2.5
vertex -1.52 4.24 2.5
vertex -1.52 4.24 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.14 4.24 2.5
vertex -1.52 4.24 3.2
vertex -1.14 4.24 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.52 4.24 2.5
vertex -1.52 3.86 2.5
vertex -1.52 3.86 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.52 4.24 2.5
vertex -1.52 3.86 3.2
vertex -1.52 4.24 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.14 3.86 2.5
vertex -1.14 4.24 2.5
vertex -1.14 4.24 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.14 3.86 2.5
vertex -1.14 4.24 3.2
vertex -1.14 3.86 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.68 3.86 3.2
vertex -0.3 3.86 3.2
vertex -0.3 4.24 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.68 3.86 3.2
vertex -0.3 4.24 3.2
vertex -0.68 4.24 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.68 4.24 2.5
vertex -0.3 4.24 2.5
vertex -0.3 3.86 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.68 4.24 2.5
vertex -0.3 3.86 2.5
vertex -0.68 3.86 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.68 3.86 2.5
vertex -0.3 3.86 2.5
vertex -0.3 3.86 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.68 3.86 2.5
vertex -0.3 3.86 3.2
vertex -0.68 3.86 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.3 4.24 2.5
vertex -0.68 4.24 2.5
vertex -0.68 4.24 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.3 4.24 2.5
vertex -0.68 4.24 3.2
vertex -0.3 4.24 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.68 4.24 2.5
vertex -0.68 3.86 2.5
vertex -0.68 3.86 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.68 4.24 2.5
vertex -0.68 3.86 3.2
vertex -0.68 4.24 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -0.3 3.86 2.5
vertex -0.3 4.24 2.5
vertex -0.3 4.24 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -0.3 3.86 2.5
vertex -0.3 4.24 3.2
vertex -0.3 3.86 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.52 3.44 3.2
vertex -1.14 3.44 3.2
vertex -1.14 3.82 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.52 3.44 3.2
vertex -1.14 3.82 3.2
vertex -1.52 3.82 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.52 3.82 2.5
vertex -1.14 3.82 2.5
vertex -1.14 3.44 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.52 3.82 2.5
vertex -1.14 3.44 2.5
vertex -1.52 3.44 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.52 3.44 2.5
vertex -1.14 3.44 2.5
vertex -1.14 3.44 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.52 3.44 2.5
vertex -1.14 3.44 3.2
vertex -1.52 3.44 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.14 3.82 2.5
vertex -1.52 3.82 2.5
vertex -1.52 3.82 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.14 3.82 2.5
vertex -1.52 3.82 3.2
vertex -1.14 3.82 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.52 3.82 2.5
vertex -1.52 3.44 2.5
vertex -1.52 3.44 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.52 3.82 2.5
vertex -1.52 3.44 3.2
vertex -1.52 3.82 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.14 3.44 2.5
vertex -1.14 3.82 2.5
vertex -1.14 3.82 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.14 3.44 2.5
vertex -1.14 3.82 3.2
vertex -1.14 3.44 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.68 3.44 3.2
vertex -0.3 3.44 3.2
vertex -0.3 3.82 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.68 3.44 3.2
vertex -0.3 3.82 3.2
vertex -0.68 3.82 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.68 3.82 2.5
vertex -0.3 3.82 2.5
vertex -0.3 3.44 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.68 3.82 2.5
vertex -0.3 3.44 2.5
vertex -0.68 3.44 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.68 3.44 2.5
vertex -0.3 3.44 2.5
vertex -0.3 3.44 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.68 3.44 2.5
vertex -0.3 3.44 3.2
vertex -0.68 3.44 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.3 3.82 2.5
vertex -0.68 3.82 2.5
vertex -0.68 3.82 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.3 3.82 2.5
vertex -0.68 3.82 3.2
vertex -0.3 3.82 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.68 3.82 2.5
vertex -0.68 3.44 2.5
vertex -0.68 3.44 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.68 3.82 2.5
vertex -0.68 3.44 3.2
vertex -0.68 3.82 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -0.3 3.44 2.5
vertex -0.3 3.82 2.5
vertex -0.3 3.82 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -0.3 3.44 2.5
vertex -0.3 3.82 3.2
vertex -0.3 3.44 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.52 3.02 3.2
vertex -1.14 3.02 3.2
vertex -1.14 3.4 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.52 3.02 3.2
vertex -1.14 3.4 3.2
vertex -1.52 3.4 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.52 3.4 2.5
vertex -1.14 3.4 2.5
vertex -1.14 3.02 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.52 3.4 2.5
vertex -1.14 3.02 2.5
vertex -1.52 3.02 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.52 3.02 2.5
vertex -1.14 3.02 2.5
vertex -1.14 3.02 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.52 3.02 2.5
vertex -1.14 3.02 3.2
vertex -1.52 3.02 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.14 3.4 2.5
vertex -1.52 3.4 2.5
vertex -1.52 3.4 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.14 3.4 2.5
vertex -1.52 3.4 3.2
vertex -1.14 3.4 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.52 3.4 2.5
vertex -1.52 3.02 2.5
vertex -1.52 3.02 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.52 3.4 2.5
vertex -1.52 3.02 3.2
vertex -1.52 3.4 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.14 3.02 2.5
vertex -1.14 3.4 2.5
vertex -1.14 3.4 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.14 3.02 2.5
vertex -1.14 3.4 3.2
vertex -1.14 3.02 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.68 3.02 3.2
vertex -0.3 3.02 3.2
vertex -0.3 3.4 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.68 3.02 3.2
vertex -0.3 3.4 3.2
vertex -0.68 3.4 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.68 3.4 2.5
vertex -0.3 3.4 2.5
vertex -0.3 3.02 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.68 3.4 2.5
vertex -0.3 3.02 2.5
vertex -0.68 3.02 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.68 3.02 2.5
vertex -0.3 3.02 2.5
vertex -0.3 3.02 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.68 3.02 2.5
vertex -0.3 3.02 3.2
vertex -0.68 3.02 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.3 3.4 2.5
vertex -0.68 3.4 2.5
vertex -0.68 3.4 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.3 3.4 2.5
vertex -0.68 3.4 3.2
vertex -0.3 3.4 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.68 3.4 2.5
vertex -0.68 3.02 2.5
vertex -0.68 3.02 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.68 3.4 2.5
vertex -0.68 3.02 3.2
vertex -0.68 3.4 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -0.3 3.02 2.5
vertex -0.3 3.4 2.5
vertex -0.3 3.4 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -0.3 3.02 2.5
vertex -0.3 3.4 3.2
vertex -0.3 3.02 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.52 2.6 3.2
vertex -1.14 2.6 3.2
vertex -1.14 2.98 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.52 2.6 3.2
vertex -1.14 2.98 3.2
vertex -1.52 2.98 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.52 2.98 2.5
vertex -1.14 2.98 2.5
vertex -1.14 2.6 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.52 2.98 2.5
vertex -1.14 2.6 2.5
vertex -1.52 2.6 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.52 2.6 2.5
vertex -1.14 2.6 2.5
vertex -1.14 2.6 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.52 2.6 2.5
vertex -1.14 2.6 3.2
vertex -1.52 2.6 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.14 2.98 2.5
vertex -1.52 2.98 2.5
vertex -1.52 2.98 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -1.14 2.98 2.5
vertex -1.52 2.98 3.2
vertex -1.14 2.98 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.52 2.98 2.5
vertex -1.52 2.6 2.5
vertex -1.52 2.6 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.52 2.98 2.5
vertex -1.52 2.6 3.2
vertex -1.52 2.98 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.14 2.6 2.5
vertex -1.14 2.98 2.5
vertex -1.14 2.98 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -1.14 2.6 2.5
vertex -1.14 2.98 3.2
vertex -1.14 2.6 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.1 2.6 3.2
vertex -0.72 2.6 3.2
vertex -0.72 2.98 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.1 2.6 3.2
vertex -0.72 2.98 3.2
vertex -1.1 2.98 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.1 2.98 2.5
vertex -0.72 2.98 2.5
vertex -0.72 2.6 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.1 2.98 2.5
vertex -0.72 2.6 2.5
vertex -1.1 2.6 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.1 2.6 2.5
vertex -0.72 2.6 2.5
vertex -0.72 2.6 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -1.1 2.6 2.5
vertex -0.72 2.6 3.2
vertex -1.1 2.6 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.72 2.98 2.5
vertex -1.1 2.98 2.5
vertex -1.1 2.98 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.72 2.98 2.5
vertex -1.1 2.98 3.2
vertex -0.72 2.98 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.1 2.98 2.5
vertex -1.1 2.6 2.5
vertex -1.1 2.6 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.1 2.98 2.5
vertex -1.1 2.6 3.2
vertex -1.1 2.98 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -0.72 2.6 2.5
vertex -0.72 2.98 2.5
vertex -0.72 2.98 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -0.72 2.6 2.5
vertex -0.72 2.98 3.2
vertex -0.72 2.6 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.68 2.6 3.2
vertex -0.3 2.6 3.2
vertex -0.3 2.98 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.68 2.6 3.2
vertex -0.3 2.98 3.2
vertex -0.68 2.98 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.68 2.98 2.5
vertex -0.3 2.98 2.5
vertex -0.3 2.6 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.68 2.98 2.5
vertex -0.3 2.6 2.5
vertex -0.68 2.6 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.68 2.6 2.5
vertex -0.3 2.6 2.5
vertex -0.3 2.6 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.68 2.6 2.5
vertex -0.3 2.6 3.2
vertex -0.68 2.6 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.3 2.98 2.5
vertex -0.68 2.98 2.5
vertex -0.68 2.98 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.3 2.98 2.5
vertex -0.68 2.98 3.2
vertex -0.3 2.98 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.68 2.98 2.5
vertex -0.68 2.6 2.5
vertex -0.68 2.6 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -0.68 2.98 2.5
vertex -0.68 2.6 3.2
vertex -0.68 2.98 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -0.3 2.6 2.5
vertex -0.3 2.98 2.5
vertex -0.3 2.98 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -0.3 2.6 2.5
vertex -0.3 2.98 3.2
vertex -0.3 2.6 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.16 4.28 3.2
vertex 0.54 4.28 3.2
vertex 0.54 4.66 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.16 4.28 3.2
vertex 0.54 4.66 3.2
vertex 0.16 4.66 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.16 4.66 2.5
vertex 0.54 4.66 2.5
vertex 0.54 4.28 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.16 4.66 2.5
vertex 0.54 4.28 2.5
vertex 0.16 4.28 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.16 4.28 2.5
vertex 0.54 4.28 2.5
vertex 0.54 4.28 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.16 4.28 2.5
vertex 0.54 4.28 3.2
vertex 0.16 4.28 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.54 4.66 2.5
vertex 0.16 4.66 2.5
vertex 0.16 4.66 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.54 4.66 2.5
vertex 0.16 4.66 3.2
vertex 0.54 4.66 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.16 4.66 2.5
vertex 0.16 4.28 2.5
vertex 0.16 4.28 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.16 4.66 2.5
vertex 0.16 4.28 3.2
vertex 0.16 4.66 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.54 4.28 2.5
vertex 0.54 4.66 2.5
vertex 0.54 4.66 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.54 4.28 2.5
vertex 0.54 4.66 3.2
vertex 0.54 4.28 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1 4.28 3.2
vertex 1.38 4.28 3.2
vertex 1.38 4.66 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1 4.28 3.2
vertex 1.38 4.66 3.2
vertex 1 4.66 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1 4.66 2.5
vertex 1.38 4.66 2.5
vertex 1.38 4.28 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1 4.66 2.5
vertex 1.38 4.28 2.5
vertex 1 4.28 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1 4.28 2.5
vertex 1.38 4.28 2.5
vertex 1.38 4.28 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1 4.28 2.5
vertex 1.38 4.28 3.2
vertex 1 4.28 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.38 4.66 2.5
vertex 1 4.66 2.5
vertex 1 4.66 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.38 4.66 2.5
vertex 1 4.66 3.2
vertex 1.38 4.66 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1 4.66 2.5
vertex 1 4.28 2.5
vertex 1 4.28 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1 4.66 2.5
vertex 1 4.28 3.2
vertex 1 4.66 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.38 4.28 2.5
vertex 1.38 4.66 2.5
vertex 1.38 4.66 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.38 4.28 2.5
vertex 1.38 4.66 3.2
vertex 1.38 4.28 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.16 3.86 3.2
vertex 0.54 3.86 3.2
vertex 0.54 4.24 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.16 3.86 3.2
vertex 0.54 4.24 3.2
vertex 0.16 4.24 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.16 4.24 2.5
vertex 0.54 4.24 2.5
vertex 0.54 3.86 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.16 4.24 2.5
vertex 0.54 3.86 2.5
vertex 0.16 3.86 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.16 3.86 2.5
vertex 0.54 3.86 2.5
vertex 0.54 3.86 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.16 3.86 2.5
vertex 0.54 3.86 3.2
vertex 0.16 3.86 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.54 4.24 2.5
vertex 0.16 4.24 2.5
vertex 0.16 4.24 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.54 4.24 2.5
vertex 0.16 4.24 3.2
vertex 0.54 4.24 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.16 4.24 2.5
vertex 0.16 3.86 2.5
vertex 0.16 3.86 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.16 4.24 2.5
vertex 0.16 3.86 3.2
vertex 0.16 4.24 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.54 3.86 2.5
vertex 0.54 4.24 2.5
vertex 0.54 4.24 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.54 3.86 2.5
vertex 0.54 4.24 3.2
vertex 0.54 3.86 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.58 3.86 3.2
vertex 0.96 3.86 3.2
vertex 0.96 4.24 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.58 3.86 3.2
vertex 0.96 4.24 3.2
vertex 0.58 4.24 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.58 4.24 2.5
vertex 0.96 4.24 2.5
vertex 0.96 3.86 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.58 4.24 2.5
vertex 0.96 3.86 2.5
vertex 0.58 3.86 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.58 3.86 2.5
vertex 0.96 3.86 2.5
vertex 0.96 3.86 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.58 3.86 2.5
vertex 0.96 3.86 3.2
vertex 0.58 3.86 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.96 4.24 2.5
vertex 0.58 4.24 2.5
vertex 0.58 4.24 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.96 4.24 2.5
vertex 0.58 4.24 3.2
vertex 0.96 4.24 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.58 4.24 2.5
vertex 0.58 3.86 2.5
vertex 0.58 3.86 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.58 4.24 2.5
vertex 0.58 3.86 3.2
vertex 0.58 4.24 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.96 3.86 2.5
vertex 0.96 4.24 2.5
vertex 0.96 4.24 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.96 3.86 2.5
vertex 0.96 4.24 3.2
vertex 0.96 3.86 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1 3.86 3.2
vertex 1.38 3.86 3.2
vertex 1.38 4.24 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1 3.86 3.2
vertex 1.38 4.24 3.2
vertex 1 4.24 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1 4.24 2.5
vertex 1.38 4.24 2.5
vertex 1.38 3.86 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1 4.24 2.5
vertex 1.38 3.86 2.5
vertex 1 3.86 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1 3.86 2.5
vertex 1.38 3.86 2.5
vertex 1.38 3.86 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1 3.86 2.5
vertex 1.38 3.86 3.2
vertex 1 3.86 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.38 4.24 2.5
vertex 1 4.24 2.5
vertex 1 4.24 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.38 4.24 2.5
vertex 1 4.24 3.2
vertex 1.38 4.24 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1 4.24 2.5
vertex 1 3.86 2.5
vertex 1 3.86 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1 4.24 2.5
vertex 1 3.86 3.2
vertex 1 4.24 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.38 3.86 2.5
vertex 1.38 4.24 2.5
vertex 1.38 4.24 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.38 3.86 2.5
vertex 1.38 4.24 3.2
vertex 1.38 3.86 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.16 3.44 3.2
vertex 0.54 3.44 3.2
vertex 0.54 3.82 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.16 3.44 3.2
vertex 0.54 3.82 3.2
vertex 0.16 3.82 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.16 3.82 2.5
vertex 0.54 3.82 2.5
vertex 0.54 3.44 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.16 3.82 2.5
vertex 0.54 3.44 2.5
vertex 0.16 3.44 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.16 3.44 2.5
vertex 0.54 3.44 2.5
vertex 0.54 3.44 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.16 3.44 2.5
vertex 0.54 3.44 3.2
vertex 0.16 3.44 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.54 3.82 2.5
vertex 0.16 3.82 2.5
vertex 0.16 3.82 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.54 3.82 2.5
vertex 0.16 3.82 3.2
vertex 0.54 3.82 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.16 3.82 2.5
vertex 0.16 3.44 2.5
vertex 0.16 3.44 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.16 3.82 2.5
vertex 0.16 3.44 3.2
vertex 0.16 3.82 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.54 3.44 2.5
vertex 0.54 3.82 2.5
vertex 0.54 3.82 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.54 3.44 2.5
vertex 0.54 3.82 3.2
vertex 0.54 3.44 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.58 3.44 3.2
vertex 0.96 3.44 3.2
vertex 0.96 3.82 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.58 3.44 3.2
vertex 0.96 3.82 3.2
vertex 0.58 3.82 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.58 3.82 2.5
vertex 0.96 3.82 2.5
vertex 0.96 3.44 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.58 3.82 2.5
vertex 0.96 3.44 2.5
vertex 0.58 3.44 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.58 3.44 2.5
vertex 0.96 3.44 2.5
vertex 0.96 3.44 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.58 3.44 2.5
vertex 0.96 3.44 3.2
vertex 0.58 3.44 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.96 3.82 2.5
vertex 0.58 3.82 2.5
vertex 0.58 3.82 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.96 3.82 2.5
vertex 0.58 3.82 3.2
vertex 0.96 3.82 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.58 3.82 2.5
vertex 0.58 3.44 2.5
vertex 0.58 3.44 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.58 3.82 2.5
vertex 0.58 3.44 3.2
vertex 0.58 3.82 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.96 3.44 2.5
vertex 0.96 3.82 2.5
vertex 0.96 3.82 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.96 3.44 2.5
vertex 0.96 3.82 3.2
vertex 0.96 3.44 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1 3.44 3.2
vertex 1.38 3.44 3.2
vertex 1.38 3.82 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1 3.44 3.2
vertex 1.38 3.82 3.2
vertex 1 3.82 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1 3.82 2.5
vertex 1.38 3.82 2.5
vertex 1.38 3.44 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1 3.82 2.5
vertex 1.38 3.44 2.5
vertex 1 3.44 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1 3.44 2.5
vertex 1.38 3.44 2.5
vertex 1.38 3.44 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1 3.44 2.5
vertex 1.38 3.44 3.2
vertex 1 3.44 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.38 3.82 2.5
vertex 1 3.82 2.5
vertex 1 3.82 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.38 3.82 2.5
vertex 1 3.82 3.2
vertex 1.38 3.82 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1 3.82 2.5
vertex 1 3.44 2.5
vertex 1 3.44 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1 3.82 2.5
vertex 1 3.44 3.2
vertex 1 3.82 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.38 3.44 2.5
vertex 1.38 3.82 2.5
vertex 1.38 3.82 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.38 3.44 2.5
vertex 1.38 3.82 3.2
vertex 1.38 3.44 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.16 3.02 3.2
vertex 0.54 3.02 3.2
vertex 0.54 3.4 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.16 3.02 3.2
vertex 0.54 3.4 3.2
vertex 0.16 3.4 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.16 3.4 2.5
vertex 0.54 3.4 2.5
vertex 0.54 3.02 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.16 3.4 2.5
vertex 0.54 3.02 2.5
vertex 0.16 3.02 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.16 3.02 2.5
vertex 0.54 3.02 2.5
vertex 0.54 3.02 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.16 3.02 2.5
vertex 0.54 3.02 3.2
vertex 0.16 3.02 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.54 3.4 2.5
vertex 0.16 3.4 2.5
vertex 0.16 3.4 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.54 3.4 2.5
vertex 0.16 3.4 3.2
vertex 0.54 3.4 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.16 3.4 2.5
vertex 0.16 3.02 2.5
vertex 0.16 3.02 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.16 3.4 2.5
vertex 0.16 3.02 3.2
vertex 0.16 3.4 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.54 3.02 2.5
vertex 0.54 3.4 2.5
vertex 0.54 3.4 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.54 3.02 2.5
vertex 0.54 3.4 3.2
vertex 0.54 3.02 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1 3.02 3.2
vertex 1.38 3.02 3.2
vertex 1.38 3.4 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1 3.02 3.2
vertex 1.38 3.4 3.2
vertex 1 3.4 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1 3.4 2.5
vertex 1.38 3.4 2.5
vertex 1.38 3.02 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1 3.4 2.5
vertex 1.38 3.02 2.5
vertex 1 3.02 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1 3.02 2.5
vertex 1.38 3.02 2.5
vertex 1.38 3.02 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1 3.02 2.5
vertex 1.38 3.02 3.2
vertex 1 3.02 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.38 3.4 2.5
vertex 1 3.4 2.5
vertex 1 3.4 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.38 3.4 2.5
vertex 1 3.4 3.2
vertex 1.38 3.4 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1 3.4 2.5
vertex 1 3.02 2.5
vertex 1 3.02 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1 3.4 2.5
vertex 1 3.02 3.2
vertex 1 3.4 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.38 3.02 2.5
vertex 1.38 3.4 2.5
vertex 1.38 3.4 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.38 3.02 2.5
vertex 1.38 3.4 3.2
vertex 1.38 3.02 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.16 2.6 3.2
vertex 0.54 2.6 3.2
vertex 0.54 2.98 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.16 2.6 3.2
vertex 0.54 2.98 3.2
vertex 0.16 2.98 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.16 2.98 2.5
vertex 0.54 2.98 2.5
vertex 0.54 2.6 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.16 2.98 2.5
vertex 0.54 2.6 2.5
vertex 0.16 2.6 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.16 2.6 2.5
vertex 0.54 2.6 2.5
vertex 0.54 2.6 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.16 2.6 2.5
vertex 0.54 2.6 3.2
vertex 0.16 2.6 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.54 2.98 2.5
vertex 0.16 2.98 2.5
vertex 0.16 2.98 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0.54 2.98 2.5
vertex 0.16 2.98 3.2
vertex 0.54 2.98 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.16 2.98 2.5
vertex 0.16 2.6 2.5
vertex 0.16 2.6 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0.16 2.98 2.5
vertex 0.16 2.6 3.2
vertex 0.16 2.98 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.54 2.6 2.5
vertex 0.54 2.98 2.5
vertex 0.54 2.98 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 0.54 2.6 2.5
vertex 0.54 2.98 3.2
vertex 0.54 2.6 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1 2.6 3.2
vertex 1.38 2.6 3.2
vertex 1.38 2.98 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1 2.6 3.2
vertex 1.38 2.98 3.2
vertex 1 2.98 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1 2.98 2.5
vertex 1.38 2.98 2.5
vertex 1.38 2.6 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1 2.98 2.5
vertex 1.38 2.6 2.5
vertex 1 2.6 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1 2.6 2.5
vertex 1.38 2.6 2.5
vertex 1.38 2.6 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1 2.6 2.5
vertex 1.38 2.6 3.2
vertex 1 2.6 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.38 2.98 2.5
vertex 1 2.98 2.5
vertex 1 2.98 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.38 2.98 2.5
vertex 1 2.98 3.2
vertex 1.38 2.98 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1 2.98 2.5
vertex 1 2.6 2.5
vertex 1 2.6 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1 2.98 2.5
vertex 1 2.6 3.2
vertex 1 2.98 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.38 2.6 2.5
vertex 1.38 2.98 2.5
vertex 1.38 2.98 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.38 2.6 2.5
vertex 1.38 2.98 3.2
vertex 1.38 2.6 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.26 4.28 3.2
vertex 2.64 4.28 3.2
vertex 2.64 4.66 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.26 4.28 3.2
vertex 2.64 4.66 3.2
vertex 2.26 4.66 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.26 4.66 2.5
vertex 2.64 4.66 2.5
vertex 2.64 4.28 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.26 4.66 2.5
vertex 2.64 4.28 2.5
vertex 2.26 4.28 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.26 4.28 2.5
vertex 2.64 4.28 2.5
vertex 2.64 4.28 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.26 4.28 2.5
vertex 2.64 4.28 3.2
vertex 2.26 4.28 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.64 4.66 2.5
vertex 2.26 4.66 2.5
vertex 2.26 4.66 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.64 4.66 2.5
vertex 2.26 4.66 3.2
vertex 2.64 4.66 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.26 4.66 2.5
vertex 2.26 4.28 2.5
vertex 2.26 4.28 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.26 4.66 2.5
vertex 2.26 4.28 3.2
vertex 2.26 4.66 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.64 4.28 2.5
vertex 2.64 4.66 2.5
vertex 2.64 4.66 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.64 4.28 2.5
vertex 2.64 4.66 3.2
vertex 2.64 4.28 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.84 3.86 3.2
vertex 2.22 3.86 3.2
vertex 2.22 4.24 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.84 3.86 3.2
vertex 2.22 4.24 3.2
vertex 1.84 4.24 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.84 4.24 2.5
vertex 2.22 4.24 2.5
vertex 2.22 3.86 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.84 4.24 2.5
vertex 2.22 3.86 2.5
vertex 1.84 3.86 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.84 3.86 2.5
vertex 2.22 3.86 2.5
vertex 2.22 3.86 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.84 3.86 2.5
vertex 2.22 3.86 3.2
vertex 1.84 3.86 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.22 4.24 2.5
vertex 1.84 4.24 2.5
vertex 1.84 4.24 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.22 4.24 2.5
vertex 1.84 4.24 3.2
vertex 2.22 4.24 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.84 4.24 2.5
vertex 1.84 3.86 2.5
vertex 1.84 3.86 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.84 4.24 2.5
vertex 1.84 3.86 3.2
vertex 1.84 4.24 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.22 3.86 2.5
vertex 2.22 4.24 2.5
vertex 2.22 4.24 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.22 3.86 2.5
vertex 2.22 4.24 3.2
vertex 2.22 3.86 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.68 3.86 3.2
vertex 3.06 3.86 3.2
vertex 3.06 4.24 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.68 3.86 3.2
vertex 3.06 4.24 3.2
vertex 2.68 4.24 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.68 4.24 2.5
vertex 3.06 4.24 2.5
vertex 3.06 3.86 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.68 4.24 2.5
vertex 3.06 3.86 2.5
vertex 2.68 3.86 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.68 3.86 2.5
vertex 3.06 3.86 2.5
vertex 3.06 3.86 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.68 3.86 2.5
vertex 3.06 3.86 3.2
vertex 2.68 3.86 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.06 4.24 2.5
vertex 2.68 4.24 2.5
vertex 2.68 4.24 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.06 4.24 2.5
vertex 2.68 4.24 3.2
vertex 3.06 4.24 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.68 4.24 2.5
vertex 2.68 3.86 2.5
vertex 2.68 3.86 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.68 4.24 2.5
vertex 2.68 3.86 3.2
vertex 2.68 4.24 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.06 3.86 2.5
vertex 3.06 4.24 2.5
vertex 3.06 4.24 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.06 3.86 2.5
vertex 3.06 4.24 3.2
vertex 3.06 3.86 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.84 3.44 3.2
vertex 2.22 3.44 3.2
vertex 2.22 3.82 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.84 3.44 3.2
vertex 2.22 3.82 3.2
vertex 1.84 3.82 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.84 3.82 2.5
vertex 2.22 3.82 2.5
vertex 2.22 3.44 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.84 3.82 2.5
vertex 2.22 3.44 2.5
vertex 1.84 3.44 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.84 3.44 2.5
vertex 2.22 3.44 2.5
vertex 2.22 3.44 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.84 3.44 2.5
vertex 2.22 3.44 3.2
vertex 1.84 3.44 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.22 3.82 2.5
vertex 1.84 3.82 2.5
vertex 1.84 3.82 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.22 3.82 2.5
vertex 1.84 3.82 3.2
vertex 2.22 3.82 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.84 3.82 2.5
vertex 1.84 3.44 2.5
vertex 1.84 3.44 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.84 3.82 2.5
vertex 1.84 3.44 3.2
vertex 1.84 3.82 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.22 3.44 2.5
vertex 2.22 3.82 2.5
vertex 2.22 3.82 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.22 3.44 2.5
vertex 2.22 3.82 3.2
vertex 2.22 3.44 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.26 3.44 3.2
vertex 2.64 3.44 3.2
vertex 2.64 3.82 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.26 3.44 3.2
vertex 2.64 3.82 3.2
vertex 2.26 3.82 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.26 3.82 2.5
vertex 2.64 3.82 2.5
vertex 2.64 3.44 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.26 3.82 2.5
vertex 2.64 3.44 2.5
vertex 2.26 3.44 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.26 3.44 2.5
vertex 2.64 3.44 2.5
vertex 2.64 3.44 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.26 3.44 2.5
vertex 2.64 3.44 3.2
vertex 2.26 3.44 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.64 3.82 2.5
vertex 2.26 3.82 2.5
vertex 2.26 3.82 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.64 3.82 2.5
vertex 2.26 3.82 3.2
vertex 2.64 3.82 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.26 3.82 2.5
vertex 2.26 3.44 2.5
vertex 2.26 3.44 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.26 3.82 2.5
vertex 2.26 3.44 3.2
vertex 2.26 3.82 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.64 3.44 2.5
vertex 2.64 3.82 2.5
vertex 2.64 3.82 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.64 3.44 2.5
vertex 2.64 3.82 3.2
vertex 2.64 3.44 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.68 3.44 3.2
vertex 3.06 3.44 3.2
vertex 3.06 3.82 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.68 3.44 3.2
vertex 3.06 3.82 3.2
vertex 2.68 3.82 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.68 3.82 2.5
vertex 3.06 3.82 2.5
vertex 3.06 3.44 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.68 3.82 2.5
vertex 3.06 3.44 2.5
vertex 2.68 3.44 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.68 3.44 2.5
vertex 3.06 3.44 2.5
vertex 3.06 3.44 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.68 3.44 2.5
vertex 3.06 3.44 3.2
vertex 2.68 3.44 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.06 3.82 2.5
vertex 2.68 3.82 2.5
vertex 2.68 3.82 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.06 3.82 2.5
vertex 2.68 3.82 3.2
vertex 3.06 3.82 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.68 3.82 2.5
vertex 2.68 3.44 2.5
vertex 2.68 3.44 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.68 3.82 2.5
vertex 2.68 3.44 3.2
vertex 2.68 3.82 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.06 3.44 2.5
vertex 3.06 3.82 2.5
vertex 3.06 3.82 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.06 3.44 2.5
vertex 3.06 3.82 3.2
vertex 3.06 3.44 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.84 3.02 3.2
vertex 2.22 3.02 3.2
vertex 2.22 3.4 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.84 3.02 3.2
vertex 2.22 3.4 3.2
vertex 1.84 3.4 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.84 3.4 2.5
vertex 2.22 3.4 2.5
vertex 2.22 3.02 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.84 3.4 2.5
vertex 2.22 3.02 2.5
vertex 1.84 3.02 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.84 3.02 2.5
vertex 2.22 3.02 2.5
vertex 2.22 3.02 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.84 3.02 2.5
vertex 2.22 3.02 3.2
vertex 1.84 3.02 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.22 3.4 2.5
vertex 1.84 3.4 2.5
vertex 1.84 3.4 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.22 3.4 2.5
vertex 1.84 3.4 3.2
vertex 2.22 3.4 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.84 3.4 2.5
vertex 1.84 3.02 2.5
vertex 1.84 3.02 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.84 3.4 2.5
vertex 1.84 3.02 3.2
vertex 1.84 3.4 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.22 3.02 2.5
vertex 2.22 3.4 2.5
vertex 2.22 3.4 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.22 3.02 2.5
vertex 2.22 3.4 3.2
vertex 2.22 3.02 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.68 3.02 3.2
vertex 3.06 3.02 3.2
vertex 3.06 3.4 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.68 3.02 3.2
vertex 3.06 3.4 3.2
vertex 2.68 3.4 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.68 3.4 2.5
vertex 3.06 3.4 2.5
vertex 3.06 3.02 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.68 3.4 2.5
vertex 3.06 3.02 2.5
vertex 2.68 3.02 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.68 3.02 2.5
vertex 3.06 3.02 2.5
vertex 3.06 3.02 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.68 3.02 2.5
vertex 3.06 3.02 3.2
vertex 2.68 3.02 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.06 3.4 2.5
vertex 2.68 3.4 2.5
vertex 2.68 3.4 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.06 3.4 2.5
vertex 2.68 3.4 3.2
vertex 3.06 3.4 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.68 3.4 2.5
vertex 2.68 3.02 2.5
vertex 2.68 3.02 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.68 3.4 2.5
vertex 2.68 3.02 3.2
vertex 2.68 3.4 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.06 3.02 2.5
vertex 3.06 3.4 2.5
vertex 3.06 3.4 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.06 3.02 2.5
vertex 3.06 3.4 3.2
vertex 3.06 3.02 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.84 2.6 3.2
vertex 2.22 2.6 3.2
vertex 2.22 2.98 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.84 2.6 3.2
vertex 2.22 2.98 3.2
vertex 1.84 2.98 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.84 2.98 2.5
vertex 2.22 2.98 2.5
vertex 2.22 2.6 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.84 2.98 2.5
vertex 2.22 2.6 2.5
vertex 1.84 2.6 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.84 2.6 2.5
vertex 2.22 2.6 2.5
vertex 2.22 2.6 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.84 2.6 2.5
vertex 2.22 2.6 3.2
vertex 1.84 2.6 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.22 2.98 2.5
vertex 1.84 2.98 2.5
vertex 1.84 2.98 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.22 2.98 2.5
vertex 1.84 2.98 3.2
vertex 2.22 2.98 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.84 2.98 2.5
vertex 1.84 2.6 2.5
vertex 1.84 2.6 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1.84 2.98 2.5
vertex 1.84 2.6 3.2
vertex 1.84 2.98 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.22 2.6 2.5
vertex 2.22 2.98 2.5
vertex 2.22 2.98 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.22 2.6 2.5
vertex 2.22 2.98 3.2
vertex 2.22 2.6 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.68 2.6 3.2
vertex 3.06 2.6 3.2
vertex 3.06 2.98 3.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.68 2.6 3.2
vertex 3.06 2.98 3.2
vertex 2.68 2.98 3.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.68 2.98 2.5
vertex 3.06 2.98 2.5
vertex 3.06 2.6 2.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.68 2.98 2.5
vertex 3.06 2.6 2.5
vertex 2.68 2.6 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.68 2.6 2.5
vertex 3.06 2.6 2.5
vertex 3.06 2.6 3.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.68 2.6 2.5
vertex 3.06 2.6 3.2
vertex 2.68 2.6 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.06 2.98 2.5
vertex 2.68 2.98 2.5
vertex 2.68 2.98 3.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.06 2.98 2.5
vertex 2.68 2.98 3.2
vertex 3.06 2.98 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.68 2.98 2.5
vertex 2.68 2.6 2.5
vertex 2.68 2.6 3.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 2.68 2.98 2.5
vertex 2.68 2.6 3.2
vertex 2.68 2.98 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.06 2.6 2.5
vertex 3.06 2.98 2.5
vertex 3.06 2.98 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.06 2.6 2.5
vertex 3.06 2.98 3.2
vertex 3.06 2.6 3.2
endloop
endfacet
endsolid room03
```

</details>
