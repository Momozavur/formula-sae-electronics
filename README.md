# Formula SAE – race car electronics

<img src="images/car.webp" alt="Formula SAE competition car" width="70%" />

Six board designs built for the 2026 Yale Bulldogs Racing Formula SAE electric car, handling communication, power distribution, precharge and battery temperature monitoring.

**→ [Watch the project video (in Bulgarian)](https://www.instagram.com/p/DZhKZ5NRJ7F/)**

## What's Inside

| Board | Role |
| --- | --- |
| [Temperature Shields](temperature-v2/) | Four-layer STM32F103 board with external SPI ADCs, CAN, isolated power and fusible links for the 370 V pack |
| [Temperature Dev Board](temperature-development/) | Isolated STM32G474 development board for the monitoring modules |
| [High voltage](high-voltage/) | Relay board for the precharge circuit |
| [Power distribution](power-distribution/) | Two-layer 12 V to 5 V and 3.3 V supply with three switched 12 V outputs |
| [CAN node V1](can-node-v1/) | Teensy 4.1 with an SN65HVD231 CAN transceiver and D-sub connector |
| [CAN node V2](can-node-v2/) | Revised node with onboard power conversion and switching |

<p align="left">
  <img src="images/temperature-development.webp" alt="Temperature Dev Board" width="50.3%" />
  <img src="images/hvpcb.webp" alt="Relay board" width="45.7%" />
</p>

<p align="left">
  <img src="images/temp.webp" alt="Temperature Shields" width="64.4%" />
  <img src="images/pdm.webp" alt="Power distribution module" width="31.6%" />
</p>

## Board Gallery

### Temperature Shields

[KiCad project](temperature-v2/BDRTempV2.kicad_pro) · [Schematic](temperature-v2/BDRTempV2.kicad_sch) · [Board](temperature-v2/BDRTempV2.kicad_pcb)

<img src="temperature-v2/render-layout.webp" alt="Formula SAE · Temperature Shields · top view" width="100%" />

### Temperature Dev Board

[KiCad project](temperature-development/STM32G474RET6_%20Isolated.kicad_pro) · [Schematic](temperature-development/STM32G474RET6_%20Isolated.kicad_sch) · [Board](temperature-development/STM32G474RET6_%20Isolated.kicad_pcb)

<img src="temperature-development/render-layout.webp" alt="Temperature development board render" width="460" />

### High-voltage relays

[KiCad project](high-voltage/HV%20PCB%20redesign.kicad_pro) · [Schematic](high-voltage/HV%20PCB%20redesign.kicad_sch) · [Board](high-voltage/HV%20PCB%20redesign.kicad_pcb)

<img src="high-voltage/render-layout.webp" alt="Formula SAE · High-voltage relays · top view" width="460" />

### Power distribution

[KiCad project](power-distribution/BR24_PDM_pcb_v2.kicad_pro) · [Schematic](power-distribution/BR24_PDM_pcb_v2.kicad_sch) · [Board](power-distribution/BR24_PDM_pcb_v2.kicad_pcb)

<img src="power-distribution/render-layout.webp" alt="Formula SAE · Power distribution · top view" width="460" />

### CAN node V1

[KiCad project](can-node-v1/canpcb.kicad_pro) · [Schematic](can-node-v1/canpcb.kicad_sch) · [Board](can-node-v1/canpcb.kicad_pcb) · [Enclosure](can-node-v1/cad/enclosure.step)

<img src="can-node-v1/render-layout.webp" alt="Formula SAE · CAN node V1 · top view" width="460" />

### CAN node V2

[KiCad project](can-node-v2/BDR_Intro_Proj.kicad_pro) · [Schematic](can-node-v2/BDR_Intro_Proj.kicad_sch) · [Board](can-node-v2/BDR_Intro_Proj.kicad_pcb) · [Enclosure](can-node-v2/cad/enclosure.step)

<img src="can-node-v2/render-layout.webp" alt="Formula SAE · CAN node V2 · top view" width="460" />

## Credits

Built with Nicholas Huber, Byran Huang, [Kaloyan Dimitrov](https://github.com/kaloyankdimitrov), Gusty Jothaprasert, and the rest of the [Yale Bulldogs Racing](https://www.bulldogsracing.com) team.

## License

This project is licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0).
