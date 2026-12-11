## Trabajo práctico INTEGRADOR de la asignatura DCI ##
Este repositorio contiene el trabajo práctico final para la asignatura de Diseño de Circuitos Impresos de la carrera de posgrado de FIUBA.

* Autor: Elvis De la Torre
* Título corto del trabajo: Réplica de la RTLS UWB Click (Qorvo DWM3001C)
* Descripción: Réplica de la placa RTLS UWB Click (MIKROE-6863), basada en el módulo Qorvo DWM3001C, para medición de distancia y localización por UWB. Incluye cargador de batería Li-ion, LDO de 3,3 V, USB Type-C y conector mikroBUS. El objetivo es rediseñar la placa como base para su uso en el trabajo final de la Especialización en Sistemas Embebidos (CESE-FIUBA). Como modificación inicial respecto del original, se elimina el circuito ClickID (DS28E36 y 74LVC1G3157).
* Cursada: OCT-NOV-DIC 2026
* Estado: **Rev A terminada** (diseño completo, verificado y con archivos de fabricación).

## La placa ##

| Cara superior | Cara inferior |
|:---:|:---:|
| ![Render 3D, cara superior](doc/img/render_superior.png) | ![Render 3D, cara inferior](doc/img/render_inferior.png) |

<p align="center"><img src="doc/img/render_perspectiva.png" alt="Render 3D en perspectiva" width="480"></p>

### Características ###

* Formato Click mikroBUS (25,4 × 48,26 mm), PCB de 2 capas FR-4 de 1,6 mm, cobre 1 oz, terminación ENIG.
* Módulo Qorvo DWM3001C (UWB + BLE, nRF52833), con la antena sobresaliendo del borde superior de la placa.
* Alimentación: USB Type-C (con protección ESD USBLC6), +5 V o 3,3 V desde mikroBUS, o batería Li-ion (cargador MC34671 y LDO de 3,3 V).
* Interfaces al mikroBUS: SPI, UART, I2C, RST e INT. Conector SWD de 2×3 (1,27 mm) para programar el módulo.
* LED RGB, LEDs de carga, TX, RX y encendido, y pulsadores RST y MAIN.
* Test points de las tensiones (VUSB, +5V, VCHG, VBAT, VCC, 3V3, GND) y de I2C y NFC.

### Reglas de diseño ###

| Clase | Redes | Pista / separación | Vía (diámetro / taladro) |
|---|---|---|---|
| Default | señales | 0,20 / 0,15 mm | 0,7 / 0,3 mm |
| Potencia | VUSB, VBUS, VCC-CHG, VCC-BAT, VCC, 3V3_LDO, 3V3, +5V | 0,50 / 0,25 mm | 0,8 / 0,4 mm |
| USB | par USB (D±, P/N) | clase 0,30 mm; ruteado a 0,25 mm de ancho y 0,25 mm de separación (regla: 0,15–0,30 mm) | 0,7 / 0,3 mm |
| GND | planos en ambas caras + vías de cosido | — | 0,7 / 0,3 mm |

Otras decisiones: ángulos a 45°, par USB en B.Cu sobre plano continuo, debajo del módulo solo vías tapadas, cobre a 0,5 mm del borde y fiduciales en ambas caras. La serigrafía lleva solo rótulos funcionales, como el Click original; las referencias de los componentes están en las capas F.Fab y B.Fab (plano de montaje).

### Verificación ###

* ERC: 0 errores.
* DRC: 0 errores, 0 conexiones sin rutear y 0 diferencias entre esquemático y PCB.
* Gerbers revisados: 9 capas y taladros PTH/NPTH completos y alineados.
* Checklist de autorrevisión completado: [doc/checklist_sch.ods](doc/checklist_sch.ods).

Proyecto hecho con **KiCad 10**.


## Licencia de este trabajo ##
Este diseño de hardware se distribuye bajo la licencia **CERN Open Hardware Licence Version 2 - Strongly Reciprocal (CERN-OHL-S-2.0)**. El texto completo está en el archivo [LICENSE](LICENSE).

Para este diseño, la "fuente" en el sentido de la licencia son los archivos del proyecto KiCad del directorio [pcb](pcb) (`.kicad_pro`, `.kicad_sch`, `.kicad_pcb` y las bibliotecas propias de `pcb/RTLS_UWB_Click/lib`).

El diseño está basado en la placa RTLS UWB Click de MikroElektronika. Las hojas de datos, imágenes y archivos CAD de terceros de los directorios [info](info) y [doc/propuesta](doc/propuesta) pertenecen a sus respectivos autores y no están alcanzados por esta licencia.

## Estructura del repositorio ##

* **doc**: documentación propia del trabajo ([doc/README.md](doc/README.md): resumen de revisiones).
  * [doc/propuesta](doc/propuesta): propuesta del TP, con fotos de ambas caras de la placa original, el esquemático de referencia y las fuentes.
  * [RTLS_UWB_Click_esquematico.pdf](doc/RTLS_UWB_Click_esquematico.pdf): esquemático completo (4 hojas).
  * [RTLS_UWB_Click_pcb.pdf](doc/RTLS_UWB_Click_pcb.pdf): PCB por capas (cobre, serigrafía, montaje y documentación).
  * [checklist_sch.ods](doc/checklist_sch.ods): checklist de autorrevisión.
  * [img](doc/img): renders 3D.
* **info**: información de terceros.
  * [info/datasheets](info/datasheets): hojas de datos de los componentes relevantes.
  * [info/cad](info/cad): modelo 3D (STEP) y contorno (DXF) de la placa original.
* **pcb**: proyecto KiCad (esquemático, PCB, modelos 3D y bibliotecas propias).
  * [pcb/RTLS_UWB_Click/fab](pcb/RTLS_UWB_Click/fab): archivos de fabricación: gerbers y taladros (`gerbers/` y `RTLS_UWB_Click_gerbers.zip`) y posición de componentes (`RTLS_UWB_Click-pos.csv`).
  * [pcb/RTLS_UWB_Click/bom](pcb/RTLS_UWB_Click/bom): BOM interactiva (`ibom.html`).
