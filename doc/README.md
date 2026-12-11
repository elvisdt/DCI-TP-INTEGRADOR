## Documentación ##

| Archivo | Contenido |
|---|---|
| [propuesta](propuesta) | Propuesta del TP: fotos de la placa original, esquemático de referencia y fuentes |
| [RTLS_UWB_Click_esquematico.pdf](RTLS_UWB_Click_esquematico.pdf) | Esquemático: raíz (bloques), 10_Power, 20_UWB_module y 30_interface |
| [RTLS_UWB_Click_pcb.pdf](RTLS_UWB_Click_pcb.pdf) | PCB, una página por capa: F.Cu, B.Cu, serigrafía, F.Fab/B.Fab (montaje) y documentación |
| [checklist_sch.ods](checklist_sch.ods) | Checklist de autorrevisión de esquemático y PCB |
| [img](img) | Renders 3D: cara superior, inferior y perspectiva |

## Resumen de revisiones ##

### Rev A (diciembre 2026) ###

Primera versión completa: esquemático, PCB y archivos de fabricación.

**Respecto de la placa original (MIKROE-6863)**

* Se eliminó el circuito ClickID (DS28E36 y 74LVC1G3157).
* Se mantienen el circuito, el formato mikroBUS y la posición del módulo, de los conectores y de los pulsadores.
* El PCB se rehízo completo: ubicación de los componentes pasivos, ruteo, planos y serigrafía propios.

**Etapas del diseño**

1. Esquemático en 3 hojas jerárquicas más una raíz con el diagrama de bloques. ERC: 0 errores.
2. Reglas de diseño: clases de red Default, Potencia, USB y GND (ver el [README principal](../README.md)) y reglas propias en `RTLS_UWB_Click.kicad_dru`.
3. Ubicación: el módulo DWM3001C y los conectores mikroBUS quedan fijos, como en el original. Los capacitores de desacople van junto a sus pines, el USB y la carga en la cara inferior, y los LEDs y pulsadores arriba.
4. Ruteo, en este orden: planos de GND en ambas caras, par USB (en B.Cu, con protección USBLC6 en línea), potencia (0,5 mm, vías de 0,8/0,4 mm, dobles en VBUS, VCC-CHG y +5V) y señales (SPI, UART, I2C, NFC, SWD, LEDs).
5. Cosido de GND, revisión de islas y del plano debajo del par USB.
6. Terminación: ángulos a 45°, serigrafía con rótulos funcionales, fiduciales en las dos caras, título, notas y cotas en las capas de documentación.
7. Verificación: DRC con 0 errores, 0 sin rutear y paridad con el esquemático; revisión de gerbers.

**Decisiones a destacar**

* Par USB: los dos canales del USBLC6-2 se usan cruzados respecto de lo habitual (D+ en los pines 1-6, D− en los pines 3-4). Así el par atraviesa el integrado y llega al módulo sin cruzarse y sin vías extra. La polaridad no cambia.
* Debajo del módulo solo hay vías tapadas, porque el módulo tiene pads de prueba expuestos en su cara inferior.
* No hay agujeros de sujeción: la placa se fija con los conectores mikroBUS, como la original.

**Pendiente**

* Revisión independiente por un compañero.
* Fabricación y prueba de la placa.
