# Reading list: permanent magnet motors and generators

A curated list of papers, reviews and manuals behind the design choices in this project. It is grouped by
topic, and each entry says which part of the project it supports. "All papers" on PM machines would run to
tens of thousands, so this keeps the ones that matter for building M1, M2, M4 and M3.

Every entry was found by web search on 2026-12-28.

- **Free full text:** a free, legal copy was seen (author repository, open-access journal).
- **Abstract only:** only the abstract or metadata was seen; read it through a library or the publisher.

None of the full texts were downloaded or checked page by page. The publisher sites (Wiley, IEEE) refuse
automated access, so open the links in a browser. A paper saved into this folder can be read and its data
used in the guide.

## Local copies (downloaded 2026-12-28)

19 free full texts are saved in this folder (open-access journals, author and university
repositories; licences as stated in each PDF, mostly CC BY):

| File | Size |
|---|---|
| [02_Zhu2017_machine_design_low_space_harmonics.pdf](02_Zhu2017_machine_design_low_space_harmonics.pdf) | 2,789 kB |
| [03_Zhu2002_analytical_field_brushless_PM.pdf](03_Zhu2002_analytical_field_brushless_PM.pdf) | 390 kB |
| [04_Energies2023_cogging_force_reduction_review.pdf](04_Energies2023_cogging_force_reduction_review.pdf) | 1,336 kB |
| [05_Energies2024_axial_flux_cogging_review.pdf](05_Energies2024_axial_flux_cogging_review.pdf) | 6,644 kB |
| [07_ZhuLiang2022_thermal_PM_machines.pdf](07_ZhuLiang2022_thermal_PM_machines.pdf) | 5,245 kB |
| [08_Wang_rotor_eddy_current_loss_PM.pdf](08_Wang_rotor_eddy_current_loss_PM.pdf) | 759 kB |
| [09_TUDelft_high_speed_rotor_losses_1.pdf](09_TUDelft_high_speed_rotor_losses_1.pdf) | 349 kB |
| [11_Energies2023_electrical_steel_manufacturing_review.pdf](11_Energies2023_electrical_steel_manufacturing_review.pdf) | 17,197 kB |
| [12_Dems2023_cutting_non_oriented_steel.pdf](12_Dems2023_cutting_non_oriented_steel.pdf) | 2,500 kB |
| [13_Paltanea2024_cutting_technologies_NO_steel.pdf](13_Paltanea2024_cutting_technologies_NO_steel.pdf) | 6,485 kB |
| [14_Chalmers_punched_vs_laser_laminations.pdf](14_Chalmers_punched_vs_laser_laminations.pdf) | 4,108 kB |
| [16_Nishanth2023_axial_flux_PM_review.pdf](16_Nishanth2023_axial_flux_PM_review.pdf) | 1,185 kB |
| [17_Vatani2025_coreless_axial_flux_review.pdf](17_Vatani2025_coreless_axial_flux_review.pdf) | 16,480 kB |
| [18_Shariati2022_coreless_AFPM_wind_generator.pdf](18_Shariati2022_coreless_AFPM_wind_generator.pdf) | 10,781 kB |
| [19_Wu_coreless_axial_flux_small_wind.pdf](19_Wu_coreless_axial_flux_small_wind.pdf) | 748 kB |
| [23_Energies2025_reducing_rare_earth_traction.pdf](23_Energies2025_reducing_rare_earth_traction.pdf) | 43,716 kB |
| [25_ECCE_ferrite_IPM_traction.pdf](25_ECCE_ferrite_IPM_traction.pdf) | 3,174 kB |
| [28_WEVJ_commutation_phase_compensation.pdf](28_WEVJ_commutation_phase_compensation.pdf) | 1,297 kB |
| [29_TI_SLAAE96_sensorless_FOC_MSPM0.pdf](29_TI_SLAAE96_sensorless_FOC_MSPM0.pdf) | 682 kB |

**Could not be downloaded automatically.** The site returned a web page or refused the request. Open these
in a browser and save them here with the same number:

