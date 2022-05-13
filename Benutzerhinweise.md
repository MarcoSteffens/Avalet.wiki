# Wichtig: Hinweise für die Benutzer von Avalet

Erst die Kurzform, weiter unten dann nochmal ausführlicher.

In Kürze:

- Avalet ist eine Unterstützung, aber **kein** vollwertiger, vollständiger Avalon-Client.

- Avalet bietet verschiedene nützliche Funktionen an. Aber es gibt Grenzen.

- Ein Beispiel dafür sind die Chat-Tabs unten rechts. Dort landet vieles, aber nicht alles an Kommunikation. Was dort nicht landet ist zum Beispiel alles, was über die T-Karten kommt. Aber es gibt auch noch mehr, was dort nicht ankommt.

- Avalet kann auch das nicht anzeigen, was passiert, während der Char ausgeloggt oder Statue ist. Auch wenn man das im Message-Puffer von Ava*lon* durchaus sehen könnte. ("mp laber", "mp rede" etc.)

- Auch die Timer funktionieren ganz gut - aber nicht perfekt. Manchmal laufen die tatsächlichen Funktionen zum Beispiel länger als der Timer. Das sollte nur selten vorkommen, aber es kommt vor.

- Grundsätzlich gilt: Avalet tut, was Avalet kann - und das wird in den meisten Fällen auch passen. Aber es ist eben nur eine Hilfe, und manchmal begrenzt. 

- Entscheidend für den Char ist das, was im mittleren Bereich von Avalet und was auf dem Avalon-Server passiert.






Und nochmal etwas ausführlicher:

- Avalet ist kein Spiele-Client im herkömmlichen Sinn, sondern stellt nur ein paar nützliche Funktionen bereit.

- Avalet nutzt dafür Daten, die das MUD im Hintergrund an die Spieler verschickt, ohne dass diese das normalerweise bemerken. Außerdem nutzt Avalet dafür manche Texte, die das MUD auf normalem Weg ausgiebt. Und manche Eingaben der Benutzer nutzt Avalet auch.

- Das ist schon eine ganze Menge, aber es ist nicht ALLES. Das heisst, das Avalet einige Informationen NICHT BEKOMMT. Und sie dann halt auch nicht anzeige bzw. nutzen kann.

- Ein Beispiel dafür ist die Kommunikation: Avalet kann den Teil der Kommunikation anzeigen, der im Hintergrund übertragen wird. Dazu gehört alles, was ge"sag"t, ge"rede"t und ge"laber"t wird. Und auch andere Kanäle, Neuling, Schwafel, die Volks-, Zunft- und Gildenkanäle gehören dazu. Bestimmte Teile der Kommunikation erhält Avalet aber NICHT. Beispielsweise die über die Tarotkarten oder spezielle Befehle der Barden. Und ich vermute auch die per Ehering. Das kann Avalet also auch nicht extra anzeigen.

- Manchmal liegt das Problem in Detail. So erhält Avalet zum Beispiel einen Hinweis, wenn Hunger und Durst ZUnehmen. Also wenn sich die Meldungen, die man unter dem Spielstand angezeigt bekommt, sozusagen verschlechtern. Avalet erhält aber keinen Hinweis, wenn sich die Meldungen sozusagen verbessern. Das wird dadurch kompensiert, dass Avalet von selbst alle paar Sekunden diese Information vom MUD einholt. Aber diese paar Sekunden - derzeit 15 - ist die Anzeige in Avalet eben nicht aktuell.

- Avalet ist auch blind für den Teil der Kommunikation, der stattfindet, wenn die Verbindung unterbrochen ist. Es ist durchaus möglich, zu einer Spieler-Statue zu "rede"n. Die Spielerin sieht das dann natürlich nicht. Aber wenn die Verbindung wieder hergestellt ist, dann kann sie es im Rede-Puffer ("mp rede") nachlesen. Avalet bekommt diesen Teil der Kommunikation aber nicht - und zeigt sie deshalb auch nicht an. Der Text in den Chat-Tabs ist also unter Umständen nicht vollständig.

- Genau so wenig bekommt Avalet mit, was in Abwesenheit des Chars gelabert und geschwafelt wird. Obwohl auch das im Puffer ("mp laber", "mp schwafel") nachzulesen ist.

- Auch die Timer sind etwas ungenau. Das kommt schon durch die Funktionsweise - die meisten Timer in Avalon laufen nicht exakt eine bestimmt Zeit lang, sondern sie laufen mindestens eine bestimmte Zeit. Aber durchaus auch mal einige Sekunden länger. Der Timer zeigt also die "garantierte" Zeit an - und die darüber hinausgehende Zeit ist die Schrift des Timers lila. Gelöscht wird der Timer durch den Text, der auch dem Spieler sagt, dass der Zauber (oder so) abgelaufen ist. Außerdem gibt es noch einen "Timeout" bei den Timern, der nach 30 Sekunden den Timer auf jeden Fall löscht. 

- Manche Timer haben so einen Text nicht. Die Stunde EP-Verdoppelung, die man mit einem Bonuspunkt kaufen kann, ist ein Beispiel dafür. Der Timer läuft also eine Stunde - und dann noch ein paar Sekunden, in der die Schrift lila ist.

- Eine andere Ungenauigkeit bei den Timern entsteht durch die beliebten Lags. Manchmal läuft die Zeit in Avalon einfach nicht weiter - bzw. die Zeit an sich schon, aber die Timer laufen nicht weiter. Wenn es sehr stark lagt, kann man das auch bei Schildzaubern sehen - die Laufzeit ist dann manchmal wirklich DEUTLICH verlängert. Manchmal so deutlich, dass selbst der 30-Sekunden-Puffer, nach dem Avalet den Timer automatisch löscht, nicht ausreicht. Das sollte allerdings extrem selten vorkommen. In diesem Fall entfernt Avalet den Timer, obwohl er tatsächlich noch läuft.

- Bei länger laufenden Timern ist dieser Effekt entsprechend verstärkt. Bei der EP-Verdoppelung zum Beispiel kann man das sehr deutlich sehen.

- Das passiert aber nur, wenn das Lag auf dem Server ist. Es passiert NICHT, wenn die Verbindung zum Mud einfach schlecht ist, beispielsweise bei nicht so guten mobilen Verbindungen oder schlechtem W-Lan.

- Viele andere Situationen und Ereignisse können dazu führen, dass Avalet NICHT den aktuellen Stand anzeigt. Das ist technisch nicht anders möglich. Aber es sollte sich eigentlich immer dadurch beheben lassen, dass man die eigene Spielfigur richtig ausloggt (mit "einschlafen"), Mudlet vielleicht einmal schließt, und dann neu startet und sich neu anmeldet.

Spieler, die schön länger MUDs spielen, wissen das alles natürlich. Aber bei Spielern, die von Anfang an mit Avalet gespielt haben, gibt es offenbar andere Erwartungen. 

Avalet wird irgendwann aber auch Funktionen bereitstellen, die das MUD selber nicht hat. Speedwalk ist ein Beispiel dafür, das viele Spieler auch aus dem Soundpack kennen. Wenn diese Funktionen einen Bug haben, ist dann natürlich auch nicht der Adel von Avalon dafür zuständig. Sondern der/die Entwickler von Avalet.




