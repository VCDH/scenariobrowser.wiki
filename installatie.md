# Installatie #

Voor installatie van Scenariobrowser is een webserver met PHP en een MySQL/MariaDB database nodig. De gemiddelde shared hosting omgeving zal prima kunnen voldoen. Deze documentatie gaat er van uit dat je bekend bent met het inrichten van een webspace en bijbehorende database en beperkt zich daarom tot de aandachtspunten die specifiek zijn voor Scenariobrowser.

# Configuratiebestanden #

De configuratiebestanden *dbconnect.inc.php*, *mail.cfg.php* en *apikey.cfg.php* moeten handmatig worden aangemaakt. Deze kunnen gekopieerd worden van *dbconnect.inc.php.example*, *mail.cfg.php.example* en *apikey.cfg.php.example*.

In *dbconnect.inc.php* moeten de databasecredentials worden opgegeven. In *mail.cfg.php* worden de instellingen voor het verzenden van email geconfigureerd; hierin kunnen naar wens alle mogelijke instellingen van PHPMailer worden gebruikt. In *apikey.cfg.php* wordt de Google Maps API key opgegeven; zonder key kan scenariobrowser wel worden gebruikt, maar wordt er een waarschuwing op iedere kaart getoond.

# Databasetabellen en mappenstructuur aanmaken #

Voer het script *install.php* uit om de benodigde database en -tabellen aan te maken. Dit script maakt ook de noodzakelijke directory's aan voor opslag van DRIP-afbeeldingen en scenariobijlagen.

# Hectometerpunten importeren #

Importeren van hectometerpunten kan door het uitvoeren van *import_hectopunten.php*. Hierbij worden de hectometerpunten uit *hectopunten.csv* ingelezen. Zie *Hectopunten uit NWB.txt* hoe dit csv-bestand te maken. In plaats daarvan kan ook een kant-en-klare versie van hectopunten.csv worden gedownload van http://scenariobrowser.vcdh.nl/hectopunten.csv. Deze versie is echter mogelijk niet actueel genoeg.