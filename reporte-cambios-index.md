# Reporte de cambios y eliminaciones en `index.html`

Rango analizado: `70b70df` (clon original) → `HEAD` (`16d7cce`).
Commits locales incluidos:

```
16d7cce 2026-12-05 intro
6919956 2026-12-02 adoc
3a51b09 2026-11-30 watch?v=
98997a3 2026-11-30 contact
3125f82 2026-11-30 shkreli
2d55673 2026-11-30 martin-shkrelli
```

> Nota: `6919956` ("adoc") no tocó `index.html`; solo modificó archivos de `blog/`.

---

## Lo que NO se eliminó

El bloque de **ACBJJ / Zabit Magomedsharipov** sigue presente en `index.html:1401-1403`
y está **idéntico** desde que se agregó en el commit `0b4b989` ("youtube-invidious").
Nunca fue modificado ni borrado después.

```
index.html:1401  Franco Colapinto is a fraud...
index.html:1402  <p>ACBJJ 21：Zabit Magomedsharipov Full Interview <a href="...f_N8mdUR_Uc">...</a></p>
index.html:1403  Zabit Magomedsharipov talking about how the UFC stopped promoting him: <a href="...f_N8mdUR_Uc">...</a>
```

---

## Eliminaciones reales (diff `70b70df`..`HEAD` de `index.html`)

### 1) Párrafo de introducción (commits `3a51b09` y `16d7cce`)

Texto original (antes):

```html
<p>I was born in Argentina. I studied CS. I once found a SQL Injection vulnerability on the old website. Now I’m studying electricity. This site works best without JavaScript. ...</p>
```

Texto actual (después):

```html
<i>This site works best without JavaScript. ...</i>
```

Se eliminó:

- `I was born in Argentina. I studied CS.`
- `I once found a SQL Injection vulnerability on the old website.`
- `Now I’m studying electricity.`

Además el tag cambió de `<p>` a `<i>` (esto es raro respecto al resto del documento, que usa `<p>`).

### 2) Contacto Tox.Chat (commit `98997a3` "contact")

Se borraron dos bloques que estaban en el archivo:

Bloque de arriba (después de los mirrors):

```html
<a target="_blank" href="https://tox.chat/download.html">Tox.Chat</a>. I use <a target="_blank" href="https://f-droid.org/en/packages/com.zoffcc.applications.trifa">TRIfA Tox Client</a> on my smartphone (add me it's a peer-to-peer P2P network): AAEF4194A3D29CBFD5087B026ABB9D3724D3B5066D39AD26414F1E67708BA7070CF1E980B18F</a><br/>
```

Bloque de la sección "Contacts and social media":

```html
<li>Tox.Chat (add me it's a P2P network): AAEF4194A3D29CBFD5087B026ABB9D3724D3B5066D39AD26414F1E67708BA7070CF1E980B18F</a><br/>
</li>
```

También cambió `Or email me:` → `email me:`.
Se perdió toda referencia a Tox.Chat y al hash P2P.

---

## Cosas raras / inconsistencias comparadas con los otros commits

1. **URL malformada del item de Martin Shkreli.**
   En `2d55673` se agregó con `https://youtube.com/watch?=6ks11dmBG8Q` (falta la `v`).
   Recién se corrigió en `3a51b09` a `https://youtube.com/watch?v=6ks11dmBG8Q`.

2. **El item de Shkreli se agregó, movió y volvió a agregar en commits distintos.**
   `2d55673` lo agrega arriba → `3125f82` lo borra de arriba y lo pone en la sección de finanzas →
   `3a51b09` corrige la URL. Quedó bien, pero el historial es enredado.

3. **La intro perdió datos personales y cambió de `<p>` a `<i>`.**
   Puede ser intencional, pero es el cambio más llamativo del commit `16d7cce`.

4. **Doble línea en blanco extra** después de "Recessions bring the truth to light..."
   (agregado en `16d7cce`), distinto al formato de los demás `<li>`.

5. **El bloque Zabit usa el mismo video dos veces.**
   Tanto "ACBJJ 21: Zabit Full Interview" como "Zabit talking about how the UFC stopped
   promoting him" apuntan al mismo `v=f_N8mdUR_Uc`. No se rompió después: ya estaba así
   en el commit original `0b4b989`. Pero es sospechoso: parecería que falta un segundo
   video distinto para la segunda frase.

6. **`index-simple.html` está sin trackear** y difiere de `index.html` en:
   - No tiene `<link rel="stylesheet" href="style.css">` ni el `<link rel="icon">`.
   - No tiene el bloque `<img src="no_rent_allowed.jpg">` (líneas ~704-709 de `index.html`).

---

## Conclusión

No borraste el bloque de ACBJJ/Zabit por error: sigue intacto.
Las únicas eliminaciones reales en tus commits locales fueron la intro personal y
los contactos de Tox.Chat. Si alguna de esas dos no era intencional, se puede restaurar.
