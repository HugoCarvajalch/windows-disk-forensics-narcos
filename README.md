# Análisis forense de un disco Windows: caso 2019 Narcos

Investigación del ordenador de un sospechoso en un caso **ficticio** de tráfico de drogas. El objetivo es saber qué hizo el usuario, qué herramientas usó para ocultar información y qué se puede demostrar con el disco.

La imagen es pública y pertenece a [Digital Corpora](https://digitalcorpora.org/corpora/scenarios/2019-narcos), que la ofrece para formación. Los nombres, correos y hechos son inventados.

## Resultado en breve

- El usuario **Steve** buscó información sobre drogas, rutas de droga en Wellington y blanqueo de dinero.
- Usaba **ProtonMail** y **Discord**, y descargó **TrueCrypt** (cifrado) e **Image Steganography** (ocultar datos en imágenes).
- Guardó una captura de vuelos Brisbane–Wellington y un mapa de la biblioteca de Eastbourne llamado `dropoff.jpg`.
- En la papelera había imágenes relacionadas con droga, dinero y una banda.

El detalle está en el [informe](docs/report.md).

## Herramientas

| Herramienta | Uso |
|---|---|
| Autopsy 4.20.0 | Análisis de la imagen y del historial web |
| HashMyFiles | Hashes de la imagen |
| MFTDump | Exportar la tabla `$MFT` a CSV |

## Evidencias

El repositorio incluye el análisis y algunas capturas, pero **no** los archivos del disco. El registro contiene hashes de contraseñas, y el listado de correos incluye direcciones de personas reales que aparecen en programas y páginas web. Para repetir el análisis, descarga la imagen original desde Digital Corpora.

## Origen

- **Análisis original:** diciembre de 2024, en el HND en Ciberseguridad.
- **Revisión:** diciembre de 2026. Se corrigieron varias conclusiones que las pruebas no demostraban. Están en el informe.
