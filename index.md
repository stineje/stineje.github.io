---
layout: page

title: James E. Stine

tagline: Open-source chip design at Nebraska

description: Explore James E. Stine and the UNL VLSI research group's open-source chip design tools, standard-cell libraries, RISC-V projects, and teaching resources.

---

<style>
.container-narrow {
    width: 94%;
    max-width: 1200px;
    margin: 0 auto;
    box-sizing: border-box;
}
.vlsi-home {
    --vlsi-red: #b2172b;
    --vlsi-ink: #252224;
    color: var(--vlsi-ink);
    font-size: 16px;
    line-height: 1.65;
}
.vlsi-home img { max-width: 100%; height: auto; }
.vlsi-home a { color: var(--vlsi-red); text-decoration: underline; text-underline-offset: .16em; }
.vlsi-home a:focus-visible { outline: 3px solid var(--vlsi-ink); outline-offset: 4px; }
.vlsi-home h2, .vlsi-home h3 { line-height: 1.2; }
.vlsi-intro {
    display: grid;
    grid-template-columns: minmax(0, 1fr) minmax(0, 210px);
    align-items: center;
    gap: clamp(1.5rem, 5vw, 4rem);
    padding: clamp(1.25rem, 4vw, 3rem);
    border-top: 4px solid var(--vlsi-red);
    border-radius: 0 0 12px 12px;
    background: #fbf8f5;
}
.vlsi-intro:has(.vlsi-portrait[hidden]) { grid-template-columns: 1fr; }
.vlsi-affiliation { display: flex; align-items: center; gap: .7rem; font-weight: 700; }
.vlsi-intro h2 { font-size: clamp(1.65rem, 4vw, 2.7rem); margin: .55em 0; }
.vlsi-portrait { width: 100%; border-radius: 12px; background: #eee8e3; }
.vlsi-portrait[hidden] { display: none; }
.vlsi-actions { display: flex; flex-wrap: wrap; gap: .75rem; align-items: center; margin-top: 1.3rem; }
.vlsi-actions .vlsi-button {
    display: inline-block;
    padding: .55rem .9rem;
    border: 1px solid var(--vlsi-red);
    border-radius: 6px;
    font-weight: 700;
    text-decoration: none;
}
.vlsi-actions .vlsi-primary { background: var(--vlsi-red); color: white; }
.vlsi-actions .vlsi-button:hover { text-decoration: underline; }
.vlsi-featured { margin: 2.5rem 0; }
.vlsi-cards { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 1rem; }
.vlsi-card {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    padding: 1.2rem;
    border: 1px solid #e4dcd5;
    border-radius: 8px;
    background: #fffdfa;
}
.vlsi-card h3 { margin: 0 0 .55em; font-size: 1.3em; }
.vlsi-card > a { margin-top: auto; font-weight: 700; }
.vlsi-catalog h2 { margin-top: 1.5em; }
.vlsi-catalog li { margin-bottom: .4em; }
@media (max-width: 767px) {
    .vlsi-intro, .vlsi-cards { grid-template-columns: 1fr; }
    .vlsi-portrait { width: min(100%, 180px); }
}
</style>

<div class="vlsi-home">
<section class="vlsi-intro" aria-labelledby="vlsi-intro-title">
  <div>
    <p class="vlsi-affiliation"><img src="nebraska-n.jpg" width="32" alt=""> University of Nebraska–Lincoln</p>
    <h2 id="vlsi-intro-title">Open-source tools and libraries for chip design</h2>
    <p>I'm James E. Stine, department chair and Jim and Gail Anderson Professor of Engineering in Electrical and Computer Engineering at the University of Nebraska-Lincoln. My VLSI research group builds open-source tools and standard-cell libraries and studies computer architecture, arithmetic, and memory design.</p>
    <p><strong>We bring more than 30 years of experience developing standard-cell libraries.</strong> We welcome collaborations on specialized chips with demanding timing, power, or reliability requirements. We can help you select or adapt cells, characterize them for your operating conditions, and check that the library works in your design flow.</p>
    <div class="vlsi-actions">
      <a class="vlsi-button vlsi-primary" href="https://github.com/stineje">Explore my GitHub (@stineje)</a>
      <a class="vlsi-button" href="mailto:jstine3@unl.edu?subject=Chip%20design%20collaboration">Discuss a chip design</a>
      <a href="https://engineering.unl.edu/ece/person/james-stine/">Faculty profile</a>
    </div>
  </div>
  <img class="vlsi-portrait" src="https://engineering.unl.edu/sites/unl.edu.engineering/files/styles/1_1_720x720/public/node/person/photo/2026-08/Dr%20James%20Stine%20Photo.jpeg?itok=e3AeVgCF" alt="James E. Stine" width="210" height="210" onerror="this.hidden = true">
</section>

<section class="vlsi-featured" aria-labelledby="vlsi-featured-title">
  <h2 id="vlsi-featured-title">Selected work</h2>
  <div class="vlsi-cards">
    <article class="vlsi-card">
      <h3>Standard-cell libraries</h3>
      <p>Explore our work across MOSIS SCMOS, SKY130, and GF180MCU, including radiation-hardened-by-design cells for SKY130.</p>
      <a href="#standard-cell-libraries">Browse the libraries</a>
    </article>
    <article class="vlsi-card">
      <h3>CharLib</h3>
      <p>Use our open-source Python tool to characterize standard cells and generate Liberty models for your chip design flow.</p>
      <a href="https://github.com/stineje/CharLib">View CharLib on GitHub</a>
    </article>
    <article class="vlsi-card">
      <h3>CORE-V Wally</h3>
      <p>Explore a configurable RISC-V processor developed with Harvey Mudd College and UNLV. I co-authored its companion textbook, <cite>RISC-V System-on-Chip Design</cite>.</p>
      <a href="https://github.com/openhwfoundation/cvw">View Wally on GitHub</a>
    </article>
  </div>
</section>
</div>

<div class="vlsi-home vlsi-catalog" markdown="1">

## Explore our tools and research

### Chip design and debugging

- [CharLib](https://github.com/stineje/CharLib) — Characterize standard-cell libraries with a Python tool built around open-source EDA tools.
- [Drop-In-JTAG](https://github.com/stineje/Drop-In-JTAG) — Add boundary scan and debug access to an existing HDL design with a lightweight, modular JTAG interface.
- [Prefix Adder Generation](https://github.com/tdene/synth_opt_adders) — Explore prefix-adder structures and sparsity, and generate HDL with a tool developed by Teo Ene.
- [Stick Diagramming Tool](https://stixu.io/) — Sketch circuit layouts with a tool built by VLSI course alumnus Nick Overacker. [View the source](https://github.com/NickOveracker/StickDiagrammer).

### RISC-V and digital design

- [CORE-V Wally](https://github.com/openhwgroup/cvw) — Explore a configurable RISC-V processor developed with Harvey Mudd College and UNLV and contributed to the OpenHW community.
- [RISC-V System-on-Chip Design](https://pages.hmc.edu/harris/ddca/rvsocd.html) — Use the textbook alongside Wally to study processor and system-on-chip design. [Elsevier](https://shop.elsevier.com/books/risc-v-system-on-chip-design/harris/978-0-323-99498-9) · [Amazon](https://www.amazon.com/RISC-V-Microprocessor-System-Chip-Design/dp/0323994989)
- [AES in SystemVerilog](https://github.com/Open-Source-Hardware-Initiative/AES) — Explore open-source AES implementations by Ph.D. graduate Ryan Swann.
- [DES in SystemVerilog](https://github.com/stineje/DES) — Use S-DES and DES implementations from our digital logic design courses.

### Standard-cell libraries {#standard-cell-libraries}

For a specialized chip, the standard-cell library shapes what you can achieve in power, performance, and area. A design that must operate at low voltage, meet tight timing targets, or tolerate radiation may need cells chosen, adapted, or developed for those requirements. We're interested in working with teams to make those choices early and verify that the library works in their design flow.

- **Choose a starting point.** Review the target process, operating conditions, and design goals. Identify which existing cells fit and where a specialized cell or library extension would help.
- **Design and verify the cells.** Check that layouts meet process design rules (DRC) and match their schematics (LVS). Extract parasitics so characterization reflects the effects of the physical layout.
- **Characterize for the intended conditions.** Measure timing and power across the relevant process, voltage, and temperature corners. Use those results to build or review Liberty models.
- **Test the library in a representative design.** Check that the logical, timing, and physical views agree and that the cells behave as expected through synthesis, place and route, and timing analysis.

- **SKY130** — [12-track](https://foss-eda-tools.googlesource.com/skywater-pdk/libs/sky130_osu_sc_t12), [15-track](https://foss-eda-tools.googlesource.com/skywater-pdk/libs/sky130_osu_sc_t15), and [18-track](https://foss-eda-tools.googlesource.com/skywater-pdk/libs/sky130_osu_sc_t18) libraries, plus a [radiation-hardened-by-design library](https://github.com/stineje/sky130RHBDLib).
- **GF180MCU** — Browse the [library repository](https://github.com/stineje/globalfoundries-pdk-libs-gf180mcu_osu_sc) or go directly to the [12-track](https://github.com/stineje/globalfoundries-pdk-libs-gf180mcu_osu_sc/tree/main/gf180mcu_osu_sc_gp12t3v3) and [9-track](https://github.com/stineje/globalfoundries-pdk-libs-gf180mcu_osu_sc/tree/main/gf180mcu_osu_sc_gp9t3v3) libraries.
- **Earlier library projects** — [MOSIS SCMOS](https://github.com/stineje/MOSIS_SCMOS) and [FreePDK45](https://github.com/stineje/FreePDK_SRC), a project for the Semiconductor Research Corporation (SRC).

## Get started with open-source chip design

Start with the [design flow overview](pages/overview.html), work through the [Magic layout tutorial](https://docs.google.com/document/d/1hSLKsz9xcEJgAMmYYer5cDwvPqas9_JGRUAgEORx1Yw/edit?usp=sharing), or watch the [SKY130 standard-cell presentation](https://youtu.be/Svus4uQ_CAA). Find more material on the [resources page](pages/resources.html).

Our work builds on efforts to make chip design more accessible, including the open-source silicon initiatives involving [SkyWater Technology](https://www.skywatertechnology.com), [Efabless](http://www.efabless.com), [Google](http://www.google.com), and [GlobalFoundries](https://opensource.googleblog.com/2022/08/GlobalFoundries-joins-Googles-open-source-silicon-initiative.html).

## Work with us

Using these tools in a class, a research project, or a chip design? We'd like to hear how you're using them. [Email our group](mailto:jstine3@unl.edu) to share feedback, suggest improvements, or discuss a collaboration.

Planning a specialized design? [Tell us about your project](mailto:jstine3@unl.edu). The target process, operating conditions, and any timing, power, area, or reliability constraints are a good starting point.

</div>
