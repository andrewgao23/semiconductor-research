# semiconductor-research
## Contents
1. [Background](#background)
2. [Wet-chemical handling](#wet-chemical-handling)
3. [Physical vapor deposition](#physical-vapor-deposition)
<br><br>
## Background
My research focuses on using 2D materials like graphene for heterogeneous integration of 3D materials for applications in opto-electronic devices such as micro-LEDs.
<br><br>
Currently, I facilitate graphene transfer and physical vapor deposition to stack 3D materials using a 2D film as an interconnect. A diagram of the process is shown below:
<br><br>
<img width="1690" height="931" alt="image" src="https://github.com/user-attachments/assets/f4e8c183-dabc-4363-9251-e6c8aaf1cfda" />
<br><br>
Moore's law for shrinking silicon transistors is running into physical and economic limits. The "More than Moore" approach instead utilizes combinations of materials for increased functionality compared to silicon. III-N and III-V compounds are used for optical, high-frequency and high-power applications; 2D materials are used as interconnects.
<br><br>
However, conventional epitaxy needs lattice-matched substrates and high growth temperatures that destroy CMOS circuitry underneath, and wafer bonding relies on adhesives that make alignment difficult.
<br><br>
Instead, we use 2D materials that have strong in-plane bonds and only weak van der Waals bonds out of plane. Because a VDW interface does not require lattice matching or covalent bonding, a freestanding 3D device or film can be placed onto a 2D surface at low temperature, and the 2D layer can stay functional underneath it.
<br><br>
Film delamination depends on the relationship between the energy available to split the film and the interfacial toughness or adhesion energy.
<br><br>
### 2D materials
Graphene is a single sheet of sp2-bonded carbon. It has a semi-metallic band structure with no bandgap, which makes it useful as a thin conductive layer. As described in [Lee et al.](Advanced-Materials-2025-Lee-Scalable-Van-Der-Waals-Integration-of-III‐N-Devices-Over-2D-Materials-for-CMOS‐Compatible-Architectures.pdf), multilayer graphene acts as a back-gating interconnect line underneath GaN transistors and as a heat path.
<br><br>
Other 2D materials include transition-metal layered semiconductors like WS2 and insulating dielectrics like hBN. In the monolayer limit, transition-metal semiconductors become direct-gap, which is why photoluminescence can be used to test if a sample is monolayer. As described in [Shim et al](Nanomaterials-2018-Shim-Controlled-crack-propagation-for-atomic-precision-handling-of-wafer-scale-2D-materials.pdf), we see a strong PL peak near 1.99 eV for monolayer WS2 versus a weak response from multi-layered WS2. Insulating 2D layers reduce hysteresis and improve optical quality when used to encapsulate or support a 2D semiconductor.
<br><br>
### III-N semiconductors
III-N materials are wide-bandgap semiconductors, which have high breakdown field. They are used in high-power, high-frequency transistors like GaN HEMTs, as well as high-frequency photo-emitters like blue GaN micro-LEDs.
<br><br>
## Wet-chemical handling
Wet graphene transfer isolates the 2D film from the copper substrate it was grown on. Graphene is one atom thick and cannot support itself, so it needs a temporary carrier. Commercial CVD graphene grows on both sides of the copper foil, and the front side has better crystalline quality than the back. The copper has to be dissolved away to free the film.
<br><br>
## Physical vapor deposition
PVD coats a substrate sample in material of a specified thickness.
<br><br>
## Exfoliation and stress calculation
Exfoliation is the breaking off of deposited material from a substrate, often in a peeling fashion. Different ways of exfoliation include water and acetone (through surface tension), physical contact through a tweezer or other equipment, and spontaneous exfoliation, where a sample will peel by itself with no external interaction. Exfoliation sensitivity will depend on stress, which depends on the pressure and thickness of the deposition. Stress is calculated through measurements via microscope.
<br><br>
