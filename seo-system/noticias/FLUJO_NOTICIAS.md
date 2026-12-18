# Flujo Editorial de Noticias — Prunavita.cl

> **DIRECTRIZ DEL CLIENTE (jun 2026):** TODAS las noticias deben ser **investigadas** —buscadas en
> internet, leídas en profundidad, redactadas de forma original por la IA y **vinculadas a lo que es
> Prunavita** (sus servicios y producto). Aunque exista material propio del cliente, debe enriquecerse
> con investigación, datos de fuentes reales y enlaces internos a las páginas de servicio.

Ritmo mensual fijo: **2 noticias investigadas al mes** como mínimo (1 cada 15 días). Si el cliente
aporta material propio, se transforma en una noticia investigada (se contrasta y complementa con
fuentes reales). Todas se publican en `/noticias/` usando `plantilla-noticia.html`.

---

## A) Noticias propias (2/mes — material del cliente)

**Calendario sugerido:** semanas 1 y 3 de cada mes.

1. **Recepción:** el cliente entrega texto bruto, fotos y/o contexto (visita, embarque, feria,
   nuevo cliente, certificación, hito).
2. **Transformación SEO (IA):**
   - Definir keyword objetivo de la nota (ver `KEYWORDS.md`, long-tail).
   - Redactar título periodístico + title SEO ≤ 60 caracteres.
   - Estructura: lead (qué/quién/cuándo) → desarrollo con H2 → cierre con CTA.
   - Mínimo 300 palabras, 2 enlaces internos a páginas de servicio.
3. **Publicación:** duplicar plantilla → completar → quitar `noindex` → tarjeta en
   `/noticias/index.html` → URL en `sitemap.xml` → solicitar indexación en GSC.
4. **Registro:** anotar en la memoria semanal (`memoria/`).

## B) Noticias investigadas (1 cada 15 días — quincenas 2 y 4)

**Flujo obligatorio para la IA (en este orden):**

1. **Buscar fuentes reales en internet** (WebSearch) sobre la temática experta del cliente:
   - mercado mundial/chino de ciruelas deshidratadas y fruta deshidratada
   - exportaciones agroindustriales chilenas (cifras ODEPA, ProChile, Aduanas)
   - normativa de inocuidad y requisitos de mercados (GACC, UE, FDA)
   - tecnología y maquinaria de procesamiento
2. **Leer el contenido completo** de 1–3 fuentes (WebFetch), no solo titulares.
3. **Extraer ideas y datos relevantes:** cifras, fechas, actores, tendencia. No inventar datos.
4. **Redactar noticia ORIGINAL** con enfoque experto:
   - No traducir ni parafrasear de cerca: sintetizar con ángulo propio para el lector B2B.
   - Incluir sección final **"La mirada de Prunavita"** con análisis propio del equipo
     y enlace a la página de servicio relacionada.
   - Citar la fuente con enlace (`rel="noopener nofollow"`).
5. **Optimizar para SEO:** keyword long-tail en title, H1, primer párrafo y description.
6. **Conseguir portada única** (ver sección C, obligatorio).
7. **Publicar o dejar lista** (si requiere visto bueno del cliente, dejarla con `noindex`
   y avisar; quitar `noindex` al aprobar).

### Prompt operativo para cada noticia investigada

```
Lee seo-system/PROMPT_MAESTRO.md y la última memoria semanal. Toca noticia investigada
de la quincena. 1) Busca en internet 3 noticias recientes sobre [tema del calendario].
2) Elige la más relevante para compradores/exportadores agroindustriales, lee la fuente
completa y extrae los datos. 3) Redacta una noticia original de 400-600 palabras con la
estructura de /noticias/plantilla-noticia.html, sección "La mirada de Prunavita" y enlace
al servicio relacionado. 4) Consigue una portada NUEVA siguiendo la sección C del flujo
(scripts/portada_noticia.py) — jamás reutilices una foto ya usada. 5) Publícala (quitar
noindex, tarjeta en /noticias/, sitemap.xml). 6) Corre `python scripts/portada_noticia.py
auditar` y confirma que pasa. 7) Registra todo en la memoria semanal.
```

---

## C) Portada de la noticia (obligatorio en TODA noticia)

**Regla dura: cada noticia lleva fotos propias. Ninguna imagen puede aparecer en dos
noticias distintas** — ni como portada de una y foto interior de otra.

Registro y procedimiento completo: **`seo-system/noticias/PORTADAS.md`**.

### Procedimiento

1. **Leer `PORTADAS.md`** para ver qué está ocupado y qué queda libre.
2. **Buscar stock real** — opción por defecto, gratis, licencia comercial libre:
   ```bash
   python scripts/portada_noticia.py buscar "dried fruit processing plant"
   python scripts/portada_noticia.py usar --id <ID> --slug <slug> --nombre <archivo>
   ```
   Descarga ya recortada a 1600x900 y anota la asignación en el registro.