- 01 El-Refaie 2006 (CORE)
- 06 Mahmouditabar, demagnetization (Cassino)
- 10 TU Delft rotor losses 2
- 15 Boglietti 2009 (PoliTo)
- 20 Anitha 3 kW AFPM (UPT)
- 21 Polinder 2006 (Durham / TU Delft)
- 22 Riba, rare-earth-free review (UPC)
- 24 Ferrari ICEM 2024 (PoliTo)
- 26 Gamazo-Real 2010 (MDPI Sensors / PMC)
- 27 Hall misalignment (KoreaScience)

Entries with only a landing page (Zhu thesis, TU Delft BLDC model and structural-mass papers, UBC thesis)
and the paid ones (El-Refaie 2010, Bianchi and Bolognani 2000, the Springer coreless paper, Piggott's
books, the concave-core paper at Wiley) are not included.

## 0  The paper you sent

| Paper | Access | Notes |
|---|---|---|
| Z. Liu, B. Zhang, Y. Hu, G. Feng, J. Wu, "Design and analysis of concave-core stator direct-drive permanent magnet motor", *IET Electric Power Applications* 17(9), 1182–1196, 2023. DOI [10.1049/elp2.12332](https://ietresearch.onlinelibrary.wiley.com/doi/10.1049/elp2.12332) · [ResearchGate](https://www.researchgate.net/publication/371448097_Design_and_analysis_of_concave-core_stator_direct-drive_permanent_magnet_motor) | Open access at Wiley (licence reported as CC BY-ND); could not be fetched from this PC | Stator with a concave circumferential profile, driving the load in parallel; shorter drive shaft, smaller universal-joint swing angle; an auxiliary yoke cuts cogging torque. A figure shows a 24-slot version. **Save the PDF here to have it turned into a design and manufacturing guide.** |

## 1  Fractional-slot concentrated windings (the 12-slot / 10-pole winding of M1, M2, M4)

| Paper | Access | Use here |
|---|---|---|
| A. M. El-Refaie, "Fractional-Slot Concentrated-Windings Synchronous Permanent Magnet Machines: Opportunities and Challenges", *IEEE Trans. Industrial Electronics* 57(1), 107–121, 2010. DOI 10.1109/TIE.2009.2030211 | abstract only | The standard review: why one coil per tooth gives high power density, low cogging, fault tolerance; the rotor-loss drawbacks (principle §2.1) |
| A. M. El-Refaie, T. M. Jahns, D. W. Novotny, "Analysis of Surface Permanent Magnet Machines with Fractional-Slot Concentrated Windings", *IEEE Trans. Energy Conversion* 21(1), 34–43, 2006. [UW–Madison](https://minds.wisc.edu/items/9e3fb533-d868-4372-a78c-a2150b47e1a9) · [CORE PDF](https://core.ac.uk/download/481035724.pdf) | free full text | Analysis of SPM machines with FSCW: winding factors, inductance, flux weakening |
| Z. Q. Zhu et al., machine design with low space harmonics, *CES Trans. Electrical Machines and Systems*, 2017. [White Rose PDF](https://eprints.whiterose.ac.uk/131402/1/CJEE_Machine%20design%20witn%20low%20space%20harmonic_Nov2017.pdf) | free full text | Reducing the sub-harmonics of FSCW windings (rotor loss, noise) |

## 2  Air-gap field and analytical design (calc_motor.py method)

| Paper | Access | Use here |
|---|---|---|
| Z. Q. Zhu, D. Howe, C. C. Chan, "Improved analytical model for predicting the magnetic field distribution in brushless permanent-magnet machines", *IEEE Trans. Magnetics* 38(1), 229–238, 2002. [White Rose PDF](https://eprints.whiterose.ac.uk/874/1/zhuzq16.pdf) | free full text | Analytical gap field for inner and outer rotors, radial or parallel magnetisation: the next step beyond the magnetic-circuit Bg formula in calc_motor.py |
| Z. Q. Zhu, PhD thesis, University of Sheffield, 1991: instantaneous magnetic field distribution in surface-mounted PM brushless DC motors. [White Rose eTheses](https://etheses.whiterose.ac.uk/2968) | free full text | Full derivation of the analytical field model |
| Improved analytical model of a PM brushless DC motor, TU Delft. [Repository](https://repository.tudelft.nl/islandora/object/uuid:e8de3a0b-c4c9-4e48-adaf-2017ea925ad2) | free full text | Analytical BLDC model including slotting |

## 3  Cogging torque (why 12/10 and the auxiliary-yoke idea in §0)

| Paper | Access | Use here |
|---|---|---|
| N. Bianchi, S. Bolognani, "Design techniques for reducing the cogging torque in surface-mounted PM motors", IEEE IAS Annual Meeting, 2000. [CORE record](https://core.ac.uk/works/29477014) · [Padova](https://research.unipd.it/handle/11577/2461787) | abstract only | Slot/pole choice, magnet arc, skew, notching, and when each fails (the 0.83 magnet arc and 12/10 choice) |
| "Methods for Reducing Cogging Force in Permanent Magnet Machines: A Review", *Energies* 16(1), 422, 2023. [MDPI](https://mdpi.com/1996-1073/16/1/422) | free full text (open access) | Classified list of cogging-reduction methods per machine type |
| Review of cogging reduction in axial-flux machines, *Energies* 17(5), 1089, 2024. [MDPI](https://mdpi.com/1996-1073/17/5/1089) | free full text | Applies to M3 if an iron-cored stator is ever used |

## 4  Magnets, demagnetisation and rotor losses

| Paper | Access | Use here |
|---|---|---|
| F. Mahmouditabar et al., "The Demagnetization Phenomenon in PM Machines: Principles, Modeling, and Design Considerations". [Cassino PDF](https://iris.unicas.it/retrieve/124718e9-9834-4091-a85f-e9ba5b0842ab/The_Demagnetization_Phenomenon_in_PM_Machines_Principles_Modeling_and_Design_Considerations.pdf) | free full text | Why SH grade, how current and temperature demagnetise NdFeB (principle §2.2, firmware temperature limits) |
| Z. Q. Zhu, D. Liang, perspective on thermal analysis and management of PM machines, *Energies* 15, 8189, 2022. [White Rose PDF](https://eprints.whiterose.ac.uk/id/eprint/194427/1/energies-15-08189-v4.pdf) | free full text | Magnet temperature, cooling choices (M4 water jacket) |
| J. Wang et al. (ABB), rotor eddy-current loss in PM brushless machines. [White Rose PDF](https://eprints.whiterose.ac.uk/42577/1/Wang_Rotor.pdf) | free full text | Magnet eddy loss in FSCW machines; why M2/M4 magnets are segmented |
| TU Delft papers on high-speed PM rotors: magnet segmentation and retaining sleeves. [1](https://repository.tudelft.nl/file/File_1eb3cde1-a5ad-4ada-965e-5adaa05cc0a5) · [2](https://repository.tudelft.nl/file/File_bf39f01c-bba6-4abe-9341-9b130c0e02b8) | free full text | Sleeve and banding design (M4 banding at 32 m/s) |

## 5  Iron loss, laminations and their manufacture

| Paper | Access | Use here |
|---|---|---|
| "A Review on the Effect of Electrical Steel Manufacturing Processes on the Performance of Electric Machines", *Energies* 16(24), 7954, 2023. [DOI](https://doi.org/10.3390/en16247954) | free full text | Cutting can double local iron loss; the basis of the 1.5 build factor in calc_motor.py and the optional stress-relief anneal (MECHANICAL §3.1) |
| M. Dems, Z. Gmyrek, K. Komeza, cutting technology and magnetic properties of non-oriented steel, *Energies* 16(11), 4299, 2023. [MDPI](https://mdpi.com/1996-1073/16/11/4299) | free full text | Guillotine, punching, laser compared |
| V. Paltanea et al., review of non-oriented steels cut by different technologies, *Materials* 17(6), 1345, 2024. [MDPI](https://mdpi.com/1996-1944/17/6/1345) | free full text | Waterjet and EDM damage less than laser or punching |
| Chalmers thesis: punched vs laser-cut laminations, up to 24 % more machine iron loss with laser. [Chalmers](https://odr.chalmers.se/server/api/core/bitstreams/a642e65d-875e-43fe-8f57-7bd938ae2f02/content) | free full text | Choosing cutting method for series production |
| Bertotti loss-separation model (hysteresis, eddy, excess), as implemented in FE tools. [Altair Flux notes](https://help.altair.com/flux/Flux/Help/english/UserGuide/English/topics/IronLossesBertottiModel.htm) | documentation | A better iron-loss model than the Steinmetz-type formula in calc_motor.py |

## 6  Thermal design

| Paper | Access | Use here |
|---|---|---|
| A. Boglietti, A. Cavagnino, D. Staton, M. Shanel, M. Mueller, C. Mejuto, "Evolution and Modern Approaches for Thermal Analysis of Electrical Machines", *IEEE Trans. Industrial Electronics* 56(3), 871–882, 2009. DOI 10.1109/TIE.2008.2011622. [PoliTo PDF](https://iris.polito.it/retrieve/handle/11583/1938008/51108/1938008.pdf) | free full text | Lumped thermal networks to check the shear-stress / cooling assumptions for M1, M2, M4 |

## 7  Axial-flux and coreless generators (M3)

| Paper | Access | Use here |
|---|---|---|
| Nishanth, Van Verdeghem, Severson, "A Review of Axial Flux Permanent Magnet Machine Technology", *IEEE Trans. Industry Applications*, 2023. [OSTI preprint](https://www.osti.gov/servlets/purl/1825650) | free full text (preprint) | Topologies, sizing, manufacturing of AFPM machines |
| Vatani, Eastham, Ionel, review of coreless axial-flux PM machines (single, double-sided, multi-disc, Halbach), *IEEE Trans. Transportation Electrification*, 2025. [UKY SPARK PDF](https://sparklab.engr.uky.edu/sites/spark/files/2025-06/2025%20IEEE%20Trans%20TTE%20UK%20SPARK%20Review%20Coreless%20Axial%20Flux%20Permanent%20Magnet%20Machines%20Electric%20Aircraft%20Propulsion.pdf) | free full text | Coreless stator design, eddy loss in the coils, Halbach option for M3 |
| Shariati, Behnamfar, Potter, integrated design approach for a coreless axial-flux PM wind generator, *Energies* 15, 3262, 2022 (CC BY). [Reading PDF](https://centaur.reading.ac.uk/104960/1/energies-15-03262.pdf) | free full text | Minimising magnet use and maximising efficiency of a coreless AFPM wind generator: directly comparable with M3 |
| Wu et al., axial-flux machine with coreless armature for a small direct-driven wind turbine. [Brunel PDF](https://bura.brunel.ac.uk/bitstream/2438/22592/1/FullText.pdf) | free full text | Small direct-drive coreless generator, test results |
| Design procedure for coreless-stator axial-flux PM synchronous machines, *Electrical Engineering* (Springer), 2017. [Springer](https://link.springer.com/article/10.1007/s00202-017-0540-4) | abstract only | Step-by-step coreless design |
| Anitha, Bharani Kumar, design of a 3 kW axial-flux PM generator considering wind turbine characteristics (ironless stator). [UPT PDF](https://dspace.upt.ro/jspui/bitstream/123456789/7120/1/BUPT_ART_Anitha_f.pdf) | free full text | Same power class as M3 |
| Dehshiri, Ketabi, coreless axial flux-switching generator for micro wind turbines, *Energy Science & Engineering*, 2022. [DOAJ](https://doaj.org/article/2d8c8afa96504a53bdcc3731891ff9c5) | open access (DOAJ) | Alternative coreless topology |
| H. Piggott, *A Wind Turbine Recipe Book* / axial flux alternator windmill plans (metric edition 2008; 2F 400 W ferrite manual). [Mills Archive](https://new.millsarchive.org/library/index/6144) · [Scoraig Wind](https://scoraigwind.co.uk/?p=1939) | book (bought) | The practical build method behind M3: coil winder, resin casting, magnet rotors, jacking screws, furling tail |

## 8  Direct-drive generators: system choice

| Paper | Access | Use here |
|---|---|---|
| H. Polinder, F. F. A. van der Pijl, G.-J. de Vilder, P. J. Tavner, "Comparison of direct-drive and geared generator concepts for wind turbines", *IEEE Trans. Energy Conversion* 21(3), 725–733, 2006. [TU Delft](https://repository.tudelft.nl/record/uuid:95918ec1-9057-49dc-ae3c-435424a98c12) · [Durham](https://dro.dur.ac.uk/6704) | free full text | Direct-drive PM gives the most energy; geared DFIG the best energy per cost (PM_vs_induction.md §3) |
| Comparison of generator topologies for direct-drive wind turbines including structural mass, TU Delft. [Repository](https://repository.tudelft.nl/record/uuid:47bdcc60-161f-41d7-8890-c05701a6554d) | free full text | Structural mass of direct-drive generators |

## 9  Rare-earth-free alternatives (if NdFeB is too costly)

| Paper | Access | Use here |
|---|---|---|
| P. Riba et al., "Rare-earth-free propulsion motors for electric vehicles: a technology review". [UPC e-print](https://upcommons.upc.edu/bitstream/handle/2117/87933/Rev1_2015_12_14_e-print.pdf) | free full text | Ferrite PM, reluctance and induction compared; ferrite costs about 1/25 of NdFeB |
| Review of reducing rare-earth magnet use in traction machines, *Energies* 18(9), 2274, 2025. [MDPI](https://www.mdpi.com/1996-1073/18/9/2274/html) | free full text | Magnet-free and magnet-assisted options |
| Ferrari et al., ferrite-assisted synchronous reluctance traction motors, ICEM 2024. [PoliTo PDF](https://iris.polito.it/bitstream/11583/2993315/1/2024_ICEM_VCC_PoliTO.pdf) | free full text | Ferrite-assisted SynRM as an alternative to M4 |
| Ferrite IPM traction machine 80 kW / 12 000 rpm, ECCE. [White Rose PDF](https://eprints.whiterose.ac.uk/192512/1/ECCE_conference-template_Khoa_Kais_GG_V3_Good.pdf) | free full text | Ferrite gap flux and its limits |

## 10  Drives: Hall sensors, sensorless and FOC (Way B firmware, Way A controllers)

| Paper | Access | Use here |
|---|---|---|
| Gamazo-Real, Vázquez-Sánchez, Gómez-Gil, "Position and Speed Control of Brushless DC Motors Using Sensorless Techniques and Application Trends", *Sensors* 10(7), 6901–6947, 2010. [MDPI](https://www.mdpi.com/1424-8220/10/7/6901) · [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC3231115) | free full text | Back-EMF and observer methods: a future sensorless mode for the ATmega32 firmware |
| Compensation of misaligned Hall sensors in BLDC motors (least-squares balancing, back-EMF position error), *J. Electrical Engineering & Technology*, 2016. [KoreaScience PDF](https://koreascience.kr/article/JAKO201620240596781.pdf) | free full text | Same problem as the firmware's Hall learn (principle §3.4) |
| Closed-loop compensation of commutation phase deviation in BLDC motors, *World Electric Vehicle Journal* 15(5), 203. [MDPI](https://mdpi.com/2032-6653/15/5/203) | free full text | Commutation-angle correction while running |
| Phung, MTPA control with Hall misalignment, UBC thesis, 2025. [UBC cIRcle](https://open.library.ubc.ca/cIRcle/collections/52966/items/1.0448501) | free full text | Hall errors and torque ripple in cheap BLDC motors |
| Texas Instruments, sensorless FOC for BLDC/PMSM on MSPM0 microcontrollers, app note SLAAE96. [TI](https://ti.com/lit/slaae96) | free (vendor note) | How the Way A sine/FOC controllers work; a path to FOC on a better MCU |
| Patents on Hall misalignment: US7423396 (alignment from back-EMF), US7808200, US8058826. [US7423396](https://patents.google.com/patent/US7423396) | free | Commercial approaches to the same problem |

## How to use this list

1. To bring a paper's data into the design, download its PDF in a browser and save it in this folder
   (`docs/references/`). It can then be read and its numbers used in the guide.
2. Priorities for this project:
   - **§1 and §3** check the winding and magnet-arc choices of M1, M2, M4.
   - **§7** (Shariati, Anitha, Wu) check M3.
   - **§5** affects the iron-loss margin.
   - **§10** points to firmware improvements.
3. Keep the publisher's copyright: open-access papers here are mostly CC BY or CC BY-ND. Keep copies for
   your own use; do not redistribute modified versions of CC BY-ND papers.
