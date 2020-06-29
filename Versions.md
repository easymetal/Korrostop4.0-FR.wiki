# Versions logiciel

Version|Publication|Note relative|De la version
-|-|-|-
SYS412005|29.06.2020|Hotfix|SYS412004
SYS412004|02.06.2020|Hotfix|SYS412003
SYS412003|24.04.2020|Mettre à jour la version|SYS412002
SYS412002|28.01.2020|Première version publiée|SYS412001
SYS412001|23.12.2019|Version initiale - n'a pas été publiée|\-\-\-

# Versions documentation

Version|Publication|Modifications
-|-|-
1.0 |25.01.2020|Première version publiée

# Info sur la structure du numéro de version
Il existe 4 parties différentes, dont les versions sont indépendantes les unes des autres :
### 1. L'appareil dans son ensemble / le matériel
La version actuelle est **4.0**, également appelée **Korrostop4.0**. Ce numéro de version est rarement modifié, et uniquement si le matériel lui-même est modifié. Si tel est le cas, le Korrostop4.0 ne peut pas être mis à jour - un nouvel appareil doit être acheté.

### 2. Le logiciel
Le numéro de version du logiciel commence par **SYS** pour système. La version actuelle est **SYS412002**. Après **SYS**, le numéro de version principal suit (actuellement 4.1), soit **41** (ce numéro est indépendant de la version matérielle). Ensuite, l'année à deux chiffres, c'est-à-dire **20**. Les deux derniers chiffres indiquent la version en cours de l'année, c'est-à-dire **02**.

### 3. Le logiciel
La version de l'écran est abrégée en **HMI** (pour **H**uman **M**achine **I**nterface). La version actuelle est **HMI202001. 2020** fait référence à la date d'origine 2020. **01** représente la première version de cette année. Une mise à jour est possible et s'effectue automatiquement au cours d'une mise à jour du logiciel. Celle-ci prend 20 à 30 minutes de plus qu'une mise à jour sans logiciel d'écran.

### 4. La documentation
La documentation ne comporte qu'un numéro de version majeur et un numéro de version mineur. La version actuelle est **1.0**. Nous nous réservons le droit de ne pas apporter de modifications mineures telles que des erreurs de frappe ou de formulations pour une meilleure compréhension, car **GitHub** rend lui-même toutes les modifications transparentes.

---

## Détails sur SYS412005
Solved issue: Flow sensor has been calibrated.   
**Duration**: Several minutes depending on your internet connection.

[retour](#Versions-logiciel)

---

## Détails sur SYS412004
Solved issue: At some devices the Screen freezes after several hours.    
**Duration**: Several minutes depending on your internet connection.

[retour](#Versions-logiciel)

---

## Détails sur SYS412003
Solved issues:
1. **General:**
    1. Start problems of network, WEB Server and SNTP Client was solved. At some devices NET/WEB services didn’t start. We adapted the start function.
    1. The device name has to be changed because of problems with some WLAN router. Now only letters, digits and the minus sing are allowed. 
The standard device name has a minus sing instead of an under bar.
Existing device names will be changed automatically. An input validation was added.
    1. The larger/smaller display for the guide values was corrected on various screens. This was changed.
    1. When History was selected as start screen, sometimes no history was displayed.  
    1. Standalone mode: Date and time can now be changed over the GUI as local time (formally UTC was expected)
    1. Now date and time can’t be changed if SNTP Client (= Internet Date Time Service) is active.
    1. Hardware Factory Reset is a new feature. Pressing then Key `K10.3 - Taster für Service Personal` for 10 Seconds will reset the configuration to factory defaults and restart the device. 
    1. At the Setup Screen, 'Language', 'Restart', 'Internals' and 'Info Calibrate' can be selected without login.
    1. The network configuration was changed. WiFi will be switched off, if 'KS40DEMO' is configured. The Console is now activated as default.
1. **Technical changes:**
    1. The internal process for the system time was improved. Interaction between real time clock, internet time synchronisation and the system time is changed.
    1. SD Card handling is improved  (internal technical changes). 
    1. LOG Format for SD CARD’s is changed. Infos for PLC1, PL2 are added. An End Off Record Marker (EOR) terminates the line.
    1. Some memory leaks are closed (EVAL Command, …).
1. **Language:**
    1. At the Login Screen some labels were in German language. This labels are translated to English.
    1. The four main screens are now available in German, English, French and Italy.
    1. Default language is now English (on demand other languages can be configured at the factory process).
1. **WEB Site:**
    1. Layout of WEB Site was adapted to the internal screen layout. A Start page and about page are added.
    1. The pages now have a footer with info’s about the PLC states and the configured E.KO IONISER.
    1. The Flow Information and blinking was added at the WEB pages.
    1. The pages are now optimized for mobile devices.
    1. Now user defined webpages are possible.
    1. WebClip Icon for iPhone ("apple-touch-icon.png") and icon Browsers ("favicon.ico") are added.
    1. Cross Site using for REST services and SVG Images is now possible Response Header `Access-Control-Allow-Origin: *`, `Access-Control-Expose-Headers: *`, `KS40V: SYS412003` and `KS40DIP:... )`. were added.  Now you can use these items in your own WEB Site. Because of the architecture of the System, there is no security issue.
1. **REST Interfaces:**
    1. The SVG Images were improved. You can customize these images over URL parameter and use it in your own project.
    1. SVG images are available even if WEB Server is switched off. This is important for automatization.
1. **Console:**
    1. Console Command REST is new for automatization.
    1. Console Command CMD is new. You can use it for batch file execution with tracing.
    1. Console Command NET is new. Info’s about the network are provided.
    1. Problem long Console Prompt is solved.
    1. Console is  improved: Drive letters, Prompt, are added. File operation for SD Card and internal drive are the same, unused commands are removed, Colors are used and the Console is password protected.
    1. Switching off the Console is now implemented.

**Time for updates**: Several minutes depending on your internet connection.

[retour](#all-versions)

---

## Détails sur SYS412002
Première version publiée. Voir également [Toutes les fonctionnalités](Toutes-les-fonctionnalités).     
**Durée**: généralement moins de 3 minutes - selon la vitesse de connexion Internet.

[retour](#Versions-logiciel)

---

## Détails sur SYS412001
Version préliminaire pour la documentation. Cette version n'a pas été publiée.

[retour](#Versions-logiciel)

---
