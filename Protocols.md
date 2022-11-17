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


## Protokoll Weekly 7.11.22


- neues Weekly 13:00-14:00 Uhr
- done: Benchmarks für kap 3, MMAP diskussion, pro/con I/O methoden
- sudo fürs cache clearen?
- memcopy nehmen
- Was kommt bei mmap überhaupt raus? Können datei nicht öffnen
- besser barchart statt lineChart
- msync mit mmap aufrufen soll nicht so gut sein
- filedescriptor closen
- lseek bei write mit einbauen

- mmap mal ans limit testen
    - mehrere Threads
        - könnte bei nicht atomaren write kaputt gehen
        - jeder thread muss fixe filedescriptor bekommen
    - beim reden danach noch drüber iterieren
    - wenig read write, eher einmal viel lesen einen chunk
        - mehr fokus auf write benchmark
        - file muss nur einmal geschrieben werden
        - einmal geschrieben, viel lesen
    - segment ist 65k * datatype
        - allgemein kleier 100mB
        - geht aber nicht pro segment je eine datei
        - eher pro chunk eine datei
    
    Todo:
    
    - mmap benchmarks fertig
        - random und sequentiell
            - aus 1 mio einträge 1000 random auslesen
        - threads am spannendsten
    - mmap alternativen suchen (list existiert)
        - kernel anpassen müssen ist nix
        - muss schonmal implementiert sein
        - open source, verwendbar, linux/max, lizenz
        - umap (gute)
            - mmap benchmarks damit erweitern
    - umbra paper lesen
    - viktor leis blog post what every programmer should know about ssds
    - baseline messungen für benchmakrs finden /FIO wurde da im paper benutzt
        - vergleich ssd kapa und tatsächliche nutzung
        - was fio ist
        - schauen, dass wir max performance habe
        - sie ben masterarbeit
    - evaluieren, wie schnell read writes aus dem hauptspeicher sind
        - sequentiel und zufällige zugriffe messen
        - vector copy für write
        - vector summe bilden für read
        - dabei die summe prüfen

## Protokoll Weekly 14.11.22
- random read benchmark
	- mmap müsste schneller sein weil irgendwann ganzes file im ram liegt
	- map_private deutlich schneller als map_shared
	- unser throughput ist größer als single-threaded möglich
		- vermutlich umrechnungsfehler im benchmark
		- Caching als Ursache ausschließen -> data größer als memory benchmarken
- Meiste mmap() alternativen wegen notwendigen Kernel-Eingriffen ungeeignete
	- UMap() Ausnahme
	- Wird derzeit in Hyrise eingesetzt
	- Polymorphic Allocators
	- Daten müssen zuerst im DRAM liegen, das dauert
	- Nicht der weg den wir gehen wollen
	- UMap ist MMAP Ersatz
	- Für Mac-Kompabilität könnte Weiche verwendet werden
	- Ummap überschreibt Pagefaulthandler
	- Man kann bestimmen wie viel Speicher verwendet wird
	- UMAP parallelisiert besser als MMAP
		- Sehr viel schneller
		- Viele Threads: Kann mit der Datenbank interferieren
	- Benchmarks!
- Umbra Fragen:
	- ist Mixed Workload Database
	- Follow up paper zu disk based mvcc
	- Umbra benutzt jit compilation
		- super effizient, schwerer zu optiomieren, kompilierzeiten
	- what every programmer should know about vectorized and compield querys
		- Umbra compilt viel schneller
	- Async IO besser parallelisierbar als sync io mit vielen threads
	- mmap erspart und buffer manager
- Zielsetzung
	- Welche Persistenz,  Backups oder Big Data Queries
		- Noch Unklar, entscheidung Dezember
		- Reads sollen irgendwann direkt auf Platte gespeichert werden
			- Log
		- Derzeit wird bei zu wenig memory einfach gekillt
	- mapping/lesen von immutable segments
	- wenig materalisierungen
	- Umbra nutzt Buffer Manager für alles
		- Auch für temporäre Daten
	- Wir brauchen kein Random Write
	- Mmap skaliert relativ gut bei sequentiellem read
	- Zu viele Threads problematisch
	- FIO für Baselines
		- Was schafft die SSD, was schafft ein Thread