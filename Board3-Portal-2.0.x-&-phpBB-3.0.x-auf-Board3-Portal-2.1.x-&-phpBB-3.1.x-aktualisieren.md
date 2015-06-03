Bei Board3 Portal 2.1.x handelt es sich nicht m ehr um einen Mod wie in phpBB 3.0, sondern um eine Extension. Durch diese Veränderung war es nötig, einen Großteil des Codes abzuändern. Dadurch ist eine direkte Kompatibilität von Board3 Portal 2.0.x zu 2.1.x nicht mehr gegeben. Dies führt dazu, dass auch ein direktes Update von 2.0.x zu 2.1.x nicht möglich ist.

Deinstalliere das komplette Portal in phpBB 3.0.x bevor du einen Update Versuch auf 3.1.x unternimmst. Ansonsten kann es sein, dass noch defekte Module im Admin-Bereich vorhanden sind. Dies kann zu einer Fehlermeldung wie in der nachfolgenden Codebox führen.

```
General Error
Cannot find module ./../includes/acp/\board3\portal\acp\portal_module.php

BACKTRACE

FILE: (not given by php)
LINE: (not given by php)
CALL: msg_handler()

FILE: [ROOT]/includes/functions_module.php
LINE: 571
CALL: trigger_error()

FILE: [ROOT]/adm/index.php
LINE: 81
CALL: p_master->load_active()
```

Öffne dazu den Admin-Bereich und klicke auf den System-Tab. Dort wähle Admin-Bereich unterhalb der Modul Verwaltung im linken Seitenmenü. Danach klicke auf "Extensions". Anschließend sollte eine Kategorie mit dem Name ```Portal``` oder ```ACP_PORTAL_INFO``` sichtbar sein. Lösche alle Sub-Module dieser Kategorie (einfach auf die Kategorie klicken und Module löschen) und danach die Kategorie selbst.

Während diesem manuellen Entfernen der alten Module des Admin-Bereichs sollte die aktuelle Portal-Extension natürlich nicht installiert sein. Nachdem die alten Portal-Module entfernt sind kann die neue Portal-Extension wieder installiert und normal konfiguriert werden.