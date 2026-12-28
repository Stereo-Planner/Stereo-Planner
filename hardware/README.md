# Stereo-MAV

[Paper](https://arxiv.org/abs/2610.15560) · [Stereo-Planner](https://github.com/Stereo-Planner/Stereo-Planner) · [Bill of materials](BOM.xlsx) · [SOLIDWORKS assembly](01_cad_files/Stereo-MAV.SLDASM) · [STEP model](01_cad_files/Stereo-MAV.STEP)

Stereo-MAV is the quadrotor used in [*Stereo-Planner: Learning Stereo-to-Trajectory Planning for Zero-Shot Sim-to-Real Quadrotor Navigation*](https://arxiv.org/abs/2610.15560). It has a 112 mm diagonal wheelbase, 2.5-inch propellers and a takeoff weight of 420 g. The front-facing stereo cameras have a 120 mm baseline.

The **Flight Platform** can fly without the vision kit when connected to a 4S LiPo battery. The **Stereo Vision Kit** adds synchronized stereo cameras and a Jetson Orin NX for onboard perception and autonomous navigation.

![Stereo-MAV with front-facing stereo cameras and a one-piece propeller guard](03_media/Stereo-MAV.PNG)

## Exploded view

![Stereo-MAV disassembly and reassembly](03_media/Stereo-MAV_Exploded/Stereo-MAV_Exploded.gif)

[Exploded assembly](01_cad_files/Stereo-MAV_Exploded.SLDASM) · [High-resolution image](03_media/Stereo-MAV_Exploded/Stereo-MAV_Exploded.PNG) · [4K video](03_media/Stereo-MAV_Exploded/Stereo-MAV_Exploded.mp4)

## Repository structure

[BOM.xlsx](BOM.xlsx) lists parts and quantities for one aircraft. File paths in the workbook are relative to the repository root.

### [01_cad_files/](01_cad_files/) - CAD models

- **Earlier SOLIDWORKS versions and other CAD software** - Open [Stereo-MAV.STEP](01_cad_files/Stereo-MAV.STEP) (95.7 MiB) in a STEP AP214 viewer or compatible CAD application. This standalone model includes the complete aircraft geometry but omits the native SOLIDWORKS feature history.
- **SOLIDWORKS 2025 or later** - Open [Stereo-MAV.SLDASM](01_cad_files/Stereo-MAV.SLDASM) for the complete aircraft or [Stereo-MAV_Exploded.SLDASM](01_cad_files/Stereo-MAV_Exploded.SLDASM) for the exploded view. The native files were saved in SOLIDWORKS 2025.

Keep the following folders alongside both native assemblies so SOLIDWORKS can locate their components.

- **[01_Flight_Platform/](01_cad_files/01_Flight_Platform/)** — Frame, motors, propellers, propeller guard, flight controller, standoff and XT30 mount.
  - [Cine25_motor/](01_cad_files/01_Flight_Platform/Cine25_motor/) — Motor assembly, rotor and stator.
  - [Flight_Controller/](01_cad_files/01_Flight_Platform/Flight_Controller/) — All-in-one (AIO) flight controller with an integrated 4-in-1 electronic speed controller (ESC) and USB-C connector.
- **[02_Stereo_Vision_Kit/](01_cad_files/02_Stereo_Vision_Kit/)** — Stereo cameras, onboard computer, housing and power components.
  - [Battery_Pack/](01_cad_files/02_Stereo_Vision_Kit/Battery_Pack/) — Battery, enclosure and pack assembly.
  - [Orin_NX/](01_cad_files/02_Stereo_Vision_Kit/Orin_NX/) — Jetson Orin NX module, carrier board, heat sink, fan and bracket.
  - [Stereo_Cam/](01_cad_files/02_Stereo_Vision_Kit/Stereo_Cam/) — Camera model, field of view and synchronization board.
  - [SVK_Housing.SLDPRT](01_cad_files/02_Stereo_Vision_Kit/SVK_Housing.SLDPRT) — Original housing modeled as a single part.
  - [SVK_Housing_Exploded/](01_cad_files/02_Stereo_Vision_Kit/SVK_Housing_Exploded/) — The same housing split into a main frame, two camera covers and a Jetson cover for the exploded assembly.
- **[03_Accessories/](01_cad_files/03_Accessories/)** — Connectors, fasteners and wiring.
  - [01_Connectors/](01_cad_files/03_Accessories/01_Connectors/) — XT30 connectors, interface PCB and five-pin XH connector.
  - [02_Screws/](01_cad_files/03_Accessories/02_Screws/) — M2 and M3 screws.
  - [03_Cables/](01_cad_files/03_Accessories/03_Cables/) — Main power cable, flight controller power cable and motor leads.

### [02_manufacturing/](02_manufacturing/) — Fabrication files

- **[01_3d_printing/](02_manufacturing/01_3d_printing/)** — STL files grouped by assembly.
  - [battery_housing/](02_manufacturing/01_3d_printing/battery_housing/) — Battery enclosure body, end cover and covers for the XH and XT30 connectors.
  - [suite_frame/](02_manufacturing/01_3d_printing/suite_frame/) — Vision housing, camera covers, Jetson cover and heat sink bracket.
  - [xt30_mount.STL](02_manufacturing/01_3d_printing/xt30_mount.STL) — XT30 connector mount.
- **[02_laser_cutting/](02_manufacturing/02_laser_cutting/)** — Carbon fiber frame drawing.
  - [Drone_Frame_112mm.DWG](02_manufacturing/02_laser_cutting/Drone_Frame_112mm.DWG) — Frame with a 112 mm diagonal wheelbase, cut from 2.5 mm thick carbon fiber plate.

### [03_media/](03_media/) — Renders, animation and power diagram

- [Stereo-MAV.PNG](03_media/Stereo-MAV.PNG) — Aircraft overview shown at the top of this page.
- **[Stereo-MAV_Exploded/](03_media/Stereo-MAV_Exploded/)** — Assembled and exploded renders, animated GIF and 4K video.
- [Power distribution diagram](03_media/Stereo-MAV_Power_Distribution.png).

## Power distribution

The 4S LiPo battery supplies 14–16.8 V DC through an XT30 connector. A soldered junction splits the main power cable into two parallel branches.

- **Flight Platform** - The frame-mounted XT30 inlet connects directly to the AIO flight controller. The integrated ESC drives the four brushless motors.
- **Stereo Vision Kit** - The XN-50H DC-DC converter supplies regulated 12 V DC at up to 5 A to the Jetson Orin NX carrier board through XT30. The carrier board supplies 5 V to the stereo camera module through the USB-C port on its synchronization board.

![Power distribution from the 4S battery to the flight controller and motors on one branch and the Jetson Orin NX and stereo camera module on the other](03_media/Stereo-MAV_Power_Distribution.png)
