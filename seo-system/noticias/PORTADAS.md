# Registro de portadas — noticias Prunavita.cl

> Mantenido con `scripts/portada_noticia.py`.
> **Regla dura: una imagen no puede aparecer en dos noticias.** Ni como portada de una y
> foto interior de otra. Cada noticia lleva 2 imágenes propias (portada + interior).

Verificación automática antes de publicar:

```bash
python scripts/portada_noticia.py auditar
```

Falla con código de salida 1 si alguna imagen se repite entre noticias.

---

## Asignación vigente

| Noticia (slug) | Portada (hero + og:image + tarjeta) | Foto interior | Fuente |
|---|---|---|---|
| `2026-07-ciruela-deshidratada-chile-certificacion-sustentable-apl` | `huerto-ciruelos.jpg` | `linea-produccion-fruta.jpg` | Pexels #30560206 / #11679691 |
| `2026-07-requisitos-exportar-ciruela-deshidratada-china-gacc` | `export-container.jpg` | `quality-control.jpg` | banco original |
| `2026-07-exportacion-ciruela-deshidratada-mercados-2026` | `dried-fruit-market.jpg` | `global-export.jpg` | banco original |
| `2026-06-exportacion-ciruela-deshidratada-chile-2025` | `puerto-contenedores.jpg` | `ciruelas-arbol.jpg` | Pexels #32399137 / #13144689 |
| `2026-06-prunavita-clientes-vina-santa-rita` | `linkedin-vina-1.jpg` | `linkedin-vina-2.jpg` | fotos propias del cliente |

Hub `/noticias/` (no es noticia): `hero-prunes.jpg` como og:image y fondo de cabecera.

## Imágenes libres (no asignadas a ninguna noticia)

Disponibles para la próxima nota, pero **cada una se puede usar una sola vez**:

| Archivo | Qué muestra |
|---|---|
| `linkedin-vina-3.jpg` | Visita a Viña Santa Rita, tercera toma |
| `machinery.jpg` | Maquinaria agroindustrial |

> Ojo: `hero-prunes.jpg` está tomada por el hub.
> `prunes-close.jpg` ya se usó como foto interior de `2026-11-calibre-ciruela-deshidratada-como-cotizar` (24 de noviembre de 2026).

---

## Imágenes de producto — catálogo de fichas técnicas

Distintas de las portadas de noticias: alimentan las tarjetas de
`fichas-tecnicas.html` (asignadas en `fichas-tecnicas.js`). Aquí **sí** puede
repetirse una imagen entre fichas del mismo producto; la auditoría de portadas
no las revisa.

> **Regla:** la imagen debe corresponder al producto. Hasta el 18 de agosto de 2026
> eran fotos de stock genéricas y equivocadas —zanahorias en "Cereza IQF", un perchero
> de ropa en "Cerezas frescas"—. La fuente preferente es la propia ficha técnica del
> cliente, que suele traer foto del producto.

| Archivo | Qué muestra | Fichas que la usan | Fuente |
|---|---|---|---|
| `cerezas-frescas.jpg` | Cerezas frescas con pedúnculo | Cerezas frescas CAMIGO | Extraída de `cerezas-frescas-camigo.pdf` |
| `cerezas-congeladas.jpg` | Cerezas congeladas escarchadas | Cerezas congeladas CAMIGO | Extraída de `cerezas-congeladas-camigo.pdf` |
| `cerezas-descarozadas-iqf.jpg` | Cereza descarozada a granel en caja | Cereza IQF PrunaVita · Cereza descarozada IQF | Extraída de `cereza-descarozada-iqf.pdf` |
| `cerezas-deshidratadas.jpg` | Cereza deshidratada | Cerezas deshidratadas CAMIGO · Cerezas descarozadas (dried pitted) | Extraída de `cerezas-deshidratadas-camigo.pdf` |
| `cerezas-amarillas-sulfitado.jpg` | Cerezas Rainier amarillas con rubor rojo | Cerezas sulfitadas SO₂ | Pexels #3123909 (Ylanite Koppens) |
| `ciruelas-deshidratadas.jpg` | Primer plano de ciruela deshidratada | Las 4 fichas de ciruela | Recorte de `prunes-close.jpg` del banco |
| `frutillas-iqf.jpg` | Frutilla IQF en bin | Las 2 fichas de frutilla | Extraída de `frutilla-iqf-grado-ab.pdf` |
| `ficha-pulpa-cerezas.jpg` | Encabezado de la ficha | Pulpa de cerezas CAMIGO | Render de `pulpa-cerezas-camigo.pdf` |
| `ficha-pulpa-ciruelas.jpg` | Encabezado de la ficha | Pulpa de ciruelas CAMIGO | Render de `pulpa-ciruelas-camigo.pdf` |

### Pendiente de pedir al cliente

Faltan tres fotos reales de producto. Mientras no lleguen:

- **Cereza sulfitada** → foto de cereza Rainier de banco. Muestra el **tipo de fruta correcto**
  (amarilla o blanca, como declara la ficha), pero es fruta fresca entera, no el producto
  descarozado en salmuera. **Nunca usar una cereza roja aquí:** sería un error de producto.
- **Pulpa de cerezas** y **pulpa de ciruelas** → encabezado de su propia ficha. Un puré en
  tambor no existe en bancos de imágenes y cualquier fruta entera engañaría.

