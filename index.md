---
layout: page

title: VLSI Research at University of Nebraska-Lincoln

tagline: Open-source tools for chip design and computer architecture

description: Explore James E. Stine and the UNL VLSI research group's open-source chip design tools, standard-cell libraries, RISC-V projects, and teaching resources.

---
<style>
.container-narrow {
    width: 94%;
    max-width: 1200px;
    margin: 0 auto;
    box-sizing: border-box;
}

img {
    max-width: 100%;
    height: auto;
}
</style>

<img src="nebraska-n.jpg" width="150"/>

## Build, teach, and research with open-source silicon

I'm James E. Stine. Our VLSI research group at the University of Nebraska–Lincoln develops open-source tools, standard-cell libraries, and design resources that help researchers, engineers, and students design chips and learn how they work. Our research spans computer architecture, computer arithmetic, memory architectures, and electronic design automation (EDA). We bring more than 30 years of experience creating standard-cell libraries and are interested in working with teams whose chips have specialized design requirements.

**Explore my projects on [GitHub (@stineje)](https://github.com/stineje).** Browse the source code, star repositories you find useful, and share feedback or report issues on the projects you use.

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

### Standard-cell libraries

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
