## Bibliotecas del proyecto ##

Origen de los símbolos, huellas y modelos 3D usados en el diseño.

* `RTLS_UWB_Click.kicad_sym`: símbolos del proyecto (nickname `RTLS_UWB_Click`).
* `DWM3001C.kicad_sym` y `MC34671AEPR2.kicad_sym`: archivos originales descargados. Se conservan como respaldo; los símbolos ya están copiados en `RTLS_UWB_Click.kicad_sym`.
* `RTLS_UWB_Click.pretty/`: huellas del proyecto (nickname `RTLS_UWB_Click`).
* `3dmodels/`: modelos STEP que no están en la instalación de KiCad. Las huellas los referencian con `${KIPRJMOD}/lib/3dmodels/`, así que el proyecto se abre en otra PC con el 3D completo.

### Elementos propios o descargados (en esta carpeta) ###

| Componente | Símbolo | Huella | Modelo 3D | Origen |
|---|---|---|---|---|
| DWM3001C (Qorvo, U201) | `RTLS_UWB_Click:DWM3001C` (SnapMagic) | `XCVR_DWM3001C` (SnapMagic, con las áreas de exclusión de la antena) | `DWM3001C.step` (propio) | Símbolo y huella: SnapMagic / SnapEDA (https://www.snapeda.com, búsqueda "DWM3001C"). Modelo 3D: generado para este proyecto con CadQuery a partir de las cotas de la hoja de datos (Rev B, fig. 4: 19,13 × 27,1 × 3,2 mm). Es simplificado. |
| MC34671AEPR2 (NXP, U101) | `RTLS_UWB_Click:MC34671AEPR2` (SnapMagic) | `DFN200X300X65-9N` (SnapMagic). Cambios: se agregó el courtyard en F.CrtYd, que faltaba, y se bajó la expansión de máscara de los pads 1–8 de 0,102 a 0,03 mm para evitar puentes de máscara. | `MC34671AEPR2.step` (SnapMagic) | SnapMagic / SnapEDA (https://www.snapeda.com, búsqueda "MC34671AEPR2") |
| PMEG3020CPA (Nexperia, D101) | Biblioteca de KiCad | `HUSON-3-1EP_2x2mm_P1.3mm_EP1.1x1.6mm`, copia de la huella oficial `Package_SON:HUSON-3-1EP_2x2mm_P1.3mm_EP1.1x1.6mm` de KiCad | `HUSON-3-1EP_2x2mm_P1.3mm_EP1.1x1.6mm.step` (propio) | Huella: biblioteca oficial de KiCad 10. Modelo 3D: generado con CadQuery (2 × 2 × 0,65 mm, SOT1061), porque la biblioteca de KiCad no trae modelo para esta huella. |
| S2B-PH-SM4-TB (JST, J102) | Biblioteca de KiCad | Biblioteca de KiCad (`Connector_JST`) | `JST_PH_S2B-PH-SM4-TB_1x02-1MP_P2.00mm_Horizontal.step` (propio) | Modelo 3D generado con CadQuery a partir del contorno F.Fab de la huella. Es simplificado. |
| ASMT-YTB7-0AA02 (Broadcom, D301) | Biblioteca de KiCad | Biblioteca de KiCad (`LED_SMD:LED_RGB_PLCC-6`) | `LED_RGB_PLCC-6.step` (propio) | Modelo 3D generado con CadQuery (3,4 × 3,4 × 1,9 mm). Es simplificado. |

Los modelos marcados como "propio" se hicieron solo para la vista 3D y la verificación mecánica (alturas y colisiones). No reemplazan los modelos del fabricante.

### Elementos de las bibliotecas oficiales de KiCad 10 (sin modificar) ###

* **Símbolos**: `Device` (R, C, LED, LED_RGB, D_Schottky, FerriteBead), `Connector`, `Connector_Generic`, `Diode`, `Mechanical`, `Power_Protection` (USBLC6-2SC6), `Regulator_Linear` (SPX3819M5-L), `Switch`, `Transistor_BJT` (DTC114E), `Transistor_FET` y `power`.
* **Huellas y modelos 3D** (`${KICAD10_3DMODEL_DIR}`): `Resistor_SMD`, `Capacitor_SMD`, `Inductor_SMD` y `LED_SMD` (todos en 0805), `Diode_SMD` (SOD-123F, SOD-323), `Package_TO_SOT_SMD` (SOT-23, SOT-23-5, SOT-23-6), `Button_Switch_SMD` (PTS810), `Connector_USB` (GCT USB4105), `Connector_PinHeader_2.54mm` y `_1.27mm`, `TestPoint`, `Fiducial` y `MountingHole`.

### Licencias ###

* Bibliotecas oficiales de KiCad: [CC-BY-SA 4.0 con excepción](https://www.kicad.org/libraries/license/). La excepción permite usarlas en diseños propios sin que el diseño herede la licencia.
* Elementos de SnapMagic (SnapEDA): se usan según los términos de uso de SnapMagic (snapeda.com). Se citan como fuente; no se redistribuyen como biblioteca aparte de este proyecto.
* Modelos 3D propios (generados con CadQuery): misma licencia que el proyecto (CERN-OHL-S-2.0).
