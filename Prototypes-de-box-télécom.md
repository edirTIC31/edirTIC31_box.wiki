# Introduction
Cette page décrit les différents prototypes de box télécom que l'EdirTic31 utilise.

Tous les prototypes reposent sur le même principe: la box est indépendante de la technologie d'accès Internet (satellite, 3G, Wifi ou autre) et fournit une "bulle" de services. Les box se différencient selon leur _form factor_, les fonctionnalités, la performance des équipements qu'elles embarquent, des éléments pratiques tels que la présence d'une alimentation de secours et finalement le coût.

La fourniture de l'accès Internet se fait par un connecteur Ethernet RJ-45 qui - par défaut - reçoit son @ IP via une requête DHCP. Les technos utilisées jusqu'à présent sont :
* Accès Internet par satellite via l'opérateur TooWay sur Kasat avec antenne _fly away_ de marque Sat-comm, modèle K 75D (kit de connexion ViaSat)
* Accès Internet par satllite via l'opérateur SES sur Astra 2E avec kit de connexion Gilat (antenne de 75 cm installée sur trépied lesté et pliable)
* Accès Wifi via CPE Mikrotik Groove 52hpn et antenne onmi 9 dBi ou CPE Ubiquiti Networks Loco station M2 ou CPE Mikrotik SXT lite5.

# La Microbox (_en cours d'intégration_)

* _Form factor_ : valise durcie type "Pelican" de contenance 35 L (dim. intérieure : 50 x 35 x 20 cm)
* Equipements : routeur/switch/IP Mikrotik hAP lite, SoC Raspberry Pi2, tél. VoIP fixe (modèle à préciser)
* Points forts : transportable à une main
* Points faibles : peu de place, fonctionnalités limitées
* Coût : < 200 €

# La Minibox

* _Form factor_ : _flight case_ durci contenant un rack 4 U, profondeur 42 cm
* Equipements : routeur/switch/AP Mikrotik RB951UI-2HND, SoC Odroid-C1 et tél. VoIP fixe SVP303
* Points forts : transportable par une seule personne, intègre un tiroir 2U pour ranger les accessoires 
* Points faibles : pas d'onduleur
* Coût : < 500 €

# La Maxibox

* _Form factor_ : _flight case_ durci contenant un rack 12 U, profondeur 42 cm
* Equipements : routeur/switch/AP Mikrotik RB2011UiAS-2HnD-IN, PC NUC Intel, tél. VoIP fixe GrandStream Budget Tone 201, base DECT/VOIP Spectralink IP-DECT Server 400, 3 terminaux DECT Siemens R630H, Onduleur Eaton 5P 650i
* Points forts : plein de fonctionnalités, intègre un tiroir 2U, il reste de place sur les étagères
* Points faibles : transportable à deux personnes.
* Coût : < 3 000 €