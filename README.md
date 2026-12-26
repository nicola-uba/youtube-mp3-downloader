# YouTube MP3 Downloader

Una piccola applicazione desktop in Python che scarica l'audio di un video di YouTube e lo salva in **MP3 a 192 kbps**. Si incolla l'indirizzo, si sceglie la cartella e si preme un pulsante.

![La finestra del programma, con il campo per l'URL e i pulsanti Scarica e Scegli Cartella](assets/finestra.png)

## Che cosa serve

- **Python 3.11 o più recente**
- **FFmpeg**, che converte l'audio in MP3
- **Tkinter**, che disegna la finestra: su Windows è di solito incluso in Python

| Sistema | Comando |
|---|---|
| Windows | `winget install Gyan.FFmpeg` |
| macOS, con [Homebrew](https://brew.sh) | `brew install ffmpeg python-tk` |
| Ubuntu e Debian | `sudo apt install ffmpeg python3-tk python3-venv` |

Su Windows Python si scarica da [python.org](https://www.python.org/downloads/). Dopo aver installato FFmpeg chiudete e riaprite il terminale, poi controllate con `ffmpeg -version`.

## Installazione

**1. Scaricate il progetto:**

```bash
git clone https://github.com/nicola-uba/youtube-mp3-downloader.git
cd youtube-mp3-downloader
```

Senza Git potete usare **Code → Download ZIP** in questa pagina.

**2. Create un ambiente virtuale**, che tiene le librerie separate dal resto del sistema, e **installate le librerie**.

Su macOS e Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Su Windows, in PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
```

## Avvio

Su macOS e Linux, con l'ambiente virtuale attivo:

```bash
python mp3-downloader.py
```

Su Windows:

```powershell
$env:Path = "$PWD\.venv\Scripts;$env:Path"
python mp3-downloader.py
```

La prima riga permette al programma di trovare Deno, installato insieme alle librerie.

## Come si usa

1. Incollate l'indirizzo del video nel campo **Inserire URL**.
2. Premete **Scegli Cartella** e indicate dove salvare il file.
3. Premete **SCARICA** e aspettate il messaggio `Download di ... completato`.

Durante il download la finestra non risponde: è normale, l'avanzamento si vede nel terminale. Si scarica un video per volta. Usate l'indirizzo del singolo video, senza la parte `&list=` delle playlist.

## Se qualcosa non va

Il programma mostra solo `Download fallito`: il motivo è scritto nel terminale.

| Problema | Soluzione |
|---|---|
| `No module named 'customtkinter'` | attivate l'ambiente virtuale e reinstallate le librerie |
| `No module named 'tkinter'` | installate Tkinter con il comando della tabella iniziale |
| `ffprobe and ffmpeg not found` | installate FFmpeg e riaprite il terminale |
| `No supported JavaScript runtime` | avviate il programma dall'ambiente virtuale, come indicato sopra |
| Prima funzionava, ora no | YouTube cambia spesso: `python -m pip install -U -r requirements.txt` |

## Com'è fatto

Tutto il codice è in [`mp3-downloader.py`](mp3-downloader.py).

| Componente | A che cosa serve |
|---|---|
| [CustomTkinter](https://github.com/TomSchimansky/CustomTkinter) | finestra, pulsanti e tema scuro |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | trova e scarica l'audio |
| [Deno](https://deno.com) | esegue il codice JavaScript richiesto da YouTube |
| [FFmpeg](https://ffmpeg.org) | converte in MP3 |

## Uso responsabile

Scaricate solo contenuti vostri, con licenza libera o per cui avete il permesso. Rispettate il diritto d'autore e i termini di servizio di YouTube. Il progetto ha scopo didattico e non è collegato a YouTube.
