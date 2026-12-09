# Miss B – Meal Suggesting Super Bot

Projekt Grupy 6 z przedmiotu Technologie Mowy. Planowany VoiceBot zapyta po polsku o składniki w lodówce, uwzględni podstawowe zapasy i zaproponuje do trzech potraw z lokalnej bazy. Zakres MVP i plan prac opisuje [Raport 1](Raport.ipynb).

## Środowisko

Projekt używa Pythona 3.14 i wspólnego pliku `requirements.txt`. Każdy tworzy własne `.venv` w katalogu repozytorium.

### Windows x64 (PowerShell)

Zainstaluj [Python 3.14 dla Windows](https://www.python.org/downloads/windows/) i wykonaj:

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt

.\.venv\Scripts\python.exe -c "from faster_whisper.utils import download_model; download_model('base', output_dir='.models/whisper-base')"
.\.venv\Scripts\python.exe -m piper_tts.download_voices --data-dir .models/piper pl_PL-gosia-medium
```

### macOS i Linux

```bash
python3.14 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt

.venv/bin/python -c "from faster_whisper.utils import download_model; download_model('base', output_dir='.models/whisper-base')"
.venv/bin/python -m piper_tts.download_voices --data-dir .models/piper pl_PL-gosia-medium
```

## <span style="color:red">Czyszczenie notatników przed commitem</span>

Po sklonowaniu repozytorium i utworzeniu środowsika `.venv` skonfiguruj filtr Git w katalogu głównym. Przy `git add` filtr usuwa z zapisywanej wersji notatnika metadane.

### Windows (PowerShell)

```powershell
.\.venv\Scripts\python.exe -m pip install nbstripout
git config --local filter.nbstripout.clean '.venv/Scripts/python.exe -m nbstripout --keep-id --extra-keys "metadata.kernelspec metadata.language_info.version"'
git config --local filter.nbstripout.smudge cat
git config --local filter.nbstripout.required true
```

### macOS i Linux

```bash
.venv/bin/python -m pip install nbstripout
git config --local filter.nbstripout.clean '.venv/bin/python -m nbstripout --keep-id --extra-keys "metadata.kernelspec metadata.language_info.version"'
git config --local filter.nbstripout.smudge cat
git config --local filter.nbstripout.required true
```


## Dodawanie przepisów

Dopisz swój przepis jako kolejny obiekt na końcu listy w [data/recipes.json](data/recipes.json). Oddziel wpisy przecinkiem. Baza na MVP ma zawierać łącznie 10–15 przepisów.

- `name` to unikalna nazwa potrawy po polsku.
- `ingredients` to lista wymaganych składników. Używaj małych liter i jednej podstawowej nazwy dla każdego produktu, np. „jajko”, „ser żółty”, „pomidor”. Uwzględnij też sól, pieprz i olej, jeśli przepis ich wymaga. Wyszukiwarka doliczy je do składników dostępnych w domu.
- `url` to bezpośredni adres HTTPS do konkretnego przepisu. Wpisz `null`, jeśli linku jeszcze nie ma. Przed dodaniem linku sprawdź, czy składniki pasują do tej wersji dania.

W liście składników wpisuj same nazwy produktów. Po potwierdzeniu listy bot zaproponuje do trzech potraw i wskaże brakujące składniki. Jeśli użytkownik potwierdzi, że ma któryś z nich, bot ponownie przeliczy dopasowanie. Link może pojawić się obok propozycji.
