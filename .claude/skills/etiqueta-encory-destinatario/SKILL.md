---
name: etiqueta-encory-destinatario
description: Generador de etiquetas de palé ENCORY de Lizarte (Bestellnummer, Gewicht brutto, Absender/Empfänger, Tellennummer 1-3 y Stück con códigos de barras Code128). Úsala cuando el usuario pida una etiqueta Encory, cambiar el destinatario / la dirección de una etiqueta Encory (p. ej. a SUNGWOO HITECH GMBH en Wörth an der Isar), añadir una referencia o un destinatario nuevo al generador, o generar la etiqueta PNG de un palé para Encory.
---

# Etiquetas ENCORY (generador)

El generador es `assets/generador_etiquetas_encory.html` (React + JsBarcode +
html2canvas desde jsdelivr). Se abre en el navegador, se rellena y el botón
"Descargar Etiqueta" baja un PNG a 3x.

## Campos

- Referencia Encory 1/2/3: desplegable con la tabla `csvData`
  (Lizarte ref; Encory ref; barcode). El código de barras de la referencia es
  la columna `barcode`, no la referencia Encory.
- Destinatario: desplegable `DESTINATARIOS` + caja de texto editable
  (una línea por renglón). Elegir "Otro" o escribir en la caja para una
  dirección libre.
- Order Number: el código de barras se genera sin guiones.
- Gross Weight (kg) y Cantidad 1/2/3 (Stück, cada una con su código).

## Destinatarios guardados

| Clave | Dirección |
|---|---|
| ENCORY | ENCORY GMBH · LILIENTHALSTRASSE, 9 · 41515 GREVENBROICH · ALEMANIA |
| SUNGWOO | SUNGWOO HITECH GMBH · SIEMENSTRASSE, 2A · 84109 WÖRTH AN DER ISAR · ALEMANIA |

## Tareas habituales

1. **Cambiar el destinatario**: no editar la imagen; abrir el generador,
   elegir el destinatario y descargar. Si el usuario solo manda una imagen de
   etiqueta, leer de ella pedido, peso, referencias y cantidades y rehacerla
   con el generador.
2. **Añadir un destinatario fijo**: añadir una línea en `DESTINATARIOS`
   (`'CLAVE': ['NOMBRE', 'CALLE', 'CP CIUDAD', 'PAÍS']`) y una fila en la
   tabla de arriba.
3. **Añadir una referencia**: añadir una línea `Lizarte;Encory;barcode` en
   `csvData`.
4. Para generar el PNG sin navegador del usuario, abrir el HTML con
   Playwright (si jsdelivr está bloqueado, servir las librerías desde npm con
   `page.route`) y capturar `.label-preview` a `deviceScaleFactor: 3`.

`assets/ejemplo_encory.webp` es una etiqueta real de referencia (destino
Encory Grevenbroich).
