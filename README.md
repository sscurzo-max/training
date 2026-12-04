# Bobboi Training

Corsi online per lo staff Bobboi, su https://training.bobboi.com. Ogni corso in una cartella: `wvpp/` (Workplace Violence Prevention) e `handbook/` (Employee Handbook e policy con firma elettronica, dal 04/12/2026). `index.html` è la pagina iniziale con l elenco dei corsi. Il salvataggio va allo script Apps Script "WVPP Training page" (simone@bobboi.com), che scrive nel registro "WVPP Training Records".

Sorgente: `~/Dropbox/SIMONE/BOBBOI DIRECTORS/FUNZIONI/HR/SISTEMA-OPERATIVO/training-e-certificazioni/strumenti/wvpp_webapp/Index.html` (si modifica lì e si ricopia qui).

Corso handbook: sorgente in `.../training-e-certificazioni/strumenti/handbook_webapp/` (si modifica `Index.template.html`, si lancia `python3 build.py` e si copia `Index.html` in `handbook/index.html`). Salva nello stesso script Apps Script (file Handbook.gs), registro "Handbook Training Records".
