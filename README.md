# AI Headshots (Python/Flask)

Kleine Flask-Web-App, die aus einem normalen Foto ein **professionelles Business-Porträt** für LinkedIn erzeugt. Das Bildmodell läuft über die Replicate-API. Das ist mein erster Prototyp zu diesem Thema. Die weiterentwickelte Next.js-Version ist [JobShot](https://github.com/AliMounir/jobshot---ai-resume-headshot-generator).

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Replicate](https://img.shields.io/badge/Replicate-000000?style=flat-square&logo=replicate&logoColor=white)

## Funktionen

- Foto hochladen (PNG/JPG), sichere Dateinamen
- KI-Transformation zum Business-Porträt
- Vorher/Nachher-Ansicht und Download

## Lokal starten

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
echo "REPLICATE_API_TOKEN=..." > .env   # .env steht in .gitignore, nie committen
flask --app app run
```

Hochgeladene Fotos landen lokal in `static/uploads/` und gehören nicht ins Repository.
