### Feature
High Fidelity Design

### Anforderungen



| Eigenschaft | Beschreibung |
| --- | --- |
| NO TREE | Jeder Spieler bekommt eine zufällige Frage welche noch nicht dran gekommen ist. Der Spieler kann also zum Zeitpunkt der Wahl (Wahrheit oder Pflicht) jede Frage die für Ihn möglich ist bekommen. Jeder Spieler kann also einen gleich großen Pool an Tasks haben. |
| UNQIUE ORDER | Es müssen erst alle Fragen die möglich sind nacheinander kommen bevor sich Fragen wiederholen. Unabhängig vom Spieler. |
| OTHER TASK | Spieler bekommt wenn alle Fragen (aus UNQIUE ORDER) dran waren möglichst andere Fragen. |
| ROUNDS | Spieler kommen "zufällig" immer hintererander dran. M, J | J, M | M, J …..|

***

Es gibt ein weiteres Problem: 
Beispiel: 
2 Spieler: M, J
3 Fragen: 1, 2, 3

Ablauf: 
```
M -> 1
J -> 3
M -> 2
--- Alle Fragen kamen nun einmal dran 
J -> 2 // <- Algo könnte 2 zuweisen direkt nach der 2 => ggf. wäre es besser erstmal nicht die gleiche Frage dran zu bringen. 
``` 
### Team
