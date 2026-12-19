# TRG Productions

Sitio del sello y productora musical TRG (música urbana: trap, reggaetón, RKT, drill, R&B, cumbia). No tiene relación con mortups.

- Sitio estático: todo en `index.html` (CSS y JS adentro), imágenes en `img/`. Sin build ni dependencias.
- Deploy automático: Cloudflare Workers Builds conectado al repo; cada push a `main` corre `npx wrangler deploy` y publica en trg-productions.lautaby12.workers.dev. Lo que no va a la web va en `.assetsignore`.
- Push directo a `main` permitido.
- Textos de la web en voseo rioplatense.
- Verificar: abrir `index.html` en el navegador (o el sitio publicado) y mirarlo en escritorio y celular antes de decir "listo".
- Integrantes: Lautaro Mortarotti (Mrt, Morta), Benjamín Vargas (VCO, vicio), Jeremías Díaz (Jer28, el 28), Bautista Álvarez (Smoke), Ignacio Vílchez (VENE).
