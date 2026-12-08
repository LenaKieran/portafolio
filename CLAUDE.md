# Portafolio de Luisen Moro

Sitio estático de una sola página: `index.html` (HTML + CSS + JS en línea, sin build ni dependencias). Se despliega en Vercel desde GitHub; cada push a `main` publica.

## Reglas
- Contenido del sitio en inglés; conversación con el dueño en español.
- Estilo: minimalista premium tipo Apple, **solo modo oscuro**. Fondo `#0a0a0a`, bandas `#111`, tarjetas `#141414` con borde `#222`, texto `#f5f5f7` y secundario `#8e8e93` (variables en `:root`). Un solo acento dorado (`--gold`), usado con poca frecuencia. Inter, mucho aire. Ninguna sección, tarjeta ni fondo en blanco; no agregar colores nuevos ni emojis.
- Debe funcionar en móvil (≥360px sin scroll horizontal).
- Respetar `prefers-reduced-motion`.
- No publicar nombres de clientes (p. ej. usar "key enterprise account"). No inventar métricas: todo número debe venir del CV.
- Todos los textos viven en el objeto `I18N` al inicio del `<script>`, con una sección por idioma (`en`, `es`, `nl`). Un cambio de texto va en los tres. Herramientas, cargos oficiales y métricas son iguales en todos.
- Luisen usa pronombres he/his: en español y neerlandés, todo lo que habla de él va en masculino (abierto, listo, yo mismo).
- Supabase solo si se agrega algo que guarde datos (p. ej. formulario de contacto). Las llaves van en variables de entorno de Vercel, nunca en el repo. Usar solo la anon key en el navegador, con RLS que permita únicamente `insert`.

## Probar localmente
`npx serve .` o abrir `index.html` en el navegador.
