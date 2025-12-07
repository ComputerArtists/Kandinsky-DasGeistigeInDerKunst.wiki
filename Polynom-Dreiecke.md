# Polynom-Dreiecke – Kurze Einführung

Dieses kleine Processing-Skript erzeugt hypnotische, sternförmige Mandalas aus Tausenden winzigen Dreiecken – gesteuert durch eine einzige mathematische Formel in Polarkoordinaten (ein Polynom).

## Entwicklung:

Du änderst nur **eine Zeile** oben im Code, und schon entstehen völlig neue Welten:

```java
return r*r*r;               // 3-blättrige Rose  
return r*r*r*r*r;           // 5-zackiger Stern  
return r*r * sin(7*theta);  // klassische 7-blättrige Rose  
return pow(r, 9) * (1 + 0.3*sin(13*theta));  // wild psychedelisch
```

Jede Formel erzeugt eine perfekte, radiale Symmetrie, die mit bunten, halbtransparenten Dreiecken gefüllt wird. Die Dreiecke zeigen immer nach außen und pulsieren leicht mit der Musik deines Kopfes.

## Bedienung

- Play → sofort ein Kunstwerk  

- Mausklick → komplett neues Muster (neue Zufallssaat)  

- Taste s → speichert als `dreiecke-polynom-####.png`

## Keine weiteren Einstellungen nötig.

In 5 Sekunden hast du geometrische Poesie, die Mathematiker und Künstler gleichermaßen begeistert.  
Perfekt als Hintergrund, für Drucke oder einfach zum Staunen.

### Mathematik war noch nie so schön. Viel Spaß beim Formeln-Spielen!

Polynome:

[8. Polynome - Mathematik I für Informatiker](https://www.math.uni-hamburg.de/personen/bowler/DM1/MafI1-Folien-08.pdf)

[5. Polynome und rationale Funktionen.](https://www.math.uni-bielefeld.de/~sek/funktion/leit05.pdf)

[§7 Rechnen mit Polynomen](https://www.math.uni-leipzig.de/~diem/wiwi/folien5-handout.pdf)

Dreiecke:

[Dreiecke](https://bildungsserver.hamburg.de/resource/blob/714738/02bd4884dd800c75cef04db275087b37/03-mathe-werkstatt-data.pdf)

[II Dreiecksgeometrie](https://www.uni-flensburg.de/fileadmin/content/institute/mathematik/lorenzen/praxissemester/ls-7-ni-733571-kapitel-ii.pdf)

[Rettungsring Eigenschaften von Dreiecken & Vierecken ...](https://c.wgr.de/f/emailing/files/FH2-3_22404.pdf)

Polynomeverteilung:

[Mathematische Statistik Polynomialverteilung](https://statistik.adt-netzwerk.com/Polynomialverteilung/Polynomialverteilung.pdf)

[Stochastik II - Uni Ulm](https://www.uni-ulm.de/fileadmin/website_uni_ulm/mawi.inst.110/mitarbeiter/spodarev/publications/scripts/Stochastik_II_mit_Bildern.pdf)

[Verteilungen](https://people.math.ethz.ch/~meierluk/teaching/book-intro/CheatSheets/2_CheatSheet_Verteilungen.pdf)

Mathematik und Kunst:

[Dossier Mathematik und Kunst](https://www.wissenschaftsjahr.de/2008/coremedia/generator/wj2008/de/b__Downloads/06__Presse/Dossier__Kunst.pdf)

[Ein Zusammenspiel von Konkreter Kunst und Mathematik](https://www.juergen-roth.de/veroeffentlichungen/strukturen_figuren_abbildungen/roth_strukturen_figuren_und_abbildungen.pdf)

[Mathematik als Wissenschaft, Kunst und Macht](http://archiv.ub.uni-heidelberg.de/volltextserver/12971/1/Mathe.pdf)

Der Zufall in der Kunst:

[Kunst und Zufallsverfahren – Aleatorische Techniken](https://blogs.uni-paderborn.de/kunstdidaktik/files/2018/12/Anleitung-Zufallsverfahren.pdf)

[(PDF) Des Widerspenstigen Zähmung. Über den Zufall in der Kunst](https://www.academia.edu/42043753/Des_Widerspenstigen_Z%C3%A4hmung_%C3%9Cber_den_Zufall_in_der_Kunst)

[Wissenschaft trifft Kunst: „Dem Zufall System geben“ - Uni Bremen](https://www.uni-bremen.de/fileadmin/user_upload/sites/sfb1232/Presse/2018_05_29_Wissenschaft_trifft_Kunst___Dem_Zufall_System_geben_.pdf)