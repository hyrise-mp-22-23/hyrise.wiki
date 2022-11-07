### 07.11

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