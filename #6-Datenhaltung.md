## JSON vs. XML

Wir haben JSON als Datenformat gewählt, weil es im Gegensatz zu XML-Dokumenten leichtgewichtiger und einfacher zu parsen ist, da JavaScript bereits Methoden dafür zur Verfügung stellt. <br>
Somit wird auch eine Trennung von Daten (z.B. XML Dokument) und Code (z.B. Javascript) vermieden.
Zwar sind beide Formate selbstbeschreibend und hierarchisch jedoch sind wir der Meinung, dass JSON durch die kurze Fassung eine simplere Syntax hat und allgemein besser lesbar ist.
Aus diesen Gründen haben wir uns letztendlich für JSON entschieden.

## Lokale vs. Externe Datenbank

Aufgrund der Tatsache, dass unsere Applikation im Rahmen des WBA2 Workshops nicht besonders komplex gestaltet ist und wir deshalb nicht vorhaben eine hohe Dichte an Daten einzuspeisen, haben wir unter anderem aus zeittechnischen Gründen uns dafür entschieden eine lokale Datenbank in Form von JSON zu implementieren.<br>
Selbstverständlich ist uns bewusst, dass vor allem bei großen und umfangreichen Projekten eine externe Datenbank (wie z.B. MongoDB oder Redis) empfehlenswert ist mit solchen zu arbeiten. 
JSON ist zwar schneller als eine externe Datenbank, allerdings bei weitem nicht so skalierbar. 

*** 
[zurück](https://github.com/YildirimYunus/WBA2SS19YildirimYildirim/wiki)