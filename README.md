<!-- HONA-OS LAB: Real GitHub production render -->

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

### Interactive 3D WebGL Mesh (native STL — drag to orbit)

```stl
solid hona
  facet normal 0 0 1
    outer loop
      vertex -1 -1 0.8
      vertex 23 -1 0.8
      vertex 23 6 0.8
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex -1 -1 0.8
      vertex 23 6 0.8
      vertex -1 6 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex -1 6 0
      vertex 23 6 0
      vertex 23 -1 0
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex -1 6 0
      vertex 23 -1 0
      vertex -1 -1 0
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex -1 -1 0
      vertex 23 -1 0
      vertex 23 -1 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex -1 -1 0
      vertex 23 -1 0.8
      vertex -1 -1 0.8
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 23 6 0
      vertex -1 6 0
      vertex -1 6 0.8
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 23 6 0
      vertex -1 6 0.8
      vertex 23 6 0.8
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex -1 6 0
      vertex -1 -1 0
      vertex -1 -1 0.8
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex -1 6 0
      vertex -1 -1 0.8
      vertex -1 6 0.8
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 23 -1 0
      vertex 23 6 0
      vertex 23 6 0.8
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 23 -1 0
      vertex 23 6 0.8
      vertex 23 -1 0.8
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 0 4 3.2
      vertex 0.92 4 3.2
      vertex 0.92 4.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 0 4 3.2
      vertex 0.92 4.92 3.2
      vertex 0 4.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 0 4.92 0.8
      vertex 0.92 4.92 0.8
      vertex 0.92 4 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 0 4.92 0.8
      vertex 0.92 4 0.8
      vertex 0 4 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 0 4 0.8
      vertex 0.92 4 0.8
      vertex 0.92 4 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 0 4 0.8
      vertex 0.92 4 3.2
      vertex 0 4 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 0.92 4.92 0.8
      vertex 0 4.92 0.8
      vertex 0 4.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 0.92 4.92 0.8
      vertex 0 4.92 3.2
      vertex 0.92 4.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 0 4.92 0.8
      vertex 0 4 0.8
      vertex 0 4 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 0 4.92 0.8
      vertex 0 4 3.2
      vertex 0 4.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 0.92 4 0.8
      vertex 0.92 4.92 0.8
      vertex 0.92 4.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 0.92 4 0.8
      vertex 0.92 4.92 3.2
      vertex 0.92 4 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 3 4 3.2
      vertex 3.92 4 3.2
      vertex 3.92 4.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 3 4 3.2
      vertex 3.92 4.92 3.2
      vertex 3 4.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 3 4.92 0.8
      vertex 3.92 4.92 0.8
      vertex 3.92 4 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 3 4.92 0.8
      vertex 3.92 4 0.8
      vertex 3 4 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 3 4 0.8
      vertex 3.92 4 0.8
      vertex 3.92 4 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 3 4 0.8
      vertex 3.92 4 3.2
      vertex 3 4 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 3.92 4.92 0.8
      vertex 3 4.92 0.8
      vertex 3 4.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 3.92 4.92 0.8
      vertex 3 4.92 3.2
      vertex 3.92 4.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 3 4.92 0.8
      vertex 3 4 0.8
      vertex 3 4 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 3 4.92 0.8
      vertex 3 4 3.2
      vertex 3 4.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 3.92 4 0.8
      vertex 3.92 4.92 0.8
      vertex 3.92 4.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 3.92 4 0.8
      vertex 3.92 4.92 3.2
      vertex 3.92 4 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 6 4 3.2
      vertex 6.92 4 3.2
      vertex 6.92 4.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 6 4 3.2
      vertex 6.92 4.92 3.2
      vertex 6 4.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 6 4.92 0.8
      vertex 6.92 4.92 0.8
      vertex 6.92 4 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 6 4.92 0.8
      vertex 6.92 4 0.8
      vertex 6 4 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 6 4 0.8
      vertex 6.92 4 0.8
      vertex 6.92 4 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 6 4 0.8
      vertex 6.92 4 3.2
      vertex 6 4 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 6.92 4.92 0.8
      vertex 6 4.92 0.8
      vertex 6 4.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 6.92 4.92 0.8
      vertex 6 4.92 3.2
      vertex 6.92 4.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 6 4.92 0.8
      vertex 6 4 0.8
      vertex 6 4 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 6 4.92 0.8
      vertex 6 4 3.2
      vertex 6 4.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 6.92 4 0.8
      vertex 6.92 4.92 0.8
      vertex 6.92 4.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 6.92 4 0.8
      vertex 6.92 4.92 3.2
      vertex 6.92 4 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 7 4 3.2
      vertex 7.92 4 3.2
      vertex 7.92 4.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 7 4 3.2
      vertex 7.92 4.92 3.2
      vertex 7 4.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 7 4.92 0.8
      vertex 7.92 4.92 0.8
      vertex 7.92 4 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 7 4.92 0.8
      vertex 7.92 4 0.8
      vertex 7 4 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 7 4 0.8
      vertex 7.92 4 0.8
      vertex 7.92 4 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 7 4 0.8
      vertex 7.92 4 3.2
      vertex 7 4 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 7.92 4.92 0.8
      vertex 7 4.92 0.8
      vertex 7 4.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 7.92 4.92 0.8
      vertex 7 4.92 3.2
      vertex 7.92 4.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 7 4.92 0.8
      vertex 7 4 0.8
      vertex 7 4 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 7 4.92 0.8
      vertex 7 4 3.2
      vertex 7 4.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 7.92 4 0.8
      vertex 7.92 4.92 0.8
      vertex 7.92 4.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 7.92 4 0.8
      vertex 7.92 4.92 3.2
      vertex 7.92 4 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 8 4 3.2
      vertex 8.92 4 3.2
      vertex 8.92 4.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 8 4 3.2
      vertex 8.92 4.92 3.2
      vertex 8 4.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 8 4.92 0.8
      vertex 8.92 4.92 0.8
      vertex 8.92 4 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 8 4.92 0.8
      vertex 8.92 4 0.8
      vertex 8 4 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 8 4 0.8
      vertex 8.92 4 0.8
      vertex 8.92 4 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 8 4 0.8
      vertex 8.92 4 3.2
      vertex 8 4 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 8.92 4.92 0.8
      vertex 8 4.92 0.8
      vertex 8 4.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 8.92 4.92 0.8
      vertex 8 4.92 3.2
      vertex 8.92 4.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 8 4.92 0.8
      vertex 8 4 0.8
      vertex 8 4 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 8 4.92 0.8
      vertex 8 4 3.2
      vertex 8 4.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 8.92 4 0.8
      vertex 8.92 4.92 0.8
      vertex 8.92 4.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 8.92 4 0.8
      vertex 8.92 4.92 3.2
      vertex 8.92 4 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 11 4 3.2
      vertex 11.92 4 3.2
      vertex 11.92 4.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 11 4 3.2
      vertex 11.92 4.92 3.2
      vertex 11 4.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 11 4.92 0.8
      vertex 11.92 4.92 0.8
      vertex 11.92 4 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 11 4.92 0.8
      vertex 11.92 4 0.8
      vertex 11 4 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 11 4 0.8
      vertex 11.92 4 0.8
      vertex 11.92 4 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 11 4 0.8
      vertex 11.92 4 3.2
      vertex 11 4 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 11.92 4.92 0.8
      vertex 11 4.92 0.8
      vertex 11 4.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 11.92 4.92 0.8
      vertex 11 4.92 3.2
      vertex 11.92 4.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 11 4.92 0.8
      vertex 11 4 0.8
      vertex 11 4 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 11 4.92 0.8
      vertex 11 4 3.2
      vertex 11 4.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 11.92 4 0.8
      vertex 11.92 4.92 0.8
      vertex 11.92 4.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 11.92 4 0.8
      vertex 11.92 4.92 3.2
      vertex 11.92 4 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 15 4 3.2
      vertex 15.92 4 3.2
      vertex 15.92 4.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 15 4 3.2
      vertex 15.92 4.92 3.2
      vertex 15 4.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 15 4.92 0.8
      vertex 15.92 4.92 0.8
      vertex 15.92 4 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 15 4.92 0.8
      vertex 15.92 4 0.8
      vertex 15 4 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 15 4 0.8
      vertex 15.92 4 0.8
      vertex 15.92 4 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 15 4 0.8
      vertex 15.92 4 3.2
      vertex 15 4 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 15.92 4.92 0.8
      vertex 15 4.92 0.8
      vertex 15 4.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 15.92 4.92 0.8
      vertex 15 4.92 3.2
      vertex 15.92 4.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 15 4.92 0.8
      vertex 15 4 0.8
      vertex 15 4 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 15 4.92 0.8
      vertex 15 4 3.2
      vertex 15 4.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 15.92 4 0.8
      vertex 15.92 4.92 0.8
      vertex 15.92 4.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 15.92 4 0.8
      vertex 15.92 4.92 3.2
      vertex 15.92 4 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 19 4 3.2
      vertex 19.92 4 3.2
      vertex 19.92 4.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 19 4 3.2
      vertex 19.92 4.92 3.2
      vertex 19 4.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 19 4.92 0.8
      vertex 19.92 4.92 0.8
      vertex 19.92 4 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 19 4.92 0.8
      vertex 19.92 4 0.8
      vertex 19 4 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 19 4 0.8
      vertex 19.92 4 0.8
      vertex 19.92 4 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 19 4 0.8
      vertex 19.92 4 3.2
      vertex 19 4 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 19.92 4.92 0.8
      vertex 19 4.92 0.8
      vertex 19 4.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 19.92 4.92 0.8
      vertex 19 4.92 3.2
      vertex 19.92 4.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 19 4.92 0.8
      vertex 19 4 0.8
      vertex 19 4 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 19 4.92 0.8
      vertex 19 4 3.2
      vertex 19 4.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 19.92 4 0.8
      vertex 19.92 4.92 0.8
      vertex 19.92 4.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 19.92 4 0.8
      vertex 19.92 4.92 3.2
      vertex 19.92 4 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 20 4 3.2
      vertex 20.92 4 3.2
      vertex 20.92 4.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 20 4 3.2
      vertex 20.92 4.92 3.2
      vertex 20 4.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 20 4.92 0.8
      vertex 20.92 4.92 0.8
      vertex 20.92 4 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 20 4.92 0.8
      vertex 20.92 4 0.8
      vertex 20 4 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 20 4 0.8
      vertex 20.92 4 0.8
      vertex 20.92 4 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 20 4 0.8
      vertex 20.92 4 3.2
      vertex 20 4 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 20.92 4.92 0.8
      vertex 20 4.92 0.8
      vertex 20 4.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 20.92 4.92 0.8
      vertex 20 4.92 3.2
      vertex 20.92 4.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 20 4.92 0.8
      vertex 20 4 0.8
      vertex 20 4 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 20 4.92 0.8
      vertex 20 4 3.2
      vertex 20 4.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 20.92 4 0.8
      vertex 20.92 4.92 0.8
      vertex 20.92 4.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 20.92 4 0.8
      vertex 20.92 4.92 3.2
      vertex 20.92 4 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 0 3 3.2
      vertex 0.92 3 3.2
      vertex 0.92 3.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 0 3 3.2
      vertex 0.92 3.92 3.2
      vertex 0 3.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 0 3.92 0.8
      vertex 0.92 3.92 0.8
      vertex 0.92 3 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 0 3.92 0.8
      vertex 0.92 3 0.8
      vertex 0 3 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 0 3 0.8
      vertex 0.92 3 0.8
      vertex 0.92 3 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 0 3 0.8
      vertex 0.92 3 3.2
      vertex 0 3 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 0.92 3.92 0.8
      vertex 0 3.92 0.8
      vertex 0 3.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 0.92 3.92 0.8
      vertex 0 3.92 3.2
      vertex 0.92 3.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 0 3.92 0.8
      vertex 0 3 0.8
      vertex 0 3 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 0 3.92 0.8
      vertex 0 3 3.2
      vertex 0 3.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 0.92 3 0.8
      vertex 0.92 3.92 0.8
      vertex 0.92 3.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 0.92 3 0.8
      vertex 0.92 3.92 3.2
      vertex 0.92 3 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 3 3 3.2
      vertex 3.92 3 3.2
      vertex 3.92 3.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 3 3 3.2
      vertex 3.92 3.92 3.2
      vertex 3 3.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 3 3.92 0.8
      vertex 3.92 3.92 0.8
      vertex 3.92 3 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 3 3.92 0.8
      vertex 3.92 3 0.8
      vertex 3 3 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 3 3 0.8
      vertex 3.92 3 0.8
      vertex 3.92 3 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 3 3 0.8
      vertex 3.92 3 3.2
      vertex 3 3 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 3.92 3.92 0.8
      vertex 3 3.92 0.8
      vertex 3 3.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 3.92 3.92 0.8
      vertex 3 3.92 3.2
      vertex 3.92 3.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 3 3.92 0.8
      vertex 3 3 0.8
      vertex 3 3 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 3 3.92 0.8
      vertex 3 3 3.2
      vertex 3 3.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 3.92 3 0.8
      vertex 3.92 3.92 0.8
      vertex 3.92 3.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 3.92 3 0.8
      vertex 3.92 3.92 3.2
      vertex 3.92 3 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 5 3 3.2
      vertex 5.92 3 3.2
      vertex 5.92 3.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 5 3 3.2
      vertex 5.92 3.92 3.2
      vertex 5 3.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 5 3.92 0.8
      vertex 5.92 3.92 0.8
      vertex 5.92 3 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 5 3.92 0.8
      vertex 5.92 3 0.8
      vertex 5 3 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 5 3 0.8
      vertex 5.92 3 0.8
      vertex 5.92 3 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 5 3 0.8
      vertex 5.92 3 3.2
      vertex 5 3 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 5.92 3.92 0.8
      vertex 5 3.92 0.8
      vertex 5 3.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 5.92 3.92 0.8
      vertex 5 3.92 3.2
      vertex 5.92 3.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 5 3.92 0.8
      vertex 5 3 0.8
      vertex 5 3 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 5 3.92 0.8
      vertex 5 3 3.2
      vertex 5 3.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 5.92 3 0.8
      vertex 5.92 3.92 0.8
      vertex 5.92 3.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 5.92 3 0.8
      vertex 5.92 3.92 3.2
      vertex 5.92 3 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 9 3 3.2
      vertex 9.92 3 3.2
      vertex 9.92 3.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 9 3 3.2
      vertex 9.92 3.92 3.2
      vertex 9 3.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 9 3.92 0.8
      vertex 9.92 3.92 0.8
      vertex 9.92 3 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 9 3.92 0.8
      vertex 9.92 3 0.8
      vertex 9 3 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 9 3 0.8
      vertex 9.92 3 0.8
      vertex 9.92 3 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 9 3 0.8
      vertex 9.92 3 3.2
      vertex 9 3 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 9.92 3.92 0.8
      vertex 9 3.92 0.8
      vertex 9 3.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 9.92 3.92 0.8
      vertex 9 3.92 3.2
      vertex 9.92 3.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 9 3.92 0.8
      vertex 9 3 0.8
      vertex 9 3 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 9 3.92 0.8
      vertex 9 3 3.2
      vertex 9 3.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 9.92 3 0.8
      vertex 9.92 3.92 0.8
      vertex 9.92 3.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 9.92 3 0.8
      vertex 9.92 3.92 3.2
      vertex 9.92 3 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 11 3 3.2
      vertex 11.92 3 3.2
      vertex 11.92 3.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 11 3 3.2
      vertex 11.92 3.92 3.2
      vertex 11 3.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 11 3.92 0.8
      vertex 11.92 3.92 0.8
      vertex 11.92 3 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 11 3.92 0.8
      vertex 11.92 3 0.8
      vertex 11 3 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 11 3 0.8
      vertex 11.92 3 0.8
      vertex 11.92 3 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 11 3 0.8
      vertex 11.92 3 3.2
      vertex 11 3 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 11.92 3.92 0.8
      vertex 11 3.92 0.8
      vertex 11 3.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 11.92 3.92 0.8
      vertex 11 3.92 3.2
      vertex 11.92 3.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 11 3.92 0.8
      vertex 11 3 0.8
      vertex 11 3 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 11 3.92 0.8
      vertex 11 3 3.2
      vertex 11 3.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 11.92 3 0.8
      vertex 11.92 3.92 0.8
      vertex 11.92 3.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 11.92 3 0.8
      vertex 11.92 3.92 3.2
      vertex 11.92 3 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 12 3 3.2
      vertex 12.92 3 3.2
      vertex 12.92 3.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 12 3 3.2
      vertex 12.92 3.92 3.2
      vertex 12 3.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 12 3.92 0.8
      vertex 12.92 3.92 0.8
      vertex 12.92 3 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 12 3.92 0.8
      vertex 12.92 3 0.8
      vertex 12 3 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 12 3 0.8
      vertex 12.92 3 0.8
      vertex 12.92 3 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 12 3 0.8
      vertex 12.92 3 3.2
      vertex 12 3 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 12.92 3.92 0.8
      vertex 12 3.92 0.8
      vertex 12 3.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 12.92 3.92 0.8
      vertex 12 3.92 3.2
      vertex 12.92 3.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 12 3.92 0.8
      vertex 12 3 0.8
      vertex 12 3 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 12 3.92 0.8
      vertex 12 3 3.2
      vertex 12 3.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 12.92 3 0.8
      vertex 12.92 3.92 0.8
      vertex 12.92 3.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 12.92 3 0.8
      vertex 12.92 3.92 3.2
      vertex 12.92 3 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 15 3 3.2
      vertex 15.92 3 3.2
      vertex 15.92 3.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 15 3 3.2
      vertex 15.92 3.92 3.2
      vertex 15 3.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 15 3.92 0.8
      vertex 15.92 3.92 0.8
      vertex 15.92 3 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 15 3.92 0.8
      vertex 15.92 3 0.8
      vertex 15 3 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 15 3 0.8
      vertex 15.92 3 0.8
      vertex 15.92 3 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 15 3 0.8
      vertex 15.92 3 3.2
      vertex 15 3 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 15.92 3.92 0.8
      vertex 15 3.92 0.8
      vertex 15 3.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 15.92 3.92 0.8
      vertex 15 3.92 3.2
      vertex 15.92 3.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 15 3.92 0.8
      vertex 15 3 0.8
      vertex 15 3 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 15 3.92 0.8
      vertex 15 3 3.2
      vertex 15 3.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 15.92 3 0.8
      vertex 15.92 3.92 0.8
      vertex 15.92 3.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 15.92 3 0.8
      vertex 15.92 3.92 3.2
      vertex 15.92 3 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 18 3 3.2
      vertex 18.92 3 3.2
      vertex 18.92 3.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 18 3 3.2
      vertex 18.92 3.92 3.2
      vertex 18 3.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 18 3.92 0.8
      vertex 18.92 3.92 0.8
      vertex 18.92 3 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 18 3.92 0.8
      vertex 18.92 3 0.8
      vertex 18 3 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 18 3 0.8
      vertex 18.92 3 0.8
      vertex 18.92 3 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 18 3 0.8
      vertex 18.92 3 3.2
      vertex 18 3 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 18.92 3.92 0.8
      vertex 18 3.92 0.8
      vertex 18 3.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 18.92 3.92 0.8
      vertex 18 3.92 3.2
      vertex 18.92 3.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 18 3.92 0.8
      vertex 18 3 0.8
      vertex 18 3 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 18 3.92 0.8
      vertex 18 3 3.2
      vertex 18 3.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 18.92 3 0.8
      vertex 18.92 3.92 0.8
      vertex 18.92 3.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 18.92 3 0.8
      vertex 18.92 3.92 3.2
      vertex 18.92 3 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 21 3 3.2
      vertex 21.92 3 3.2
      vertex 21.92 3.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 21 3 3.2
      vertex 21.92 3.92 3.2
      vertex 21 3.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 21 3.92 0.8
      vertex 21.92 3.92 0.8
      vertex 21.92 3 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 21 3.92 0.8
      vertex 21.92 3 0.8
      vertex 21 3 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 21 3 0.8
      vertex 21.92 3 0.8
      vertex 21.92 3 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 21 3 0.8
      vertex 21.92 3 3.2
      vertex 21 3 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 21.92 3.92 0.8
      vertex 21 3.92 0.8
      vertex 21 3.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 21.92 3.92 0.8
      vertex 21 3.92 3.2
      vertex 21.92 3.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 21 3.92 0.8
      vertex 21 3 0.8
      vertex 21 3 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 21 3.92 0.8
      vertex 21 3 3.2
      vertex 21 3.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 21.92 3 0.8
      vertex 21.92 3.92 0.8
      vertex 21.92 3.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 21.92 3 0.8
      vertex 21.92 3.92 3.2
      vertex 21.92 3 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 0 2 3.2
      vertex 0.92 2 3.2
      vertex 0.92 2.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 0 2 3.2
      vertex 0.92 2.92 3.2
      vertex 0 2.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 0 2.92 0.8
      vertex 0.92 2.92 0.8
      vertex 0.92 2 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 0 2.92 0.8
      vertex 0.92 2 0.8
      vertex 0 2 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 0 2 0.8
      vertex 0.92 2 0.8
      vertex 0.92 2 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 0 2 0.8
      vertex 0.92 2 3.2
      vertex 0 2 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 0.92 2.92 0.8
      vertex 0 2.92 0.8
      vertex 0 2.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 0.92 2.92 0.8
      vertex 0 2.92 3.2
      vertex 0.92 2.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 0 2.92 0.8
      vertex 0 2 0.8
      vertex 0 2 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 0 2.92 0.8
      vertex 0 2 3.2
      vertex 0 2.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 0.92 2 0.8
      vertex 0.92 2.92 0.8
      vertex 0.92 2.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 0.92 2 0.8
      vertex 0.92 2.92 3.2
      vertex 0.92 2 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 1 2 3.2
      vertex 1.92 2 3.2
      vertex 1.92 2.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 1 2 3.2
      vertex 1.92 2.92 3.2
      vertex 1 2.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 1 2.92 0.8
      vertex 1.92 2.92 0.8
      vertex 1.92 2 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 1 2.92 0.8
      vertex 1.92 2 0.8
      vertex 1 2 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 1 2 0.8
      vertex 1.92 2 0.8
      vertex 1.92 2 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 1 2 0.8
      vertex 1.92 2 3.2
      vertex 1 2 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 1.92 2.92 0.8
      vertex 1 2.92 0.8
      vertex 1 2.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 1.92 2.92 0.8
      vertex 1 2.92 3.2
      vertex 1.92 2.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 1 2.92 0.8
      vertex 1 2 0.8
      vertex 1 2 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 1 2.92 0.8
      vertex 1 2 3.2
      vertex 1 2.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 1.92 2 0.8
      vertex 1.92 2.92 0.8
      vertex 1.92 2.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 1.92 2 0.8
      vertex 1.92 2.92 3.2
      vertex 1.92 2 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 2 2 3.2
      vertex 2.92 2 3.2
      vertex 2.92 2.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 2 2 3.2
      vertex 2.92 2.92 3.2
      vertex 2 2.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 2 2.92 0.8
      vertex 2.92 2.92 0.8
      vertex 2.92 2 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 2 2.92 0.8
      vertex 2.92 2 0.8
      vertex 2 2 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 2 2 0.8
      vertex 2.92 2 0.8
      vertex 2.92 2 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 2 2 0.8
      vertex 2.92 2 3.2
      vertex 2 2 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 2.92 2.92 0.8
      vertex 2 2.92 0.8
      vertex 2 2.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 2.92 2.92 0.8
      vertex 2 2.92 3.2
      vertex 2.92 2.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 2 2.92 0.8
      vertex 2 2 0.8
      vertex 2 2 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 2 2.92 0.8
      vertex 2 2 3.2
      vertex 2 2.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 2.92 2 0.8
      vertex 2.92 2.92 0.8
      vertex 2.92 2.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 2.92 2 0.8
      vertex 2.92 2.92 3.2
      vertex 2.92 2 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 3 2 3.2
      vertex 3.92 2 3.2
      vertex 3.92 2.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 3 2 3.2
      vertex 3.92 2.92 3.2
      vertex 3 2.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 3 2.92 0.8
      vertex 3.92 2.92 0.8
      vertex 3.92 2 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 3 2.92 0.8
      vertex 3.92 2 0.8
      vertex 3 2 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 3 2 0.8
      vertex 3.92 2 0.8
      vertex 3.92 2 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 3 2 0.8
      vertex 3.92 2 3.2
      vertex 3 2 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 3.92 2.92 0.8
      vertex 3 2.92 0.8
      vertex 3 2.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 3.92 2.92 0.8
      vertex 3 2.92 3.2
      vertex 3.92 2.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 3 2.92 0.8
      vertex 3 2 0.8
      vertex 3 2 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 3 2.92 0.8
      vertex 3 2 3.2
      vertex 3 2.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 3.92 2 0.8
      vertex 3.92 2.92 0.8
      vertex 3.92 2.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 3.92 2 0.8
      vertex 3.92 2.92 3.2
      vertex 3.92 2 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 5 2 3.2
      vertex 5.92 2 3.2
      vertex 5.92 2.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 5 2 3.2
      vertex 5.92 2.92 3.2
      vertex 5 2.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 5 2.92 0.8
      vertex 5.92 2.92 0.8
      vertex 5.92 2 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 5 2.92 0.8
      vertex 5.92 2 0.8
      vertex 5 2 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 5 2 0.8
      vertex 5.92 2 0.8
      vertex 5.92 2 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 5 2 0.8
      vertex 5.92 2 3.2
      vertex 5 2 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 5.92 2.92 0.8
      vertex 5 2.92 0.8
      vertex 5 2.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 5.92 2.92 0.8
      vertex 5 2.92 3.2
      vertex 5.92 2.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 5 2.92 0.8
      vertex 5 2 0.8
      vertex 5 2 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 5 2.92 0.8
      vertex 5 2 3.2
      vertex 5 2.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 5.92 2 0.8
      vertex 5.92 2.92 0.8
      vertex 5.92 2.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 5.92 2 0.8
      vertex 5.92 2.92 3.2
      vertex 5.92 2 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 9 2 3.2
      vertex 9.92 2 3.2
      vertex 9.92 2.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 9 2 3.2
      vertex 9.92 2.92 3.2
      vertex 9 2.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 9 2.92 0.8
      vertex 9.92 2.92 0.8
      vertex 9.92 2 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 9 2.92 0.8
      vertex 9.92 2 0.8
      vertex 9 2 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 9 2 0.8
      vertex 9.92 2 0.8
      vertex 9.92 2 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 9 2 0.8
      vertex 9.92 2 3.2
      vertex 9 2 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 9.92 2.92 0.8
      vertex 9 2.92 0.8
      vertex 9 2.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 9.92 2.92 0.8
      vertex 9 2.92 3.2
      vertex 9.92 2.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 9 2.92 0.8
      vertex 9 2 0.8
      vertex 9 2 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 9 2.92 0.8
      vertex 9 2 3.2
      vertex 9 2.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 9.92 2 0.8
      vertex 9.92 2.92 0.8
      vertex 9.92 2.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 9.92 2 0.8
      vertex 9.92 2.92 3.2
      vertex 9.92 2 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 11 2 3.2
      vertex 11.92 2 3.2
      vertex 11.92 2.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 11 2 3.2
      vertex 11.92 2.92 3.2
      vertex 11 2.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 11 2.92 0.8
      vertex 11.92 2.92 0.8
      vertex 11.92 2 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 11 2.92 0.8
      vertex 11.92 2 0.8
      vertex 11 2 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 11 2 0.8
      vertex 11.92 2 0.8
      vertex 11.92 2 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 11 2 0.8
      vertex 11.92 2 3.2
      vertex 11 2 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 11.92 2.92 0.8
      vertex 11 2.92 0.8
      vertex 11 2.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 11.92 2.92 0.8
      vertex 11 2.92 3.2
      vertex 11.92 2.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 11 2.92 0.8
      vertex 11 2 0.8
      vertex 11 2 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 11 2.92 0.8
      vertex 11 2 3.2
      vertex 11 2.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 11.92 2 0.8
      vertex 11.92 2.92 0.8
      vertex 11.92 2.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 11.92 2 0.8
      vertex 11.92 2.92 3.2
      vertex 11.92 2 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 13 2 3.2
      vertex 13.92 2 3.2
      vertex 13.92 2.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 13 2 3.2
      vertex 13.92 2.92 3.2
      vertex 13 2.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 13 2.92 0.8
      vertex 13.92 2.92 0.8
      vertex 13.92 2 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 13 2.92 0.8
      vertex 13.92 2 0.8
      vertex 13 2 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 13 2 0.8
      vertex 13.92 2 0.8
      vertex 13.92 2 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 13 2 0.8
      vertex 13.92 2 3.2
      vertex 13 2 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 13.92 2.92 0.8
      vertex 13 2.92 0.8
      vertex 13 2.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 13.92 2.92 0.8
      vertex 13 2.92 3.2
      vertex 13.92 2.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 13 2.92 0.8
      vertex 13 2 0.8
      vertex 13 2 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 13 2.92 0.8
      vertex 13 2 3.2
      vertex 13 2.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 13.92 2 0.8
      vertex 13.92 2.92 0.8
      vertex 13.92 2.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 13.92 2 0.8
      vertex 13.92 2.92 3.2
      vertex 13.92 2 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 15 2 3.2
      vertex 15.92 2 3.2
      vertex 15.92 2.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 15 2 3.2
      vertex 15.92 2.92 3.2
      vertex 15 2.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 15 2.92 0.8
      vertex 15.92 2.92 0.8
      vertex 15.92 2 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 15 2.92 0.8
      vertex 15.92 2 0.8
      vertex 15 2 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 15 2 0.8
      vertex 15.92 2 0.8
      vertex 15.92 2 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 15 2 0.8
      vertex 15.92 2 3.2
      vertex 15 2 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 15.92 2.92 0.8
      vertex 15 2.92 0.8
      vertex 15 2.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 15.92 2.92 0.8
      vertex 15 2.92 3.2
      vertex 15.92 2.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 15 2.92 0.8
      vertex 15 2 0.8
      vertex 15 2 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 15 2.92 0.8
      vertex 15 2 3.2
      vertex 15 2.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 15.92 2 0.8
      vertex 15.92 2.92 0.8
      vertex 15.92 2.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 15.92 2 0.8
      vertex 15.92 2.92 3.2
      vertex 15.92 2 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 18 2 3.2
      vertex 18.92 2 3.2
      vertex 18.92 2.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 18 2 3.2
      vertex 18.92 2.92 3.2
      vertex 18 2.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 18 2.92 0.8
      vertex 18.92 2.92 0.8
      vertex 18.92 2 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 18 2.92 0.8
      vertex 18.92 2 0.8
      vertex 18 2 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 18 2 0.8
      vertex 18.92 2 0.8
      vertex 18.92 2 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 18 2 0.8
      vertex 18.92 2 3.2
      vertex 18 2 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 18.92 2.92 0.8
      vertex 18 2.92 0.8
      vertex 18 2.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 18.92 2.92 0.8
      vertex 18 2.92 3.2
      vertex 18.92 2.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 18 2.92 0.8
      vertex 18 2 0.8
      vertex 18 2 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 18 2.92 0.8
      vertex 18 2 3.2
      vertex 18 2.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 18.92 2 0.8
      vertex 18.92 2.92 0.8
      vertex 18.92 2.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 18.92 2 0.8
      vertex 18.92 2.92 3.2
      vertex 18.92 2 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 19 2 3.2
      vertex 19.92 2 3.2
      vertex 19.92 2.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 19 2 3.2
      vertex 19.92 2.92 3.2
      vertex 19 2.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 19 2.92 0.8
      vertex 19.92 2.92 0.8
      vertex 19.92 2 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 19 2.92 0.8
      vertex 19.92 2 0.8
      vertex 19 2 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 19 2 0.8
      vertex 19.92 2 0.8
      vertex 19.92 2 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 19 2 0.8
      vertex 19.92 2 3.2
      vertex 19 2 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 19.92 2.92 0.8
      vertex 19 2.92 0.8
      vertex 19 2.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 19.92 2.92 0.8
      vertex 19 2.92 3.2
      vertex 19.92 2.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 19 2.92 0.8
      vertex 19 2 0.8
      vertex 19 2 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 19 2.92 0.8
      vertex 19 2 3.2
      vertex 19 2.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 19.92 2 0.8
      vertex 19.92 2.92 0.8
      vertex 19.92 2.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 19.92 2 0.8
      vertex 19.92 2.92 3.2
      vertex 19.92 2 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 20 2 3.2
      vertex 20.92 2 3.2
      vertex 20.92 2.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 20 2 3.2
      vertex 20.92 2.92 3.2
      vertex 20 2.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 20 2.92 0.8
      vertex 20.92 2.92 0.8
      vertex 20.92 2 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 20 2.92 0.8
      vertex 20.92 2 0.8
      vertex 20 2 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 20 2 0.8
      vertex 20.92 2 0.8
      vertex 20.92 2 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 20 2 0.8
      vertex 20.92 2 3.2
      vertex 20 2 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 20.92 2.92 0.8
      vertex 20 2.92 0.8
      vertex 20 2.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 20.92 2.92 0.8
      vertex 20 2.92 3.2
      vertex 20.92 2.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 20 2.92 0.8
      vertex 20 2 0.8
      vertex 20 2 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 20 2.92 0.8
      vertex 20 2 3.2
      vertex 20 2.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 20.92 2 0.8
      vertex 20.92 2.92 0.8
      vertex 20.92 2.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 20.92 2 0.8
      vertex 20.92 2.92 3.2
      vertex 20.92 2 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 21 2 3.2
      vertex 21.92 2 3.2
      vertex 21.92 2.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 21 2 3.2
      vertex 21.92 2.92 3.2
      vertex 21 2.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 21 2.92 0.8
      vertex 21.92 2.92 0.8
      vertex 21.92 2 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 21 2.92 0.8
      vertex 21.92 2 0.8
      vertex 21 2 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 21 2 0.8
      vertex 21.92 2 0.8
      vertex 21.92 2 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 21 2 0.8
      vertex 21.92 2 3.2
      vertex 21 2 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 21.92 2.92 0.8
      vertex 21 2.92 0.8
      vertex 21 2.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 21.92 2.92 0.8
      vertex 21 2.92 3.2
      vertex 21.92 2.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 21 2.92 0.8
      vertex 21 2 0.8
      vertex 21 2 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 21 2.92 0.8
      vertex 21 2 3.2
      vertex 21 2.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 21.92 2 0.8
      vertex 21.92 2.92 0.8
      vertex 21.92 2.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 21.92 2 0.8
      vertex 21.92 2.92 3.2
      vertex 21.92 2 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 0 1 3.2
      vertex 0.92 1 3.2
      vertex 0.92 1.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 0 1 3.2
      vertex 0.92 1.92 3.2
      vertex 0 1.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 0 1.92 0.8
      vertex 0.92 1.92 0.8
      vertex 0.92 1 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 0 1.92 0.8
      vertex 0.92 1 0.8
      vertex 0 1 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 0 1 0.8
      vertex 0.92 1 0.8
      vertex 0.92 1 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 0 1 0.8
      vertex 0.92 1 3.2
      vertex 0 1 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 0.92 1.92 0.8
      vertex 0 1.92 0.8
      vertex 0 1.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 0.92 1.92 0.8
      vertex 0 1.92 3.2
      vertex 0.92 1.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 0 1.92 0.8
      vertex 0 1 0.8
      vertex 0 1 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 0 1.92 0.8
      vertex 0 1 3.2
      vertex 0 1.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 0.92 1 0.8
      vertex 0.92 1.92 0.8
      vertex 0.92 1.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 0.92 1 0.8
      vertex 0.92 1.92 3.2
      vertex 0.92 1 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 3 1 3.2
      vertex 3.92 1 3.2
      vertex 3.92 1.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 3 1 3.2
      vertex 3.92 1.92 3.2
      vertex 3 1.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 3 1.92 0.8
      vertex 3.92 1.92 0.8
      vertex 3.92 1 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 3 1.92 0.8
      vertex 3.92 1 0.8
      vertex 3 1 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 3 1 0.8
      vertex 3.92 1 0.8
      vertex 3.92 1 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 3 1 0.8
      vertex 3.92 1 3.2
      vertex 3 1 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 3.92 1.92 0.8
      vertex 3 1.92 0.8
      vertex 3 1.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 3.92 1.92 0.8
      vertex 3 1.92 3.2
      vertex 3.92 1.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 3 1.92 0.8
      vertex 3 1 0.8
      vertex 3 1 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 3 1.92 0.8
      vertex 3 1 3.2
      vertex 3 1.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 3.92 1 0.8
      vertex 3.92 1.92 0.8
      vertex 3.92 1.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 3.92 1 0.8
      vertex 3.92 1.92 3.2
      vertex 3.92 1 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 5 1 3.2
      vertex 5.92 1 3.2
      vertex 5.92 1.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 5 1 3.2
      vertex 5.92 1.92 3.2
      vertex 5 1.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 5 1.92 0.8
      vertex 5.92 1.92 0.8
      vertex 5.92 1 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 5 1.92 0.8
      vertex 5.92 1 0.8
      vertex 5 1 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 5 1 0.8
      vertex 5.92 1 0.8
      vertex 5.92 1 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 5 1 0.8
      vertex 5.92 1 3.2
      vertex 5 1 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 5.92 1.92 0.8
      vertex 5 1.92 0.8
      vertex 5 1.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 5.92 1.92 0.8
      vertex 5 1.92 3.2
      vertex 5.92 1.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 5 1.92 0.8
      vertex 5 1 0.8
      vertex 5 1 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 5 1.92 0.8
      vertex 5 1 3.2
      vertex 5 1.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 5.92 1 0.8
      vertex 5.92 1.92 0.8
      vertex 5.92 1.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 5.92 1 0.8
      vertex 5.92 1.92 3.2
      vertex 5.92 1 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 9 1 3.2
      vertex 9.92 1 3.2
      vertex 9.92 1.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 9 1 3.2
      vertex 9.92 1.92 3.2
      vertex 9 1.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 9 1.92 0.8
      vertex 9.92 1.92 0.8
      vertex 9.92 1 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 9 1.92 0.8
      vertex 9.92 1 0.8
      vertex 9 1 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 9 1 0.8
      vertex 9.92 1 0.8
      vertex 9.92 1 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 9 1 0.8
      vertex 9.92 1 3.2
      vertex 9 1 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 9.92 1.92 0.8
      vertex 9 1.92 0.8
      vertex 9 1.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 9.92 1.92 0.8
      vertex 9 1.92 3.2
      vertex 9.92 1.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 9 1.92 0.8
      vertex 9 1 0.8
      vertex 9 1 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 9 1.92 0.8
      vertex 9 1 3.2
      vertex 9 1.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 9.92 1 0.8
      vertex 9.92 1.92 0.8
      vertex 9.92 1.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 9.92 1 0.8
      vertex 9.92 1.92 3.2
      vertex 9.92 1 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 11 1 3.2
      vertex 11.92 1 3.2
      vertex 11.92 1.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 11 1 3.2
      vertex 11.92 1.92 3.2
      vertex 11 1.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 11 1.92 0.8
      vertex 11.92 1.92 0.8
      vertex 11.92 1 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 11 1.92 0.8
      vertex 11.92 1 0.8
      vertex 11 1 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 11 1 0.8
      vertex 11.92 1 0.8
      vertex 11.92 1 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 11 1 0.8
      vertex 11.92 1 3.2
      vertex 11 1 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 11.92 1.92 0.8
      vertex 11 1.92 0.8
      vertex 11 1.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 11.92 1.92 0.8
      vertex 11 1.92 3.2
      vertex 11.92 1.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 11 1.92 0.8
      vertex 11 1 0.8
      vertex 11 1 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 11 1.92 0.8
      vertex 11 1 3.2
      vertex 11 1.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 11.92 1 0.8
      vertex 11.92 1.92 0.8
      vertex 11.92 1.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 11.92 1 0.8
      vertex 11.92 1.92 3.2
      vertex 11.92 1 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 14 1 3.2
      vertex 14.92 1 3.2
      vertex 14.92 1.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 14 1 3.2
      vertex 14.92 1.92 3.2
      vertex 14 1.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 14 1.92 0.8
      vertex 14.92 1.92 0.8
      vertex 14.92 1 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 14 1.92 0.8
      vertex 14.92 1 0.8
      vertex 14 1 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 14 1 0.8
      vertex 14.92 1 0.8
      vertex 14.92 1 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 14 1 0.8
      vertex 14.92 1 3.2
      vertex 14 1 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 14.92 1.92 0.8
      vertex 14 1.92 0.8
      vertex 14 1.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 14.92 1.92 0.8
      vertex 14 1.92 3.2
      vertex 14.92 1.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 14 1.92 0.8
      vertex 14 1 0.8
      vertex 14 1 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 14 1.92 0.8
      vertex 14 1 3.2
      vertex 14 1.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 14.92 1 0.8
      vertex 14.92 1.92 0.8
      vertex 14.92 1.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 14.92 1 0.8
      vertex 14.92 1.92 3.2
      vertex 14.92 1 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 15 1 3.2
      vertex 15.92 1 3.2
      vertex 15.92 1.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 15 1 3.2
      vertex 15.92 1.92 3.2
      vertex 15 1.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 15 1.92 0.8
      vertex 15.92 1.92 0.8
      vertex 15.92 1 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 15 1.92 0.8
      vertex 15.92 1 0.8
      vertex 15 1 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 15 1 0.8
      vertex 15.92 1 0.8
      vertex 15.92 1 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 15 1 0.8
      vertex 15.92 1 3.2
      vertex 15 1 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 15.92 1.92 0.8
      vertex 15 1.92 0.8
      vertex 15 1.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 15.92 1.92 0.8
      vertex 15 1.92 3.2
      vertex 15.92 1.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 15 1.92 0.8
      vertex 15 1 0.8
      vertex 15 1 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 15 1.92 0.8
      vertex 15 1 3.2
      vertex 15 1.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 15.92 1 0.8
      vertex 15.92 1.92 0.8
      vertex 15.92 1.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 15.92 1 0.8
      vertex 15.92 1.92 3.2
      vertex 15.92 1 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 18 1 3.2
      vertex 18.92 1 3.2
      vertex 18.92 1.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 18 1 3.2
      vertex 18.92 1.92 3.2
      vertex 18 1.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 18 1.92 0.8
      vertex 18.92 1.92 0.8
      vertex 18.92 1 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 18 1.92 0.8
      vertex 18.92 1 0.8
      vertex 18 1 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 18 1 0.8
      vertex 18.92 1 0.8
      vertex 18.92 1 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 18 1 0.8
      vertex 18.92 1 3.2
      vertex 18 1 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 18.92 1.92 0.8
      vertex 18 1.92 0.8
      vertex 18 1.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 18.92 1.92 0.8
      vertex 18 1.92 3.2
      vertex 18.92 1.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 18 1.92 0.8
      vertex 18 1 0.8
      vertex 18 1 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 18 1.92 0.8
      vertex 18 1 3.2
      vertex 18 1.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 18.92 1 0.8
      vertex 18.92 1.92 0.8
      vertex 18.92 1.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 18.92 1 0.8
      vertex 18.92 1.92 3.2
      vertex 18.92 1 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 21 1 3.2
      vertex 21.92 1 3.2
      vertex 21.92 1.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 21 1 3.2
      vertex 21.92 1.92 3.2
      vertex 21 1.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 21 1.92 0.8
      vertex 21.92 1.92 0.8
      vertex 21.92 1 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 21 1.92 0.8
      vertex 21.92 1 0.8
      vertex 21 1 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 21 1 0.8
      vertex 21.92 1 0.8
      vertex 21.92 1 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 21 1 0.8
      vertex 21.92 1 3.2
      vertex 21 1 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 21.92 1.92 0.8
      vertex 21 1.92 0.8
      vertex 21 1.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 21.92 1.92 0.8
      vertex 21 1.92 3.2
      vertex 21.92 1.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 21 1.92 0.8
      vertex 21 1 0.8
      vertex 21 1 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 21 1.92 0.8
      vertex 21 1 3.2
      vertex 21 1.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 21.92 1 0.8
      vertex 21.92 1.92 0.8
      vertex 21.92 1.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 21.92 1 0.8
      vertex 21.92 1.92 3.2
      vertex 21.92 1 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 0 0 3.2
      vertex 0.92 0 3.2
      vertex 0.92 0.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 0 0 3.2
      vertex 0.92 0.92 3.2
      vertex 0 0.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 0 0.92 0.8
      vertex 0.92 0.92 0.8
      vertex 0.92 0 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 0 0.92 0.8
      vertex 0.92 0 0.8
      vertex 0 0 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 0 0 0.8
      vertex 0.92 0 0.8
      vertex 0.92 0 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 0 0 0.8
      vertex 0.92 0 3.2
      vertex 0 0 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 0.92 0.92 0.8
      vertex 0 0.92 0.8
      vertex 0 0.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 0.92 0.92 0.8
      vertex 0 0.92 3.2
      vertex 0.92 0.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 0 0.92 0.8
      vertex 0 0 0.8
      vertex 0 0 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 0 0.92 0.8
      vertex 0 0 3.2
      vertex 0 0.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 0.92 0 0.8
      vertex 0.92 0.92 0.8
      vertex 0.92 0.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 0.92 0 0.8
      vertex 0.92 0.92 3.2
      vertex 0.92 0 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 3 0 3.2
      vertex 3.92 0 3.2
      vertex 3.92 0.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 3 0 3.2
      vertex 3.92 0.92 3.2
      vertex 3 0.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 3 0.92 0.8
      vertex 3.92 0.92 0.8
      vertex 3.92 0 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 3 0.92 0.8
      vertex 3.92 0 0.8
      vertex 3 0 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 3 0 0.8
      vertex 3.92 0 0.8
      vertex 3.92 0 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 3 0 0.8
      vertex 3.92 0 3.2
      vertex 3 0 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 3.92 0.92 0.8
      vertex 3 0.92 0.8
      vertex 3 0.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 3.92 0.92 0.8
      vertex 3 0.92 3.2
      vertex 3.92 0.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 3 0.92 0.8
      vertex 3 0 0.8
      vertex 3 0 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 3 0.92 0.8
      vertex 3 0 3.2
      vertex 3 0.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 3.92 0 0.8
      vertex 3.92 0.92 0.8
      vertex 3.92 0.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 3.92 0 0.8
      vertex 3.92 0.92 3.2
      vertex 3.92 0 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 6 0 3.2
      vertex 6.92 0 3.2
      vertex 6.92 0.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 6 0 3.2
      vertex 6.92 0.92 3.2
      vertex 6 0.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 6 0.92 0.8
      vertex 6.92 0.92 0.8
      vertex 6.92 0 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 6 0.92 0.8
      vertex 6.92 0 0.8
      vertex 6 0 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 6 0 0.8
      vertex 6.92 0 0.8
      vertex 6.92 0 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 6 0 0.8
      vertex 6.92 0 3.2
      vertex 6 0 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 6.92 0.92 0.8
      vertex 6 0.92 0.8
      vertex 6 0.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 6.92 0.92 0.8
      vertex 6 0.92 3.2
      vertex 6.92 0.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 6 0.92 0.8
      vertex 6 0 0.8
      vertex 6 0 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 6 0.92 0.8
      vertex 6 0 3.2
      vertex 6 0.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 6.92 0 0.8
      vertex 6.92 0.92 0.8
      vertex 6.92 0.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 6.92 0 0.8
      vertex 6.92 0.92 3.2
      vertex 6.92 0 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 7 0 3.2
      vertex 7.92 0 3.2
      vertex 7.92 0.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 7 0 3.2
      vertex 7.92 0.92 3.2
      vertex 7 0.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 7 0.92 0.8
      vertex 7.92 0.92 0.8
      vertex 7.92 0 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 7 0.92 0.8
      vertex 7.92 0 0.8
      vertex 7 0 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 7 0 0.8
      vertex 7.92 0 0.8
      vertex 7.92 0 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 7 0 0.8
      vertex 7.92 0 3.2
      vertex 7 0 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 7.92 0.92 0.8
      vertex 7 0.92 0.8
      vertex 7 0.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 7.92 0.92 0.8
      vertex 7 0.92 3.2
      vertex 7.92 0.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 7 0.92 0.8
      vertex 7 0 0.8
      vertex 7 0 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 7 0.92 0.8
      vertex 7 0 3.2
      vertex 7 0.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 7.92 0 0.8
      vertex 7.92 0.92 0.8
      vertex 7.92 0.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 7.92 0 0.8
      vertex 7.92 0.92 3.2
      vertex 7.92 0 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 8 0 3.2
      vertex 8.92 0 3.2
      vertex 8.92 0.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 8 0 3.2
      vertex 8.92 0.92 3.2
      vertex 8 0.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 8 0.92 0.8
      vertex 8.92 0.92 0.8
      vertex 8.92 0 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 8 0.92 0.8
      vertex 8.92 0 0.8
      vertex 8 0 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 8 0 0.8
      vertex 8.92 0 0.8
      vertex 8.92 0 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 8 0 0.8
      vertex 8.92 0 3.2
      vertex 8 0 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 8.92 0.92 0.8
      vertex 8 0.92 0.8
      vertex 8 0.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 8.92 0.92 0.8
      vertex 8 0.92 3.2
      vertex 8.92 0.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 8 0.92 0.8
      vertex 8 0 0.8
      vertex 8 0 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 8 0.92 0.8
      vertex 8 0 3.2
      vertex 8 0.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 8.92 0 0.8
      vertex 8.92 0.92 0.8
      vertex 8.92 0.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 8.92 0 0.8
      vertex 8.92 0.92 3.2
      vertex 8.92 0 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 11 0 3.2
      vertex 11.92 0 3.2
      vertex 11.92 0.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 11 0 3.2
      vertex 11.92 0.92 3.2
      vertex 11 0.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 11 0.92 0.8
      vertex 11.92 0.92 0.8
      vertex 11.92 0 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 11 0.92 0.8
      vertex 11.92 0 0.8
      vertex 11 0 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 11 0 0.8
      vertex 11.92 0 0.8
      vertex 11.92 0 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 11 0 0.8
      vertex 11.92 0 3.2
      vertex 11 0 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 11.92 0.92 0.8
      vertex 11 0.92 0.8
      vertex 11 0.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 11.92 0.92 0.8
      vertex 11 0.92 3.2
      vertex 11.92 0.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 11 0.92 0.8
      vertex 11 0 0.8
      vertex 11 0 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 11 0.92 0.8
      vertex 11 0 3.2
      vertex 11 0.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 11.92 0 0.8
      vertex 11.92 0.92 0.8
      vertex 11.92 0.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 11.92 0 0.8
      vertex 11.92 0.92 3.2
      vertex 11.92 0 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 15 0 3.2
      vertex 15.92 0 3.2
      vertex 15.92 0.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 15 0 3.2
      vertex 15.92 0.92 3.2
      vertex 15 0.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 15 0.92 0.8
      vertex 15.92 0.92 0.8
      vertex 15.92 0 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 15 0.92 0.8
      vertex 15.92 0 0.8
      vertex 15 0 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 15 0 0.8
      vertex 15.92 0 0.8
      vertex 15.92 0 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 15 0 0.8
      vertex 15.92 0 3.2
      vertex 15 0 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 15.92 0.92 0.8
      vertex 15 0.92 0.8
      vertex 15 0.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 15.92 0.92 0.8
      vertex 15 0.92 3.2
      vertex 15.92 0.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 15 0.92 0.8
      vertex 15 0 0.8
      vertex 15 0 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 15 0.92 0.8
      vertex 15 0 3.2
      vertex 15 0.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 15.92 0 0.8
      vertex 15.92 0.92 0.8
      vertex 15.92 0.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 15.92 0 0.8
      vertex 15.92 0.92 3.2
      vertex 15.92 0 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 18 0 3.2
      vertex 18.92 0 3.2
      vertex 18.92 0.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 18 0 3.2
      vertex 18.92 0.92 3.2
      vertex 18 0.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 18 0.92 0.8
      vertex 18.92 0.92 0.8
      vertex 18.92 0 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 18 0.92 0.8
      vertex 18.92 0 0.8
      vertex 18 0 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 18 0 0.8
      vertex 18.92 0 0.8
      vertex 18.92 0 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 18 0 0.8
      vertex 18.92 0 3.2
      vertex 18 0 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 18.92 0.92 0.8
      vertex 18 0.92 0.8
      vertex 18 0.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 18.92 0.92 0.8
      vertex 18 0.92 3.2
      vertex 18.92 0.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 18 0.92 0.8
      vertex 18 0 0.8
      vertex 18 0 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 18 0.92 0.8
      vertex 18 0 3.2
      vertex 18 0.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 18.92 0 0.8
      vertex 18.92 0.92 0.8
      vertex 18.92 0.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 18.92 0 0.8
      vertex 18.92 0.92 3.2
      vertex 18.92 0 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 21 0 3.2
      vertex 21.92 0 3.2
      vertex 21.92 0.92 3.2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 21 0 3.2
      vertex 21.92 0.92 3.2
      vertex 21 0.92 3.2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 21 0.92 0.8
      vertex 21.92 0.92 0.8
      vertex 21.92 0 0.8
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 21 0.92 0.8
      vertex 21.92 0 0.8
      vertex 21 0 0.8
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 21 0 0.8
      vertex 21.92 0 0.8
      vertex 21.92 0 3.2
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 21 0 0.8
      vertex 21.92 0 3.2
      vertex 21 0 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 21.92 0.92 0.8
      vertex 21 0.92 0.8
      vertex 21 0.92 3.2
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 21.92 0.92 0.8
      vertex 21 0.92 3.2
      vertex 21.92 0.92 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 21 0.92 0.8
      vertex 21 0 0.8
      vertex 21 0 3.2
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 21 0.92 0.8
      vertex 21 0 3.2
      vertex 21 0.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 21.92 0 0.8
      vertex 21.92 0.92 0.8
      vertex 21.92 0.92 3.2
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 21.92 0 0.8
      vertex 21.92 0.92 3.2
      vertex 21.92 0 3.2
    endloop
  endfacet
endsolid hona
```

### Live Interactive Map (native GeoJSON)

```geojson
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {
        "title": "Hona HQ — Brisbane AEST",
        "marker-color": "#00ff9d",
        "marker-size": "large"
      },
      "geometry": {
        "type": "Point",
        "coordinates": [153.0251, -27.4698]
      }
    }
  ]
}
```

### Colored Terminal Math (native MathJax)

$$\color{LimeGreen}\Large\texttt{> opencode --crt --mesh --native-rune}$$