3. **Generar con IA solo como excepción** (mapas, esquemas, gráficos de mercado —
   nada que aparente ser una foto real de planta, fruta o personas):
   ```bash
   python scripts/portada_noticia.py generar --slug <slug> --nombre <archivo> --prompt "..."
   ```
4. **Aplicarla en 4 lugares** de la noticia y el hub:
   - `og:image` (head)
   - `"image"` del JSON-LD
   - `.page-hero-bg` (fondo de cabecera)
   - `<img>` de la tarjeta en `/noticias/index.html`
5. **Escribir el `alt` describiendo lo que la foto muestra de verdad.** Si es un puerto,
   el alt habla de un puerto. Un alt que no corresponde a la imagen es un error de SEO.
6. **Verificar antes de commitear:**
   ```bash
   python scripts/portada_noticia.py auditar
   ```
   Falla con código 1 si detecta una imagen repetida entre noticias.

### Criterio de "distinta"

No basta con que sea otro archivo: **debe verse distinta a simple vista** de las 3 noticias
anteriores. Dos primeros planos de ciruelas oscuras se leen como la misma foto aunque sean
archivos diferentes — fue exactamente el error reportado en agosto 2026. Alterna registros
visuales entre notas: campo/huerto → planta y proceso → puerto y logística → laboratorio →
producto terminado → personas.

---

## D) Control editorial antes de publicar (obligatorio desde diciembre 2026)

El cliente paga por estas noticias. Que una nota posicione no dice que sea correcta: el 18 de
diciembre de 2026 se contrastaron contra sus fuentes las dos notas de noviembre, escritas por el
agente programado sin poder abrir los enlaces, y la de cereza sulfitada —en la posición 2 de
Google— tenía una cifra que la fuente contradecía (48% de azúcar; la patente dice 50–70%), un
«techo general de 3.000 mg/kg» de la UE que no existe, una norma FDA mal citada con un enlace
archivado de 2001 y una cifra detrás de un muro de pago que nadie leyó.

Antes de publicar, cada nota pasa esta lista:

1. **Cada cifra se lee en la fuente, no en el resumen de un buscador.** Si la fuente no abre
   (muro de pago, 403, página vacía), la cifra no se publica.
2. **La cita dice quién afirma el dato.** Si un medio reproduce a un gremio o a una empresa, se
   nombra al gremio o a la empresa («según Chileprunes», «según una presentación de Fruteec»).
3. **Norma vigente, no copia vieja.** Leyes y reglamentos se enlazan en su texto consolidado actual
   (eCFR, EUR-Lex, BCN), y los estudios llevan su año.
4. **Separar dato de inferencia.** Lo que concluye Prunavita va en «La mirada de Prunavita» o se
   marca como lectura propia. El titular no puede afirmar una inferencia.
5. **Buscar el dato que contradice la tesis.** Si existe, va en la nota. La del 18 de diciembre
   afirmaba que menos cereza en fresco deja menos materia prima industrial; sus propias fuentes
   mostraban que en 2025/26 pasó lo contrario.
6. **Leer las noticias anteriores del mismo tema** completas, para no repetir el consejo ni
   contradecirlas. Si una nota vieja queda desmentida, se le pone un aviso de actualización.
7. **Variar el tema.** No más de dos notas seguidas de la misma línea de producto.
8. **Una nota corregida lo dice** al pie, con la fecha, y actualiza `dateModified`.

Las notas del **agente programado** quedan como «publicadas sin verificar» hasta que una sesión con
acceso a la web haga los puntos 1 a 3. Eso se anota en el reporte mensual.

## Calendario editorial tipo (cada mes)

| Semana | Contenido | Responsable inicia |
|---|---|---|
| 1 | Noticia propia #1 | Cliente entrega material |
| 2 | Noticia investigada #1 | IA (búsqueda real) |
| 3 | Noticia propia #2 | Cliente entrega material |
| 4 | Noticia investigada #2 | IA (búsqueda real) |

## Temas pre-aprobados para noticias investigadas (rotar)

1. Temporada/precios de la ciruela deshidratada chilena (fuentes: ODEPA, Chileprunes, portales agro).
2. Mercado chino/asiático de frutos secos y fruta deshidratada.
3. Acuerdos comerciales y requisitos de exportación (SAG, GACC, UE).
4. Tendencias de consumo de snacks saludables.
5. Innovación en procesamiento y maquinaria agroindustrial.
6. Logística y fletes marítimos Chile-Asia.

## Convención de nombres de archivo

`/noticias/AAAA-MM-slug-corto.html` — ej.: `2026-07-china-importaciones-ciruela.html`
