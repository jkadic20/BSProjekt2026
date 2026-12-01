# BSProjekt2026
Detekcija sintetičkih otisaka prstiju

# Kreiranje virtualnog environementa

Windows
`python -m venv .venv`

Linux/macOS
`python3.10 -m venv .venv`

# Pokretanje environementa

Ako se projekt pokreće u Visual Studio Code-u potrebno je preuzeti 2 ekstenzije: Python i Jupyter

Za PowerShell
`.venv\Scripts\Activate.ps1`

Za CMD
`.\.venv\Scripts\activate.bat`

Za Git Bash
`source .venv/Scripts/activate`

Linux/macOS
`source .venv/bin/activate`

# Preuzimanje biblioteka

Windows
`.\.venv\Scripts\python.exe -m pip install -r requirements.txt`

Linux/macOS
`python -m pip install -r requirements.txt`

# Priprema skupova podataka

Skupovi se moraju preuzeti s link-ova navedenih u source.txt datotekama (u Data/ folderu). Svaki dataset se sprema u Data/ folder unutar podfoldera kojega se nalazi njegov Source.txt.

# Pokretanje projekta

Potrebno je otvoriti main.ipynb i odabrati kernel .venv te odabrati Run All.
Rezultati se spremaju u folderu Results/. Prefiks expanded_ se odnosi na drugi LBP model, resnet18_ na CNN. 

Grafovi se automatski spremaju kao PNG datoteke u `Results/graphs/`. Nazivi navode eksperiment, test ili primjer te vrstu prikaza.
