## Protokoll Weekly 1.11.22

### Status Quo

- Masterprojekt berichtet was so passiert ist
    - SetUp fertig
    - lesen bzgl. IO → Aufstellung von Pro/Kontra als nächstes Todo
    - erstes Microbenchmark Gerüst erstellt

### Nächste Woche

- Betreuer:
    - Zielvorgabe: Fokus auf MMAP
        - andere File IO Konzepte “Warm-Up”
    - **Nächste Woche Montag** Diskussion über File IO Konzepte / Microbenchmarks
    - Zusatzaufgabe:
        - 2 Personen sollen sich tiefer mit mmap beschäftigen
        - 2 Personen → “mmap not recommended” Paper
        - Advanced Programming Buch reicht als Resource aus
        - 2 Vorträge a 10 Minuten nächste Woche
    - Ziel: Nächste Woche Benchmark der Ansätze aus Kapitel 3
        - Danach Ziel → Alternativen zu mmap aufzeigen

### Weitere Fragen/Diskussionen

- Diskussion/Fragen über konkrete Themen:
- Microbenchmarking
    - Ziel: Beispiele in Kapitel 3 anschauen
        - Latenzzeiten messen etc. → Vorteile/Nachteile von Methoden herausstellen
    - Am besten GB schreiben, damit man Leseeffekte sieht
    - Cache: Riesenproblem
        - Zwei Caches, die für uns relevant sind:
            - CPU Cache
            - File IO Cache
        - Wie kann man damit umgehen:
            - OpLinux Command aufrufen aus benchmark heraus, FileCache leeren
            - Datei im Setup kopieren, TearDown löschen ← evtl. langsam
    - Dimensionen:
        - verschieden große Mengen von Bytes lesen und schreiben, verschiedene Buffergrößen
        - Fokus auf Konsistenz → verzögertes Schreiben → sicher stellung das es auf Disk ist
            - sync?
            - Welche Flags könnte man an welche Funktionen setzen, um Konsistenz zu wahren? Schreibmethoden in DB-Kontext bringen. Segment ist gefüllt → muss auf Festplatte.
        - Mehrere Threads
    - Generell:
        - Posix basierte File I/O→ läuft unter Mac
        - ofstream → standard (wrappt tendenziell auch nur posix calls)
    - Buffer wird Rolle spielen!
        - Ansätze mit Fokus auf Buffer anschauen
        - Wie kann man read aus Disk in Datenstrukturen im Hauptspeicher verbringen
- io_uring → Limitierung auf Linux?
    - Potentiell als Weiche für Mac implementiert
    - Benchmark muss nicht auf Mac laufen können
- Das Betriebssystem garantiert einem nichts → Wenn man Garantieren haben möchte muss man syncen.
    - stdlib synct nach Ende von File schreiben
    - oder nach Row
    - Segmente → Granularität
- Constraint für alles was wir mit auf Disk speichern machen: Persistenz ist Key, Buffer und das dem OS überlassen ist keine Alternative für uns.
- Was wollen wir persistieren? (Welches Level an Abstraktion Segments/Chunks etc.?)
    - Am Ende: Möglichst viel von hyrise auf Disk. Nicht auf Tabellen beschränkt. (Also alles.)