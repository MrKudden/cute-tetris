Cute Tetris (PWA)
Filer i paketet:
- index.html (spelet / UI)
- manifest.json (PWA metadata)
- service-worker.js (offline caching)
- icon-192.png, icon-512.png (ikoner)

iPhone installation (Safari):
1. Kopiera alla filer till din webbserver (eller öppna index.html via en lokal server).
2. Öppna spelet i Safari på iPhone.
3. Tryck på Dela-knappen (fyrkant med pil upp).
4. Välj "Lägg till på hemskärmen".
5. Ikonen kommer att lägga sig på hemskärmen och spelet körs som en PWA (offline via service worker).

Notera:
- iOS begränsar service worker-cache utrymme och bakgrundsprocesser; för bästa offline-upplevelse, hosta filerna på din webbserver (HTTPS rekommenderas).
- Om du vill att jag ska justera ikon, färger, eller paketera som zip med komplett playable single-file (även externa assets), säg till.
