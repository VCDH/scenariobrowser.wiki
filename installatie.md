# Installatie #

Voor installatie van Scenariobrowser is een webserver met PHP en een MySQL/MariaDB database nodig. De gemiddelde shared hosting omgeving zal prima kunnen voldoen. Deze documentatie gaat er van uit dat je bekend bent met het inrichten van een webspace en bijbehorende database en beperkt zich daarom tot de aandachtspunten die specifiek zijn voor Scenariobrowser.

# Configuratiebestanden #

De configuratiebestanden *dbconnect.inc.php* en *mail.cfg.php* moeten handmatig worden aangemaakt. Deze kunnen gekopieerd worden van *dbconnect.inc.php.example* en *mail.cfg.php.example*.

# Databasetabellen en mappenstructuur aanmaken #

Voer het script *install.php* uit om de benodigde database en -tabellen aan te maken. Dit script maakt ook de noodzakelijke directory's aan voor opslag van DRIP-afbeeldingen en scenariobijlagen.

# Google Maps API key #

De Google Maps API key moet vooralsnog op vijf plaatsen in de broncode worden ingevoerd. Vanwege #12 is er geen voornemen om dit handiger te maken. De API key moet worden ingevoerd in de bestanden *drip.php*, *index.php*, *scenario.php*, *schakeling.php* en *wegvak.php*. Hiervoor kun je zoeken naar *//maps.googleapis.com/maps/api/js?key=api-key* en dan *api-key* vervangen door de daadwerkelijke API key.

# Hectometerpunten importeren #

Importeren van hectometerpunten kan door het uitvoeren van *import_hectopunten.php*. Hierbij worden de hectometerpunten uit *hectopunten.csv* ingelezen. Zie *Hectopunten uit NWB.txt* hoe dit csv-bestand te maken. In plaats daarvan kan ook een kant-en-klare versie van hectopunten.csv worden gedownload via [Downloads](https://bitbucket.org/vcdh/scenariobrowser/downloads/). Deze versie is echter mogelijk niet actueel genoeg.