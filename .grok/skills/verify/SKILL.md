---
name: verify
description: Verifica un cambio en el dashboard de La Cámara antes de decir "listo". Úsalo antes de cada commit o PR que cambie código o comportamiento. No hace falta para cambios solo de docs.
---

# verify — el dashboard de La Cámara

1. **Constrúyelo.**
   - `npm test`
   - `npm run build`
   - `npm run dev` y revisar la vista cambiada.
2. **Córrelo e intenta romperlo.** Úsalo como lo usaría la persona que lo usa: datos vacíos, enormes o raros, repetir la misma acción dos veces, sin red o sin datos. Si es visual, mira el resultado (captura o cuadro) antes y después.
3. **Di qué corriste y qué salió.** En el PR: cada comando con su resultado, lo que no pudiste probar y cualquier fallo que ya existía antes.
