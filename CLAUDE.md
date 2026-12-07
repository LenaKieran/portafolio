# Portafolio de Luisen Moro

Sitio estático de una sola página: `index.html` (HTML + CSS + JS en línea, sin build ni dependencias). Se despliega en Vercel desde GitHub; cada push a `main` publica.

## Reglas
- Contenido del sitio en inglés; conversación con la dueña en español.
- Estilo: minimalista premium tipo Apple. Blanco/negro, un solo acento dorado (`--gold`), Inter, mucho aire. No agregar colores nuevos ni emojis.
- Debe funcionar en modo claro y oscuro (`light-dark()` en `:root`) y en móvil (≥360px sin scroll horizontal).
- Respetar `prefers-reduced-motion`.
- No publicar nombres de clientes (p. ej. usar "key enterprise account"). No inventar métricas: todo número debe venir del CV.
- Datos de contenido viven en arrays dentro del `<script>` (range, sys, climb, kit): editar ahí.
- Supabase solo si se agrega algo que guarde datos (p. ej. formulario de contacto). Las llaves van en variables de entorno de Vercel, nunca en el repo. Usar solo la anon key en el navegador, con RLS que permita únicamente `insert`.

## Probar localmente
`npx serve .` o abrir `index.html` en el navegador.
