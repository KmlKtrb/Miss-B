# Miss B – Meal Suggesting Super Bot

Projekt Grupy 6 z przedmiotu Technologie Mowy. Planowany VoiceBot zapyta po polsku o składniki w lodówce, uwzględni podstawowe zapasy i zaproponuje do trzech potraw z lokalnej bazy. Zakres MVP i plan prac opisuje [Raport 1](Raport1.ipynb).

## Środowisko

Z katalogu repozytorium, używając Pythona 3.13 na macOS lub Linuksie:

```bash
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -c "from faster_whisper import WhisperModel; from piper_tts import PiperVoice"
```

Jeśli `.venv` już istnieje, wystarczy je aktywować i zainstalować zależności.

[faster-whisper](https://github.com/SYSTRAN/faster-whisper) posłuży do transkrypcji polskiej mowy modelem `base`, a [Piper](https://github.com/OHF-Voice/piper1-gpl) do syntezy odpowiedzi. Modele pobiera się jednorazowo. Pełny dialog głosowy i wyszukiwarka przepisów są na etapie planowania.
