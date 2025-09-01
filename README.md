# Majito Vercel Pack (v10 FIX)
Fecha: 2025-09-01

Incluye:
- `index.html` (Versión PLUS con **volumen inicial 10%**, controles de volumen, aniversario 14/04/2025, y **intro tipo máquina** arreglada sin `\n` visibles).
- `vercel.json` (CORS + Accept-Ranges para MP3).
- `photos/LEEME.txt` (pon tus fotos 1.jpg..6.jpg).

Debes agregar:
- `the-first-time.mp3` en la **raíz** (mismo nivel que `index.html`).

Deploy:
1) Sube todo esto + el MP3 a tu repo.
2) En Vercel: New Project → Importa tu repo → sin build, output `.`
3) Prueba: /the-first-time.mp3 y la home.
