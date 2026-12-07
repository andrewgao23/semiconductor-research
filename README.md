# semiconductor-research
## Contents
1. [Background](#background)
2. [Wet-chemical handling](#wet-chemical-handling)
3. [Physical vapor deposition](#physical-vapor-deposition)
4. [Exfoliation and stress calculation](#exfoliation-and-stress-calculation)
<br><br>
## Background
<img width="606" height="425" alt="image" src="https://github.com/user-attachments/assets/567de702-547f-49ad-8514-e68f727921cf" />
<br><br>
My research focuses on using 2D materials like graphene for heterogeneous integration of 3D materials for applications in opto-electronic devices such as micro-LEDs.
<br><br>
Currently, I facilitate graphene transfer and physical vapor deposition to stack 3D materials using a 2D film as an interconnect. A diagram of the process is shown below:
<br><br>
<img width="1690" height="931" alt="image" src="https://github.com/user-attachments/assets/f4e8c183-dabc-4363-9251-e6c8aaf1cfda" />
<br><br>
Moore's law for shrinking silicon transistors is running into physical and economic limits. The "More than Moore" approach utilizes combinations of materials for increased functionality compared to silicon. III-N and III-V compounds are used for optical, high-frequency and high-power applications; 2D materials are used as interconnects.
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
Other 2D materials include transition-metal layered semiconductors like WS2 and insulating dielectrics like hBN. In the monolayer limit, transition-metal semiconductors become direct-gap, which is why photoluminescence can be used to test if a sample is monolayer. As described in [Shim et al.](Nanomaterials-2018-Shim-Controlled-crack-propagation-for-atomic-precision-handling-of-wafer-scale-2D-materials.pdf), we see a strong PL peak near 1.99 eV for monolayer WS2 versus a weak response from multi-layered WS2. Insulating 2D layers reduce hysteresis and improve optical quality when used to encapsulate or support a 2D semiconductor.
<br><br>
### III-N semiconductors
III-N materials are wide-bandgap semiconductors, which have high breakdown field. They are used in high-power, high-frequency transistors like GaN HEMTs, as well as high-frequency photo-emitters like blue GaN micro-LEDs.
<br><br>
## Wet-chemical handling
Wet graphene transfer isolates the 2D film from the copper substrate it was grown on. Graphene is one atom thick and cannot support itself, so it needs a temporary carrier. Commercial CVD graphene grows on both sides of the copper foil, and the front side has better crystalline quality than the back. The copper has to be dissolved away to free the film.
<br><br>
<img width="591" height="414" alt="image" src="https://github.com/user-attachments/assets/c4766a2f-f9ad-4626-ad36-f8514d14479f" />
<br><br>
<img width="674" height="362" alt="image" src="https://github.com/user-attachments/assets/7a772509-ae40-44dd-ab24-a3676712f2ca" />
<br><br>
### Procedure
1. Foil cutting: Cut graphene/Cu/graphene foil with a guillotine cutter on clean glassine paper
2. Thermal release tape + PMMA: Mount foil (high-quality front side up) on square thermal release tape; spin-coat PMMA with centrifuge; bake on hotplate
3. Backside O2 plasma etch: Flip sample onto a PET film, tape edges with polyimide tape, etch backside graphene with oxygen plasma
4. Copper wet etch and rinse: Float sample on copper etchant, copper side down, until the foil is gone and the film is transparent; scoop onto target substrate via water baths
5. Drying: Drain on an inclined substrate on hot plate, then lay flat; cool; dissolve PMMA in acetone
## Physical vapor deposition
PVD coats a substrate sample in material of a specified thickness. The material is converted to vapor in vacuum, travels to the substrate, and condenses as a thin film.
<br><br>
<img width="595" height="547" alt="image" src="https://github.com/user-attachments/assets/8555df4a-4657-423d-a97d-00f237edebb4" />
<br><br>
### Procedure
1. Load: Samples are secured to the chuck with Kapton tape, with every hole in the chuck covered so metal cannot deposit through it onto the heater. The load-lock is vented, loaded, and pumped before the gate valve will open. The chuck is then moved into the main chamber and released onto the holder, where the main chamber is then pumped down as well.
2. Select material and calibrate: The material is chosen in the QCM menu and a tooling factor is entered so the thickness the crystal sees is converted to the thickness at the sample.
3. Condition the source (pre-deposit): With the main shutter closed, the source is brought up to rate and about 100 Å is deposited onto the shutter to burn off surface contaminants and oxide and to stabilize the rate. The shutter is then opened, the thickness is zeroed, and deposition runs to the target thickness.
4. Shut down and unload. The source is ramped down gradually, shutters are closed, and the sample is retrieved through the load-lock in the reverse order of loading. If the main chamber must be opened, the SOP calls for waiting at least 30 minutes after deposition for cooldown unless the source will be oxidized.
<br><br>

### E-beam evaporation
In e-beam evaporation, a high-voltage electron beam is steered onto a crucible of source material. The beam's kinetic energy becomes heat, the surface melts or sublimes, and vapor travels in a straight line to the substrate.
<br><br>
<img width="1047" height="820" alt="image" src="https://github.com/user-attachments/assets/bb2ac58b-bc1c-4ebf-80dd-dbebd888e2a9" />
<br><br>
High vacuum is required for film quality. At low pressures, the mean free path of a gas molecule is many meters, much longer than the source-to-substrate distance, so evaporated atoms arrive without scattering and with little reaction with background gas; oxygen and water would otherwise contaminate the film.
<br><br>
Source power is raised slowly. The SOP ramps source power in increments of 0.5% steps, at about 1% per minute, with even smaller steps for materials such as Zn, Sn, Cr, and oxides. Fast heating causes thermal shock and spitting in the charge. Also, some materials like Cr, Zn, and oxides sublimate without fully melting, so a sudden power increase can drive the beam through the crucible.
<br><br>
A sweep pattern spreads the beam over the source so it heats uniformly, which stabilizes the evaporation rate and protects the crucible. Target rates are about 1 to 2 Å/s. Slow, steady growth gives dense, smooth films with controlled microstructure, which also controls residual stress (covered in the exfoliation section).
<br><br>
### Sputtering
In sputtering, Ar gas is ionized into a plasma, and Ar+ ions accelerate into a target, knocking atoms loose that then deposit on the substrate. There are generally two kinds of sputtering; DC and RF sputtering.
<br><br>
DC power works for conductive targets such as Ni. An insulating target would charge up under DC bias and extinguish the plasma, so oxides use RF power, which alternates polarity and avoids net charge build-up. Standard operating procedure calls for higher power for DC and a much lower power for RF, raised in small steps while monitoring reflected power until it reads zero; the impedance matched state. The Ar pressure controls how many collisions sputtered atoms go through on the way to the substrate. Sputtered atoms arrive with more energy than evaporated ones, which typically improves adhesion and film density.

## Exfoliation and stress calculation
Exfoliation (or delamination) is the breaking off of deposited material from a substrate, often in a peeling fashion. Different ways of exfoliation include water and acetone (through surface tension), physical contact through a tweezer or other equipment, and spontaneous exfoliation, where a sample will peel by itself with no external interaction. Exfoliation sensitivity will depend on stress, which depends on the pressure and thickness of the deposition. Stress is calculated through measurements via microscope.
<br><br>
At low working pressure, energetic particles hit the growing film, yielding dense, compressively stressed films. At higher pressure, atoms are thermalized by collisions and films tend to be more porous and tensile. Stored elastic energy per unit area scales with film thickness, so thicker films are closer to the delamination threshold. The adhesion between the film and substrate will also depend on the material itself. Kang and Kim's papers use an Au-Si interface with unusually low adhesion energy so that an Au film can be deliberately peeled, and they then use a thin Au layer as a "debonding layer." Shim's paper uses a 600 nm Ni film on a 2D stack acts as an "atomic-scale adhesive" and handle, because the 2D-Ni interface is much tougher than the interlayer VDW bonds in the 2D material. 
<br><br>
<img width="384" height="512" alt="image" src="https://github.com/user-attachments/assets/165a8226-4060-4599-9421-c6b0275f316c" />
<br><br>
With so many complex variables to controlled delamination, why don't we deposit directly onto a 2D interface? It can seem counterintuitive to carefully deposit a film onto a substrate and then remove it, risking jeapordizing the quality of the sample. 
<br><br>
A clean 2D film has no dangling bonds, which is why VDW stacking works, but it also means atoms landing on it do not nucleate and grow well. [Shim et al.](Nanomaterials-2018-Shim-Controlled-crack-propagation-for-atomic-precision-handling-of-wafer-scale-2D-materials.pdf) points to the high nucleation barrier on 2D materials as a core obstacle to controlling layer number by direct growth. Additionally, 2D films are incredibly thin, and deposition can damage a the one-atom layer of a 2D film. Sputtering in particular delivers energetic ions and atoms that easily break through the material. Evaporation is gentler but still heats the sample and can leave defects. Finally, direct deposition locks in the deposition properties to the specific device. By isolating steps, the film be made under optimal conditions and then judged before it is committed to a device, reducing risk and increasing quality.
<br><br>
### Methods of delamination
A few conditions ensure film quality after delamination: The film has to come off whole, without tearing, folding, or cracking; bounds of delamination can be controlled (size and location); no chemicals used to dissolve donor substrate, eliminating etchant contaminants; reusability of donor substrate (for convenience). With these conditions, liquid exfoliation is the most optimal method.
