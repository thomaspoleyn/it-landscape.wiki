![itl-wordpress-banner](https://github.com/user-attachments/assets/406e8e6a-cfe7-42a3-b84f-76777eee0a3c)

# Wat is CMS?
Stel je voor: je bent Bakker Bart, de bakkerij verkoopt de lekkerste stokbroden en koffiekoeken van het dorp. Je wilt je producten niet alleen in de winkel verkopen, maar ook online. Dus huur je een slimme webdeveloper, Thomas, in om een mooie bakkerswebsite te maken. Alles gaat goed, maar dan... je hebt een nieuw assortiment aan appeltaarten gebakken en wilt ze op de website zetten. 

**Eén probleem:** je hebt geen idee hoe je dat doet! Gelukkig heeft Thomas een CMS gebruikt, waardoor Bakker Bart niet technisch aangelegd hoeft te zijn om de website up-to-date te houden.  

## De oplossing CMS 🌐
**CMS** is de afkorting van **Contentmanagementsysteem**, dit is softwaretoepassing waarmee je eenvoudig aanpassingen aan je website kan maken, zonder dat je code hoeft te schrijven. Met een CMS kun je teksten aanpassen, nieuwe producten toevoegen en afbeeldingen uploaden, allemaal zonder dat je technische kennis nodig hebt. Je hoeft dus niet te werken met programmeertaal als `html`, `css` en `php`. Zo kan Bakker Bart zelf zijn heerlijke appeltaarten online zetten, zonder Thomas steeds lastig te vallen.

## Waarom wordt CMS tot de dag vandaag gebruikt?
CMS-systemen zijn niet alleen handig voor bakkers, maar voor iedereen die een website heeft. Ze maken het beheren van content makkelijk, overzichtelijk en snel, zonder gedoe met programmeercode. Dit bespaart ook developers veel tijd, omdat ze niet telkens een compleet nieuwe dynamische website hoeven te programmeren. Daarom kiezen ze vaak voor een bestaand CMS-platform om websites op te zetten.

## Welke CMS Systemen bestaan er?
Er zijn veel verschillende CMS-systemen, maar de meest bekende en gebruikte zijn:

* [Drupal](https://new.drupal.org/home)
* [WordPress](https://wordpress.com/)
* [Webflow](https://webflow.com/)
* [Joomla](https://www.joomla.org/)
* [Wix](https://www.wix.com/)
* [Squarespace](https://www.squarespace.com/)

Met een CMS hoef je geen webdeveloper te zijn om je website bij te houden. Dus of je nu taarten bakt, blogs schrijft of een webshop runt, met een CMS heb jij de controle! (Mits je over de admin rechten beschikt :wink:).

## Maar hoe werkt CMS dan achterliggend?
Nu dat we weten wat is **CMS** is en wat het inhoud maar hoe werkt dat nu eigenlijk? Hoe zorgt ervoor dat Bakker als Bart geen code hoeft te schrijven?
Een **CMS** bestaat bestaal uit verschillende componenten, waaronder een **database**, een **back-end** en een **frontend interface**. 

* **Database:** Hierin worden alle data van de website in opgeslagen, denk aan de pagina-content, metadata, gebruikersinformatie en inhoud van formulieren. De meeste CMS systemen werken meestal met MySQL maar dan is afhankelijk van CMS tot CMS. 

* **Back-end**: Om te kunnen communiceren tussen de website en de database wordt er `PHP` gebruikt. `PHP` staat voor Hyper Preprocessor en is een servide scripting programmeertaal dat ervoor zorgt dat content dynamisch uit de database wordt ingeladen in plaats van dat statisch op website staat.

* **Front-end**: Dit is wat de bezoeker van de website ziet. Via een gekozen thema template wordt de content van de site hierop weergegeven.

De meeste populaire CMS-systemen zoals **WordPress**, **Drupal** en **Joomla**... zijn open-source en draaien grotendeels op `PHP`. Dit betekent dat ze vrij te gebruiken en aanpasbaar zijn. 

## Belangrijkste concepten en onderdelen in een CMS?
* **Editors:** De tools soms waarmee je gemakkelijk content kunt toevoegen, bewerken en publiceren.
* **Templates en thema's:** Voorgestructureerde ontwerpen die bepalen hoe je website eruitziet. 
* **Plugins:** Extensies die extra functionaliteiten aan je website toevoegen.
* **Dashboard:** De centrale controlpanel van je CMS, waar je een overzicht van alle aspecten van de website.
* **Roles:** Met een CMS kun je verschillende gebruikersrollen instellen om te bepalen wie wat mag doen op de website.

## Populaire websites die het CMS gebruiken
Het is tegenwoordig bijna een **must** voor **grote bedrijven** om een **CMS** te gebruiken voor het beheren van hun **website**. 
Hieronder vind je een lijst van bekende bedrijven die een CMS-systeem gebruiken:

Bekende websites die draaien op **Drupal** CMS: 
* [**AB InBev**](https://ab-inbev.be/) 
* [**Tesla**](https://www.tesla.com/) 
* [**Hogeschool UCLL**](https://www.ucll.be/nl)
 
Bekende websites die draaien op **WordPress** CMS: 
* [**Nasa**](https://www.nasa.gov/) 
* [**The White House**](https://www.whitehouse.gov/)
* [**Angry Birds**](https://www.angrybirds.com/)

> [!TIP] 
> Om na te kijken welke website juist welke CMS syteem gebruik kan je doen hiervoor te maken van [**Wappalyzer**](https://www.wappalyzer.com/). 
> Je kan ook de [**Wappalyzer**](https://www.wappalyzer.com/) webbrowser extensie downloaden op deze 
> [**link**](https://chromewebstore.google.com/detail/wappalyzer-technology-pro/gppongmhjkpfnbhagpmjfkannfbllamg?hl=en&pli=1).

# Tutorial: CMS systeem installeren in Docker 🐳 
In deze tutorial heb ik gekozen om WordPress als voorbeeld te nemen.

## Stap 1: Nieuwe Folder aanmaken
Begin met aanmaken van een nieuwe `folder` op je computer. 
In deze tutorial maak ik een map aan in de documents **folder** en heb ik deze `docker-local-website` genoemd.

<img src="https://github.com/user-attachments/assets/355d0172-2c8b-41ce-b509-1444e72e5034" width="650">


In deze map gaan we een `docker-compose.yml` bestand aanmaken, waarin we de configuratie voor onze **Docker** Containers gaan instellen.

## Stap 2: Docker Compose bestand aanmaken
Open de nieuwe aangemaakt folder in code editor. 

In tutorial maak ik gebruik van [**Visual Studio Code**](https://code.visualstudio.com/)
Maak nu een `docker-compose.yml` file aan. 

_(**Zie onderstaande screenshot**)_

<img src="https://github.com/user-attachments/assets/47e38e29-3f83-4a34-a92c-ad716175c5cf" width="650">

## Stap 3: Docker Compose File Configueren
De volgende stap is om aangemaakte `docker-compose.yml` bestand te openen in de code editor. 
Hier gaan we volgende configuratie instellingen instellen zodat we straks onze docker container kunnen builden en opstarten.

Kopiëer onderstaand script en dit plak dit in het  `docker-compose.yml` bestand. 
Dit script zal de services voor WordPress en de database instellen.

```docker
services:

  wordpress:
    image: wordpress
    restart: always
    ports:
      - 8080:80
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: exampleuser
      WORDPRESS_DB_PASSWORD: examplepass
      WORDPRESS_DB_NAME: exampledb
    volumes:
      - wordpress:/var/www/html

  db:
    image: mysql:8.0
    restart: always
    environment:
      MYSQL_DATABASE: exampledb
      MYSQL_USER: exampleuser
      MYSQL_PASSWORD: examplepass
      MYSQL_RANDOM_ROOT_PASSWORD: '1'
    volumes:
      - db:/var/lib/mysql

volumes:
  wordpress:
  db:
```

_(**Zie onderstaande screenshot**)_

<img src="https://github.com/user-attachments/assets/f091f08a-cea2-4750-8784-90b8a6f87789" width="650">

### Uitleg wat deze Compose File precies doet?
De **Compose** file bestaat uit twee services `wordpress` en `db`.

**Service: `wordpress`**
* Gebruikt de laatste versie van het **WordPress **`image`.
* Bij `ports` wordt de container op poort `8080:80` ingesteld, zodat we WordPress lokaal kunnen openen in de webbrowser.
* In `environment` worden de database inloggegevens ingesteld, zodat WordPress verbinden kan maken met de MySQL database.

**Service: `db`**
* Gebruikt `mysql:8.0` als `image`.
* In `enviroment` worden de databasse inloggegevens ingesteld, zoals de naam van de database en gebruikersgegevens.
* De optie `MYSQL_RANDOM_ROOT_PASSWORD: '1'` zorgt ervoor dat een willekeurig wachtwoord in de root wordt gegenereerd.

Zowel **`wordpress`** als **`db`** worden opgeslagen in **`volumes`** zodat de gegevens persistent blijven.

## Stap 4: Docker Container builden
Open de **terminal** en voer het `docker-compose up -d` commando uit om de **containers** te starten en de **images** te builden.

```docker
docker-compose up -d
```
Dit commando zal de WordPress- en MySQL-containers in de achtergrond opstarten door hulp van `-d` flag voor in detach mode draaien. 
Het kan enkele minuten duren voordat alles is opgezet.

_(**Zie onderstaande screenshot**)_

<img src="https://github.com/user-attachments/assets/c81ba993-eb63-4434-b1a2-6322f04f05f6" width="850">

Wanneer je het `docker ps` commando uitvoert in de **terminal** zie je dat er twee nieuwe **Docker** containers zijn aangemaakt.

<img src="https://github.com/user-attachments/assets/7c9792ea-5a8b-43a1-acb1-cb8d22dda5bb" width="850">

> [!NOTE]
> Meer informatie over de Docker Compose File kan je terug vinden op mijn [Docker Documentatie](https://github.com/thomaspoleyn/IT_Landscape/wiki/Docker-Documentatie)

## Stap 5: WordPress Installeren
Nu dat dat onze **Docker** containers zijn aangemaakt en zijn opgestart zijn, kunnen nu aan de volgende stap beginnen de installatie van **WordPress**.

1. **Open de webbrowser** en ga naar de volgende URL:
    [**http://localhost:8080/**](http://localhost:8080/)

2. Er wordt een WordPress-installatiewizard weergeven. Volg de instructies om de website in stellen:
* Kies de gewenste **taal**
* Vul een sitenaam en titel in
* Maak een gebruikersaccount aan met een gebruikersnaam en wachtwoord.

> [!WARNING]
> **Let op!** Hou rekening mee dat je checkbox voor Blokkeer zoekmachines deze website te indexeren aan gevinkt staat!
> Gezien we nog start zitten van website wil nog niet dat de Zoekmachine de website al meteen zichtbaarheid stelt.

_(**Zie onderstaande screenshots**)_

<img src="https://github.com/user-attachments/assets/4725c119-7e57-4ec2-850d-28df9984afeb" width="650">

<img src="https://github.com/user-attachments/assets/c892a5db-eac0-4480-992d-86dc6b99f4f8" width="650">

## Stap 6: WordPress installatie afgeronden
Als alles goed is verlopen zie je normaal een succesbericht dat **WordPress** succesvol geïnstalleerd is!

_(**Zie onderstaande screenshot**)_

<img src="https://github.com/user-attachments/assets/1ef432bc-0fd0-49f6-8ff6-0748b448720d" width="650">

Nu de installatie voldooid is, kun je nu inloggen met inloggegevens die je tijdens de setup hebt aangemaakt.

_(**Zie onderstaande screenshot**)_

<img src="https://github.com/user-attachments/assets/303ea2d4-ac21-4dea-8b7d-74093b9c486c" width="650">

Wanneer je op de knop "aanmelden" klikt kom je terecht in het **WordPress** dashboard. 
Dit is de centrale hub waar de website beheert wordt waar je pagina's, rollen, berichten, thema's en plugins instelt.

_(**Zie onderstaande screenshot**)_

<img src="https://github.com/user-attachments/assets/8418c794-41a0-4989-9c86-bb8d238133c0" width="650">

**Conclusie:** We hebben nu stapsgwijs **WordPress** geïnstalleerd binnen een **Docker** container.

# Tutorial: hoe maak je CV pagina in WordPress 
In deze tutorial ga ik je uitleggen hoe je een CV/Curriculum Vitae website kan bouwen.
De website wordt ontwikkeld in **WordPress**.

> [!IMPORTANT]
> Vergeet zeker niet dat de **Docker** container opgestart is voordat je begint!
> Meer informatie over **Docker** kan je terug vinden op mijn [Docker Documentatie](https://github.com/thomaspoleyn/IT_Landscape/wiki/Docker-Documentatie)

## Stap 1: Een thema kiezen
Om je CV website een unieke styling te geven, begin je met het kiezen van een thema.
1. **Log in** op je **WordPress** website.
2. Ga naar het **WordPress Dashboard**.
3. Klik op de menu op **`Weergave`**/**`Appearance`** en kies dan de optie **`Thema's`**/**`Themes`**
4. Scroll naar onder waar je  onderdaan de optie op **`Nieuw thema toevoegen`**/**`Add new`** vindt en klik op de knop.
5. Vul in zoekmachine het thema **`Darken`** maar voel zeker vrij om een ander thema te kiezen.
6. Klik op knop installeren/install en dan activeren/activate.
6. Nu zie dat het thema/theme is toevoegd aan de website.

> [!NOTE]
> Wil je weer opnieuw inloggen op de **WordPress** Dashboard, voeg dan **`wp-admin`** toe aan je **URL**. 
> Bijvoorbeeld: **`localhost:8080/wp-admin/`**

_(**Zie onderstaande screenshots**)_

<img src="https://github.com/user-attachments/assets/177ccb39-bdbc-419a-b66f-d71ae61ec49b" width="650">

<img src="https://github.com/user-attachments/assets/956b34cf-0382-4cd9-b2d3-9f282da810f3" width="650">

<img src="https://github.com/user-attachments/assets/58321ae4-56da-4bd5-92e0-8a31f90719ee" width="650">

<img src="https://github.com/user-attachments/assets/952a2908-0927-4f35-b0d8-d8186f2c528a" width="650">

## Stap 2: Thema Customizen
Nu het thema gekozen is, volgt de volgende stap om het aan te passen zodat aansluit om jouw CV website.
Klik op de knop **`Customizer`** om de instellingen te openen.

_(**Zie onderstaande screenshot**)_

<img src="https://github.com/user-attachments/assets/c2a9ad1d-dc6e-4b2b-b479-67ae67d93c17" width="650">

Je ziet nu de **WordPress** Customizer, waarmee je verschillende onderdelen van je website kunt wijzigen, zoals:
* Navigatie
* Stijlen
* Pagina's
* Templates
* Patronen

_(**Zie onderstaande screenshot**)_

<img src="https://github.com/user-attachments/assets/08349123-b8f2-4290-9067-558f5152166a" width="650">

## Stap 3: Content toevoegen/aanpassen
Nu je in code-editor bent, kun je beginnen met het toevoegen van content aan je CV-website.
Onder de rubiek pagina's kun je nieuwe pagina toevoegen en bewerken. 
Voor het toevoegen van content wordt standaard de **Gutenberg** editor gebruikt, maar er zijn ook andere editors beschikbaar, zoals **Elementor**.

> [!IMPORTANT]
> Wanneer je tevreden bent met de aanpassingen vergeet dan zeker niet om,
>  rechtsbovenaan op **`publiceren`** / **`publish`** te klikken om de wijzingen op te slaan.

## Eindresultaat
Na het doorlopen van alle stappen heb je een professionele CV website in **WordPress**. 
Dit is een voorbeeld van hoe het eruit kan zien:

_(**Zie onderstaande screenshots**)_

<img src="https://github.com/user-attachments/assets/40900a87-44a7-43ec-bf6d-a76b40983194" width="650">

<img src="https://github.com/user-attachments/assets/5b610d68-7d18-472d-a7dc-d8bd0f68e22d" width="650">

<img src="https://github.com/user-attachments/assets/0a2c34ae-79c9-451b-84a6-d3813eaed220" width="650">


# Bronnen:
* [Wat is een CMS?](https://www.forresult.nl/i/wat-is-een-cms)
* [Contentmanagementsysteem](https://nl.wikipedia.org/wiki/Contentmanagementsysteem)
* [Wat is een content management systeem (CMS)?](https://www.code14.nl/kennisbank/cms-content-management-systeem)
* [15+ Best CMS Platforms for Websites in 2025](https://www.cloudways.com/blog/best-cms-platforms/)
* [Quick Wordpress Setup With Docker](https://www.youtube.com/watch?v=pYhLEV-sRpY&ab_channel=TraversyMedia)
* [wappalyzer.com](https://www.wappalyzer.com/)
* [DockerHub Wordpress Image](https://hub.docker.com/_/wordpress)

Je documenteert dus jouw opdracht op jouw Github wiki:

    Inleiding tot jouw gekozen CMS:
    Korte uitleg over welk CMS je gekozen hebt, en waarom.
    Belangrijkste concepten van jouw CMS, zoals editors, achterliggende programmeertaal, populaire websites die het CMS gebruiken.
    Opstart-instructies (met eigen screenshots):
    Stapsgewijze instructies voor het opstarten van jouw gekozen CMS via Docker.
    Verwijzing naar bronnen waar je hulp kan vinden als ze problemen ondervinden bij het opstartproces.
     Jouw cv pagina:
    Beschrijf welke stappen je ondernomen hebt om jouw cv pagina te maken.
    Voeg screenshots toe waarbij je de stappen aantoont.
    Voeg ook een screenshot toe met het eindresultaat.