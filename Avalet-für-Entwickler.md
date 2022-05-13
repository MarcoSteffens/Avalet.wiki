Avalet ist zur Zeit so organisiert, dass es neben dem `master`-Branch noch einen `DEV`-Branch gibt, auf dem die eigentliche Entwicklung stattfindet.

Die Entwickler clonen sich also das Projekt, wechseln zum DEV-Branch und editieren entweder da und pushen anschließend ihre Änderungen auf den Server. Oder sie legen sich einen Entwicklungs-Branch an, der vom DEV-Branch abgeleitet wird. Entwickeln und Testen. Mergen in den DEV-Branch. Und pushen den dann auf den Server.

Und wenn eine stabile und optimaler Weise auch getestete DEV-Version auf dem Server liegt, wird die in den master-Branch gemerged und dann released.