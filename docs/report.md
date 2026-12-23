# Informe del análisis

## 1. Caso

Según el escenario, dos pasajeros, John Fredricksen y Jane Esteban, son interceptados en Wellington al llegar desde Brisbane con un kilo de metanfetamina. Este informe analiza solo la imagen `Narcos-1.001`, el equipo de Steve.

La detención, la droga y los pasajeros son **antecedentes del caso**, no hallazgos de este disco.

## 2. Método

1. Cálculo de los hashes de la imagen antes del análisis.
2. Apertura en Autopsy y revisión de los volúmenes. El volumen 7 contiene Windows.
3. Conversión de la tabla `$MFT` a CSV.
4. Exportación de artefactos: registro, Amcache, SRUDB, Prefetch, eventos y accesos recientes.
5. Revisión de las carpetas del usuario, la papelera, el historial web y las direcciones de correo.

| Algoritmo | Hash de `Narcos-1.001` |
|---|---|
| MD5 | `40fbc216f1c42bc0246a52c9de62cef3` |
| SHA-256 | `f6e02885c1ea25729d2e1f895d8e771d1d62514f4c517337532cf2bc576a203e` |

![Hashes de la imagen](../evidence/01-hashes.png)
![Volúmenes de la imagen en Autopsy](../evidence/02-volumes.png)

## 3. Hallazgos

### Interés por las drogas

El historial contiene búsquedas como «cutting drugs», «drug routes in wellington», «how to launder money», «crystal meth» y «best places to trade drugs».

En la papelera había tres imágenes relacionadas con metanfetamina, dinero y una banda.

### Cifrado y ocultación

![Descargas del usuario](../evidence/03-downloads.png)

- **TrueCrypt 7.1a:** programa para crear volúmenes cifrados.
- **Image Steganography 1.5.2:** programa para ocultar datos dentro de imágenes. También tenía un acceso directo en el escritorio.

Estos programas indican que podía ocultar información, pero no se ha encontrado ningún contenido oculto.

### Comunicación

Steve usaba Discord y la cuenta `crayfish1980@protonmail.com`. No se ha recuperado el contenido de los mensajes, así que no se puede afirmar con quién hablaba.

### Viaje

![Búsqueda de vuelos](../evidence/04-flight-search.png)

`flightbookings.PNG` muestra una **búsqueda** de vuelos para dos adultos: Brisbane–Wellington el 16 de febrero de 2019 y vuelta el 23. A pesar del nombre del archivo, no es una reserva: la página invita a comprar.

### Lugares

- **Biblioteca de Eastbourne:** aparece en el historial web y en el mapa `dropoff.jpg`. Es un posible punto de entrega.
- **`Method run.jpg`:** mapa con un recorrido por la zona de Wellington. Uno de los puntos está marcado como «Home».

![Mapa con el recorrido](../evidence/05-map.png)

## 4. Conclusiones

| Afirmación | Confianza | Motivo |
|---|---|---|
| El usuario buscó información sobre droga y blanqueo | Alta | Muchas búsquedas en el historial |
| Tenía programas de cifrado y esteganografía | Alta | Instaladores en sus descargas |
| Preparaba una entrega en la biblioteca de Eastbourne | Media | Coinciden la búsqueda, el mapa y el nombre del archivo |
| Conocía el viaje de los dos pasajeros | Media | Mismo trayecto y dos adultos, sin nombres |
| Coordinaba la operación con John | Sin confirmar | Faltan los mensajes |

El disco demuestra lo que se hizo con la cuenta de Steve, pero no quién estaba delante del equipo.

## 5. Correcciones respecto al análisis original

| Conclusión original | Revisión |
|---|---|
| Se encontraron 631 cuentas de correo | Son 631 direcciones encontradas como texto. La mayoría pertenece a programas y páginas web |
| `appro@openssl.org` indicaba uso de OpenSSL para cifrar | Es la dirección de un desarrollador incluida en el propio software. No indica nada sobre el usuario |
| El correo de la biblioteca sugería contacto con ella | Coincide con las visitas a la web de las bibliotecas. No prueba un mensaje |
| La captura mostraba los vuelos de los sujetos | Es una búsqueda, no una reserva, y no aparecen nombres |
| El mapa mostraba una ruta de escape | No hay nada que lo confirme. También puede ser un recorrido de entregas |
| Steve envió información a John por Discord | Sin los mensajes, es una hipótesis |

## 6. Siguientes pasos

1. Crear una línea temporal con las horas en UTC.
2. Analizar el registro, Amcache y Prefetch para confirmar qué programas se ejecutaron.
3. Examinar las imágenes del usuario en busca de datos ocultos.
4. Buscar mensajes de Discord en la caché.
5. Comparar los resultados con los equipos de John y Jane.
