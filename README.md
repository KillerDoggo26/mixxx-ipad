# Mixxx para iPad + DDJ-SX2

Compila Mixxx para iPad en GitHub Actions. Experimental: sin probar en hardware.

- **Base:** Blindsmyth/mixxx-for-ios y mixxxdj/vcpkg, en commits fijos. Licencia GPLv2.
- **Mapeo SX2:** hrudham y tildearrow, licencia MIT.
- **Cambios:** interfaz completa en iPad, 4 canales de audio (Main 1-2, audífonos 3-4), mapeo DDJ-SX2.
- **Instalar:** descarga `Mixxx-iPad.ipa` en Releases y ábrelo con SideStore. La firma dura 7 días.
- **Primer arranque:** conecta y enciende la SX2 antes de abrir Mixxx.
- **Si se acaba el tiempo:** vuelve a correr el workflow. Continúa con las librerías ya terminadas.
