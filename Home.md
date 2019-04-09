# Ein Vorlesegerät als DIY-Bausatz für Menschen mit Sehbehinderung

## Über das Projekt
Das Projekt wurde von Kai Gärtner im Rahmen seines Informatikstudiums 2016 begonnen und 2019 im Rahmen der [HACKademy](https://be-able.info/de/projekte/hackademy/) von be able e.V. wiederbelebt. 

## Hardware
Als Grundlage des Projekts dient ein Raspberry Pi Modell 3B+ in Kombination mit einer 5MP IR Kamera mit einem Fischaugeobjektiv, da sich dieses besser justieren lässt, als die ursprüngliche Kamera des Raspberry Pi mit fixiertem Fokus. Für die Soundausgabe wird aktuell ein [MIC+ Shield](https://www.raspiaudio.com/raspiaudio-aiy) von Raspiaudio.com verwendet, ein günstigeres, reines AudioShield HifiBerry für analoge Speaker ist aber in Planung.
[mehr](hardware)

## Software
Als Grundlage dient neben einem aktuellen Raspbian mit konfiguriertem Python 3, das OCR-Framework Tesseract, sowie die Text2Speech-Engine [PicoTTS](https://packages.debian.org/jessie/sound/libttspico-utils).
[mehr](software)

## Casing
Das Gehäuse besteht in seiner Grundform aus mehreren Element, die mit Hilfe eines LaserCutters aus 3mm HDF-Platten ausgeschnitten und mit einer Heißklebepistole verklebt werden. Zur Steuerung werden aktuell drei einfache Knöpfe verwendet, die mit ebenfalls aus HDF ausgeschnittenen Aufsätzen beklebt werden. Der Einbau der Knöpfe kann entweder fest verlötet oder direkt mit einem Breadboard erfolgen.
Als Lautsprecher können entweder das MIC+ Shield oder zusätzliche passive Lautsprecher zum Einsatz kommen. Dabei empfiehlt es sich, das Gehäuse um weitere Öffnungen zu erweitern.
Die Beleuchtung erfolgt mittels LED-Leiste mit möglichst hoher Leuchtstärke in kaltweiß, welche aktuell noch mit einem separaten Netzteil betrieben werden. Eine Fusion mit dem Netzteil des Raspberry Pi ist angedacht.
[mehr](casing)
