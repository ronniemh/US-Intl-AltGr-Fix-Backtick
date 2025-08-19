# Keyboard Configs: US-Intl AltGr + Fix Backtick

Este repo incluye configuraciones para:

- **AltGr (Option derecha) + vocal/n → acentos en español.**
- **Fix de la tecla ` y ~ en teclados MX Keys (que normalmente mandan §/±).**

## Instalación

1. Copia los archivos `.json` dentro de:
`~/.config/karabiner/assets/complex_modifications/`
2. Abre **Karabiner-Elements** → pestaña **Complex Modifications** →  
pulsa **Add rule** y activa las reglas de este repo.

3. Listo 🎉. Ya puedes usar:
- `AltGr + a/e/i/o/u/n` → á, é, í, ó, ú, ñ  
- `AltGr + Shift + vocal/n` → Á, É, Í, Ó, Ú, Ñ  
- Tecla §/± de tu MX Keys ahora escribe \` y con Shift ~

## Notas

- Probado en macOS Sonoma (M1/M2/M3/M4).  
- Funciona también en Intel (puede requerir reinicio completo).  
- Solo afecta al dispositivo MX Keys (Vendor ID `1133`, Product ID `45915`).  

---

✍️ Config hecho para evitar teclas muertas (`~ ´ ¨) en layouts internacionales de macOS.