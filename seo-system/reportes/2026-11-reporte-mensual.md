# Reporte Mensual SEO — Prunavita.cl

**Período:** Noviembre 2026 (Mes 6 del plan, último) · **1 al 30**, contra octubre completo (1 al 31)
**Elaborado por:** Yoryet Danoun · Pulsando Tech
**Para:** Felipe Catalán / equipo Prunavita
**Fecha del documento:** 18/12/2026
**Documento cliente:** `INF-PRU-SEO-2026-06` → `INFORME_MENSUAL_SEO_PRUNAVITA_NOVIEMBRE2026.html`
y su PDF `Informe Mensual SEO — Noviembre 2026 _ Prunavita.pdf` (8 páginas A4)
**Fuentes:** GSC (`sc-domain:prunavita.cl`) + GA4 (`properties/541942768`)
**Reproducible con:** `python scripts/medicion_mensual.py --mes 2026-11`

---

## Indicadores (mes completo vs mes completo)

| Indicador | Octubre | Noviembre |
|---|---:|---:|
| Clics | 63 | 74 |
| Impresiones | 1.074 | 1.875 |
| CTR | 5,87% | 3,95% |
| Posición media | 7,4 | 7,5 |
| Clics a interiores (sin variantes de URL) | 48 | **46** |
| Páginas con impresiones (sin variantes) | 21 | 24 |
| Consultas reveladas | 25 | **41** |
| Sesiones (GA4) | 189 | 268 |
| `contacto_iniciado` (eventos) | 8 | 10 |
| `contacto_iniciado` (usuarios) | 6 | 7 |
| `ficha_download` (eventos / usuarios) | 15 / 5 | 10 / 8 |

El informe de octubre cubría del 1 al 30 (61 clics, 46 interiores). Aquí octubre va completo.

## Lecturas que no salen directo del script

- **CTR:** la noticia del RSA tuvo 627 impresiones y 1 clic. Sin ella, el CTR de noviembre es 5,8%
  (73 / 1.248).
- **Sesiones:** Direct pasó de 45 a 124. EE.UU. 22→43, China 7→17, Singapur 0→12, sin eventos
  asociados: probable tráfico automatizado. Google como fuente: 73→100. No vender el +42% como logro.
- **Interiores planos:** el alza de clics vino de la portada (16→28) y cerezas (15→23). Ciruelas 10→4.
- **Contactos:** 8 filas fecha/página/canal, 7 usuarios. GA4 no separa WhatsApp de correo: el
  parámetro del botón no está registrado como dimensión personalizada. Pendiente.
- **Diciembre al 17:** 6 `contacto_iniciado` de 5 usuarios, todos Organic Search.

## Noticias de noviembre (publicadas por el agente programado)

| Noticia | Fecha | Indexada | Resultado |
|---|---|---|---|
| Cereza sulfitada | 10-nov | Sí (rastreo 16-nov) | nov: 76 impr, pos 3,7 · dic 1–16: 106 impr, 3 clics; `cereza sulfitada` pos 2,2 |
| Calibre de ciruela | 24-nov | Sí (rastreo 14-dic) | nov: 7 impr · dic 1–16: 64 impr, 1 clic, pos 3,0 |

El agente no tuvo WebFetch (red cerrada) y redactó desde las síntesis de WebSearch. Quedó dicho en
sus commits. Las fuentes no se releyeron completas después.

## Inspección de URL del 18-dic (25 direcciones del sitemap)

24 «Enviada e indexada». La única fuera: `2026-07-ciruela-deshidratada-chile-certificacion-sustentable-apl`
→ «Descubierta: actualmente sin indexar», nunca rastreada pese a tener 3 enlaces internos.

## Hitos del plan de 6 meses al cierre

| Hito | Estado |
|---|---|
| Doblar clics a interiores (11 → 22) | Superado: 46 |
| 40–60 consultas reveladas | Alcanzado en noviembre: 41 |
| 5 keywords comerciales a 15–25 | No. La mejor, `certificación brc chile`, pos 49 |
| Primera comercial en página 1 | No con las del plan. Sí con producto: `cereza sulfitada` 2,2 · `cereza deshidratada` 4,5 · `cereza congelada` 5,9 |

No se hizo en los seis meses: página pilar de exportación, directorios (ProChile), Baidu.

## Cobro (verificado en el correo el 18-dic)

- Octubre: pagado. Transferencia CAMIGO $150.007 el 4-nov, glosa «Pago boleta 24».
- Noviembre: boleta emitida el 2-dic; transferencia CAMIGO el 9-dic, glosa «Pago boleta 30
  Mantenimiento». El monto no se leyó en el comprobante, solo el asunto.
- El informe de octubre se envió el 2-nov. No hay respuesta de Prunavita en ese hilo con los contactos reales.

## Hecho el 18-dic junto con este informe

- Noticia 1 de diciembre: `2026-12-cereza-2026-27-recorte-estimacion-cereza-procesada`.
- Aviso de actualización en la noticia de temporada de septiembre (citaba 132 millones de cajas).
- `BreadcrumbList` en las cuatro noticias que no lo tenían (sep cereza, oct programa, las dos de nov).
- Nota APL: title 76→59 caracteres, description 239→148, enlace nuevo desde la nota de calibre.
- RSA: title → «RSA 2026 actualizado: qué cambió y desde cuándo rige». Medir en enero.

## Pendiente

- Pedir indexación a mano en GSC: noticia del 18-dic y nota APL.
- Segunda noticia de diciembre: ver `seo-system/noticias/BRIEF_2026-12.md`.
- Dimensión personalizada en GA4 para el botón de contacto.
- El `\n` literal en el CSS crítico de 17 páginas anula la regla `img{}` de ese bloque. Sin efecto
  visible porque `styles.css` la repite. Corregido solo en la plantilla y en las páginas tocadas hoy,
  para no mover el `lastmod` de todo el sitio por un cambio que Google no ve.
