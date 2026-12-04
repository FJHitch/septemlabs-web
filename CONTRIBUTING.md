# Cómo trabajamos en este repo

Mismo flujo que [Decks](https://github.com/FJHitch/decks/blob/main/CONTRIBUTING.md), en versión ligera porque es una página estática:

- Nada entra en `main` sin PR. Cada PR tiene su preview de Vercel.
- Las tareas se agrupan en entregas: una rama `entrega/<tema>`, un PR, una versión.
- Commits convencionales en español (`feat: …`, `fix: …`, `docs: …`).
- CI: HTML válido, commits, escaneo de secretos y comprobación de que `main` solo cambia por PR.
- Antes de fusionar: CHANGELOG con la versión nueva, revisión de código y visto bueno de Javier con la preview delante. Se fusiona con merge commit.
- La etiqueta `vX.Y.Z` y la Release se crean al fusionar.
