# Utility Center 3.4.1

- Fix: **Доступ к клинике** no longer gets stuck on «Другой host-маршрут к клинике; не перезаписываю» while the Chuwi exit node is on. macOS creates a temporary (cloned) route to the clinic through the Tailscale tunnel; the helper now replaces that temporary entry with the route through the home router. Real routes configured by someone else are still left alone.
- To pick up the fix, press «Обновить автозапуск» once after updating (the background helper is a copy of the app).
- Fix: the background clinic helper (a copy of the app outside its bundle) crashed at launch since 3.2 because it could not find Sparkle.framework. Sparkle is now weak-linked, and the build checks that a lone copy of the executable starts.
- Signing key rotated (old private key was lost). 3.4.0 and older cannot verify this feed: install 3.4.1 manually once from the ZIP; later updates arrive normally.
