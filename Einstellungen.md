Die Sektion Einstellungen, besteht zwei Tabs Subscriptions und Information. Da die eigentlichen Einstellungen zur Personalisierung nur die Subscritions umfassen werden auch nur diese an dieser Stelle behandelt. Für die [Developer Information](https://github.com/NicoPop91/GrafNews/wiki/Developer-Information) wurde ein eigener Artikel verfasst.

Die Subscriptions bestehen aus drei Dropdownmenüs bzw. Scrollrädern mit deren Hilfe jene Themen eingestellt werden können, für die sich der Nutzer interessiert. Zum einen kann über die Kategorie festgelegt werden für welche Themen sich interessiert wird. 
Folgende Kategorien stehen zur Auswahl:
* General
* Business
* Entertainment
* Health
* Science
* Sports
* Technology

Des weiteren kann das Land festgelegt werden, aus welchem die News stammen sollen. Es werden drei Länder angeboten:
* All
* Germany
* United Kingdom
* United States

Zuletzt besteht noch die Möglichkeit die Sprache festzulegen in welcher die Artikel verfasst sein sollen. Unterstützte Sprachen sind:
* All
* German
* English

Über react-native-storage werden die getätigten Einstellungen bei einer Veränderung auf dem Gerät persistent gespeichert. Wenn die Applikation gestartet wird werden diese Einstellungen wieder geladen und dementsprechend berücksichtigt beim Anfragen von News vom Backend.

Bei dem ersten Starten der Applikation hat der Benutzer noch keine Abonnement-Einstellungen getroffen, weshalb von Werk aus folgendes festgelegt ist:
* Kategorie: General
* Land: All
* Sprache: All


![Subscriptions](https://xvxqoa.by.files.1drv.com/y4mrYj4_ZpTYI3WvRZAhpHB0lpOEnRpzU-qepnRx8BXTg3U3OzsIl2nzMMCArZ4HysrOUqb59UZBEZE9ObJeOzDHENGHpqij0o_xhVHCKcnUPiLDaiTk4lcrw640jHPB7UnloO8uxtT6KDDq1BMdttjxpDdO9fAOwczZkWE06oAua9I0QVHoJZMo9XI6_gyZKlEtb5kdudolUCVK5uJ-gcrXA?width=371&height=660&cropmode=none)