> `prunes-close.jpg` ya se usó como foto interior de la noticia del 24 de noviembre de 2026
> (ver sección "Asignación vigente"). Un recorte suyo también es la imagen de producto de
> ciruela en fichas técnicas: la misma foto queda en dos lugares del sitio, pero la
> auditoría de portadas solo revisa noticias, así que esto no es un error que deba corregir.

---

## Cómo conseguir una portada nueva

**1 — Stock real (opción por defecto).** Fotos reales, licencia comercial libre, sin costo.
Coherente con la directriz del cliente de que el contenido sea real.

```bash
python scripts/portada_noticia.py buscar "dried fruit processing plant"
python scripts/portada_noticia.py usar --id 11679691 \
    --slug 2026-08-mi-noticia --nombre linea-secado \
    --descripcion "Linea de secado de fruta en planta agroindustrial"
```

Requiere `PEXELS_API_KEY` (gratis en <https://www.pexels.com/api/>) en `.env`.
La foto se descarga ya recortada a **1600x900**, el formato de portada del sitio.

**2 — Generación con IA (excepción).** Solo cuando no existe foto real adecuada:
mapas de destinos, esquemas de proceso, gráficos de mercado, conceptos abstractos.

```bash
python scripts/portada_noticia.py generar \
    --slug 2026-08-mi-noticia --nombre mapa-destinos \
    --prompt "Mapa editorial de rutas de exportacion Chile-Asia, estilo plano, tonos verdes"
```

Requiere `OPENAI_API_KEY` en `.env`. Costo aproximado US$0,17 por imagen en calidad alta.

**Nunca generes con IA** fotos que simulen ser reales: planta, fruta, personas, instalaciones.
El cliente exige contenido real y una foto de IA que aparente ser una planta de Prunavita
es exactamente lo que pidió no hacer.

## Criterios de una buena portada

- **Distinta a simple vista** de las 3 noticias anteriores. No basta con que sea otro archivo:
  dos primeros planos de ciruelas oscuras se leen como la misma foto. Alterna registros —
  campo, planta, puerto, laboratorio, producto, personas.
- **Horizontal 16:9**, mínimo 1600x900.
- **Bajo 400 KB.** El recorte de Pexels ya entrega ese rango.
- **Relacionada con el ángulo de la nota**, no solo con el rubro.
- **`alt` que describa lo que la foto muestra de verdad**, con la keyword si calza natural.
  Si la foto es un puerto, el alt habla de un puerto — no de ciruelas.
| `2026-08-reglamento-sanitario-alimentos-chile-exportadores` | `laboratorio-analisis-alimentos.jpg` | Pexels #3735781 | Analisis de laboratorio en control de inocuidad alimentaria |
| `2026-08-reglamento-sanitario-alimentos-chile-exportadores` | `planta-procesamiento-alimentos.jpg` | Pexels #2889193 | Procesamiento de alimentos en planta industrial (foto interior) |
| `2026-08-maquinaria-agroindustrial-usada-que-revisar` | `tecnico-tablero-maquinaria.jpg` | Pexels #35072831 | Tecnico interviniendo tablero de control de maquina industrial |
| `2026-09-vender-maquinaria-agroindustrial-usada-chile` | `planta-industrial-linea-completa.jpg` | Pexels #33369528 | (completar) |
| `2026-09-temporada-cereza-chilena-2026-27` | `cerezas-cosecha-caja.jpg` | Pexels #16235936 | (completar) |
| `2026-09-temporada-cereza-chilena-2026-27` | `linea-seleccion-fruta.jpg` | Pexels #32578355 | (completar) |
| `2026-10-maquinaria-que-se-vende-rapido` | `bodega-equipos-almacenados.jpg` | Pexels #36398150 | Bodega industrial con estanterías metálicas cargadas de equipos embalados y un montacargas circulando entre los pasillos |
| `2026-10-programa-compra-cereza-procesada` | `cierre-acuerdo-comercial.jpg` | Pexels #9870223 | Dos personas estrechándose la mano sobre una mesa de trabajo con documentos, sin rostros visibles |
| `2026-10-programa-compra-cereza-procesada` | `team-business.jpg` (interior) | banco libre (ver sección "Imágenes libres") | Dos ejecutivos estrechándose la mano en una oficina, con notebooks mostrando gráficos sobre el escritorio |
| `2026-11-cereza-sulfitada-que-es-usos-especificacion` | `cerezas-rojas-a-granel.jpg` | Pexels #27644255 | Primer plano de cerezas rojas con pedúnculo, a granel |
| `2026-11-cereza-sulfitada-que-es-usos-especificacion` | `dos-cerezas-fondo-blanco.jpg` | Pexels #109274 | Dos cerezas rojas con pedúnculo sobre fondo blanco |
| `2026-11-calibre-ciruela-deshidratada-como-cotizar` | `ciruelas-partidas-bandeja.jpg` | Pexels #6844493 | Ciruelas frescas partidas por la mitad en una bandeja de cerámica |
| `2026-11-calibre-ciruela-deshidratada-como-cotizar` | `prunes-close.jpg` (interior) | banco libre (ver sección "Imágenes libres") | Primer plano de ciruelas deshidratadas a granel |
| `2026-12-cereza-2026-27-recorte-estimacion-cereza-procesada` | `cerezo-ramas-con-fruta-huerto.jpg` | Pexels #34378759 | Ramas de cerezo cargadas de fruta roja sobre un prado verde, a contraluz |
| `2026-12-cereza-2026-27-recorte-estimacion-cereza-procesada` | `cosecha-cereza-a-mano.jpg` | Pexels #38534532 | Trabajadora cosechando cerezas a mano en un huerto (foto interior) |
