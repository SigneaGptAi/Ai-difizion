# Struttura progetto consigliata (Flutter)

```
techmobile_learn/
├── android/
├── ios/
├── lib/
│   ├── main.dart
│   ├── app.dart
│   ├── core/
│   │   ├── constants/
│   │   ├── theme/
│   │   ├── utils/
│   │   └── services/          # local storage, progressi
│   ├── features/
│   │   ├── onboarding/
│   │   ├── home/
│   │   ├── learning_paths/
│   │   ├── lessons/
│   │   ├── quiz/
│   │   ├── progress/
│   │   └── settings/
│   ├── models/
│   ├── widgets/               # componenti riutilizzabili
│   └── routes/
├── assets/
│   ├── images/
│   ├── icons/
│   └── fonts/
├── test/
├── pubspec.yaml
└── README.md
```

## Pacchetti Flutter consigliati
- `provider` o `riverpod` → gestione stato
- `shared_preferences` o `hive` → salvataggio locale progressi
- `go_router` → navigazione
- `flutter_markdown` → lezioni in formato Markdown
- `percent_indicator` → barre di progresso
- `google_fonts` → tipografia moderna

## Note tecniche
- Tutto il contenuto delle lezioni può essere caricato da file JSON o Markdown locali all’inizio.
- Backend non obbligatorio per la prima versione (MVP offline-first).
- Quando si aggiunge un account: Firebase Auth + Firestore (solo progressi privati).
