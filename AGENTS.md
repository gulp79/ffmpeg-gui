# AGENTS.md

Guida operativa per agenti AI su **FFmpeg-GUI** (applicazione desktop Python/Tkinter per elaborazione video e immagini animate con FFmpeg).

## Architettura
- `FFmpeg-GUI.py`: GUI Tkinter, stato bottoni, esecuzione processi asincrona (no blocco main thread), log realtime.
- `presets_manager.py`: caricamento/validazione `presets.json` dalla cartella dello script o dell'eseguibile compilato (Nuitka/PyInstaller), con fallback ai default.
- `command_builder.py`: costruzione comandi FFmpeg e nomi file di output.
- `presets.json` / `presets.example.json`: preset esterni configurabili.
- `test_ffmpeg_gui.py`: suite di test `pytest`.

## Comandi Principali
- Test: `pytest -q` (non richiede FFmpeg installato per i test unitari di costruzione comandi).
- Avvio app: `python FFmpeg-GUI.py`

## Convenzioni e Vincoli
- **Lingua**: tutti i messaggi user-facing e i log GUI devono essere in italiano.
- **FFmpeg**: usare liste di argomenti, mai stringhe shell, per evitare problemi di quoting.
- **Modularità**: mantenere separata la logica di config/preset, costruzione comandi e GUI; evitare refactor invasivi.
- **Dipendenze**: non introdurre nuove dipendenze esterne se non strettamente necessario.
- **Compatibilità**: preservare la compatibilità con eseguibili compilati (Nuitka/PyInstaller) e con i preset esistenti (video + WebP/AVIF/GIF animati).
- **Qualità**: lavorare in modo incrementale; verificare ogni modifica eseguendo `pytest`.
