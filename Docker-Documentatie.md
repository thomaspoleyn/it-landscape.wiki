![itl-docker-banner](https://github.com/user-attachments/assets/b1f29aca-11e2-4280-9f50-87b067c703e4)

# Wat is Docker?

* Wel heb je ooit al eens werkende code op jouw machine overgezet naar een andere computer of aan een collega gegeven maar het blijkt niet te werken?
* Of heb je al eens geprobeerd om stapswijs een installatie te volgen via een documentatie maar het blijkt toch niet te werken?
* Heb je ook al eens meegemaakt wanneer je een appplicatie installeert dat die werkt maar de volgende dag moet je een update uitvoeren en de applicatie werkt volgens niet meer? 

Al deze vervelende opgesomde problemen zorgen voor frustatie omdat je applicatie niet meer werkt.
De kern van dit probleem is dat er meer aan de hand is dan je source-code. Je moet ervoor zorgen dat alle juiste versies en dependencies zijn geïnstalleerd.
Dat je besturingssystemen alle nodige packages heeft geïnstalleerd, config files en dat permissie juist is ingesteld enzovoort...

## De oplossing: Docker 🐳

**Gelukkig is er Docker die met deze problemen kan helpen!**
Docker is een open-source platform dat software biedt voor het inzetten en uitvoeren van containerapplicaties.
Docker lost al deze problemen op door het gebruik van containers, die geïsoleerde groepen processen bevatten.
Elke container heeft zijn eigen file-system dat alles heeft om jouw applicatie van dependencies, packages te kunnen draaien.

## Waarom Docker gebruiken?

- **Geen verschillende versie conflicten**: Alles wat je applicatie nodig heeft, zit in de container.
- **Geen problemen door systeemupdates**: De container is geïsoleerd van de host.
- **Sneller dan virtual machines**: Containers gebruiken minder opslag en starten sneller op.
- **Makkelijker te delen en te deployen**: Bouw een container op je machine en draai overal dezelfde container.

Docker maakt het eenvoudig om applicaties te ontwikkelen, te testen en te distribueren zonder dat je je zorgen hoeft te maken over verschillen tussen systemen. Dat is de reden waarom Docker tot op de dag van vandaag gebruikt wordt, Geen "het werkt niet op mijn machine"-problemen meer!

> [!NOTE]
> Binnen Docker kan je dus geen besturingssysteem installeren zoals een virtuele machine bv.

## Historie van Docker
Docker is uitgebracht in 2013 door de ontwerper Solomon Hykes. 
Het begon als een startup en is uitgegroeid tot een van de belangrijkste en meest gebruikte technologieën in het IT Landschap. 
Docker wordt op veel plaatsen toegepast, zowel door individuele software ontwikkelaars als grote bedrijven.

### Belangrijke toepassingen van Docker:
1. **Softwareontwikkeling:** ontwikkelaars gebruiken Docker om applicaties te bouwen en te testen in een consistente omgeving.
2. **Cloudomgevingen:** cloudproviders zoals AWS, Azure en Google Cloud bieden uitgebreide ondersteuning voor Docker.
3. **Microservices:** Docker is de perfecte partner voor een microservices-architectuur, waarbij elke service in zijn eigen container draait.

**Een voorbeeld uit de praktijk: **
Een groot e-commercebedrijf gebruikt Docker om een schaalbare infrastructuur te bouwen. 
Met containers kunnen ze eenvoudig nieuwe functionaliteiten testen zonder risico op storingen in hun productieomgeving.

Daarnaast wordt Docker steeds vaker ingezet in het onderwijs en bij onderzoek. Studenten en onderzoekers kunnen eenvoudig experimenteren met complexe softwareconfiguraties zonder risico op (ver)storingen.


# Hoe installeer je Docker?

Docker kan je installeren via de officiële website: [https://www.docker.com/](https://www.docker.com/)

Nadat het geinstalleeërd is, is het aangeraden om nog eens je computer opnieuw op te starten zodat Docker correct kan opstarten.

> [!Important] 
> Zorg dat je de correcte versie kiest die overeenkomt met jouw besturingssysteem.

<img src="https://github.com/user-attachments/assets/80972b5f-d95a-499b-b0b2-f860a3c59d5b" width="650">

### Docker-versie weergeven
Zodra **Docker is geïnstalleerd,** kun je in de **terminal** het commando `docker version` **uitvoeren** om te controleren of de **installatie** **geslaagd** is en om te zien welke **versie** van **Docker** je hebt.

```
docker version
```
_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/dc90e103-be74-4def-8a00-0f0e010d3eab" width="850">


## Wat is Docker Desktop?
Na een succesvolle installatie zul je merken dat er een nieuw programma op je computer is geïnstalleerd: **Docker Desktop**. 
Dit biedt een gebruiksvriendelijke grafische interface (GUI) waarmee je containers, images, volumes en builds eenvoudig kunt beheren.

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/166653ad-a470-4fd0-9f6c-95592d5ab137" width="850">

### Wat is het nut van Docker Desktop?
Met Docker Desktop hoef je de commandoregel niet te gebruiken om essentiële taken uit te voeren.
Het komt ook met een ingebouwde Extensions Marketplace die het gemakkelijk maakt om te beginnen met het gebruik van externe ontwikkelaarstools.
Bovendien is Docker Desktop gratis voor persoonlijk en klein zakelijk gebruik. 

## Wat is Docker Hub?
**Docker Hub** dit is een online platform waar je Docker Images kunt vinden en delen.
Het is een enorme bibliotheek waar software ontwikkelaars Images kunnen pushen en pullen voor hun repositories.
Docker Hub biedt zowel community-gedragen als officiële images van populaire software, zoals WordPress, Node.js en nog veel meer.

>[!IMPORTANT]
> Om gebruik te kunnen maken van **Docker Hub**, moet je eerst een repository hiervoor aanmaken.

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/0d18b5f0-c4a1-4a41-8657-33be21aa31c6" width="850">


# Basiscommando's Docker
## Lijst van alle actieve containers

```
docker ps
```
Dit basiscommando toont enkel alle containers die op actief staan.

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/81902673-8c10-4feb-be25-be0762c2407a" width="850">


## Lijst alle actieve en niet actieve containers

```
docker ps --all
```
Dit basiscommando kun je alle containers bekijken, zowel de actieve als gestopte containers.

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/7f28bf95-979d-4564-b1e7-028e8682a0fe" width="850">

## Toon alle locale Docker Images
```
docker images
```
Dit basiscommando toont in de **terminal** alle lokaal opgeslagen images.

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/9db3eb6c-2820-4808-a5dc-9140ca2dcd59" width="850">

## Een container opstarten
```
docker start <container_id>
```
Dit basiscommando start een niet actieve container op en zal de container op actief staan.

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/d90518c2-2881-48d7-980b-2203913ba7b6" width="850">

## Stoppen van een container
```
docker stop <container_id>
```
Dit basiscommando gaat simpelweg de container die op actief staat stoppen.

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/64131a06-cda0-4bd8-9307-eadaa44c0ac0" width="850">

## Container verwijderen
```
docker rm <container_id>
```
Dit basiscommando verwijdert een niet actieve container. Het is belangrijk dat de container niet op actief voordat het verwijdert kan worden.

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/2859a97f-eca8-4082-94a5-7f2da248a229" width="850">

## Container stoppen en verwijderen
```
docker rm –f <container_id>
```
Dit basiscommando stopt en verwijdert de container tegelijk. De `-f` flag dwingt Docker om de container geforceerd te stoppen.

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/0676b100-f654-4628-946e-635a53745787" width="850">

>[!NOTE]
> Gelieve op de plaats <container_id> wel de container ID te plaatsen bv. docker start f7a6fce88905

# Wat is een Dockerfile?
Een **Dockerfile** is een **bestand zonder extensie** waarbij je **instructies instelt** hoe een **Docker-Image moet gebouwd worden.** 
Wanneer je als Developer/ontwikkelaar een applicatie wilt uitwerken en dit op een **Docker Container wilt draaien**
dan ben je **verplicht** om een **Dockerfile** aan te maken. Dit zorgt ervoor dat je **software** op **elke computer of server op dezelfde manier werkt.**

> [!NOTE] 
> Voordat je een container kan aanmaken/bouwen moet je eerst een Dockerfile hebben. 
> De Dockerfile bevat de instructies om een image te bouwen.


In onderstaande Screenshot zie je waar de **Dockerfile** geplaatst moet worden:

![image](https://github.com/user-attachments/assets/b7db39cc-8865-4d82-8a19-92b1ed3d9c20)


> [!Warning] 
> **Let op!** Wanneer je een **Docker File** aanmaakt mag je **geen bestandsextentie achteraan toevoegen** zoals `.txt` of `.docker`
> 
> Het is aangeraden om de Docker File helemaal bovenaan in je root folder te plaatsen op hetzelfde niveau waar de package.json file zich bevindt.


## Wat bestaat een Dockerfile uit?

_**(Bekijk onderstaande screenshot)**_

![image](https://github.com/user-attachments/assets/4f07a437-401f-4cab-a277-b55ff43a179b)

Je merkt op dat de **Dockerfile** uit verschillende lagen bestaat. 
Hieronder licht ik even kort toe wat ze lijn per lijn daadwerkelijk doen:

```
FROM node:18-alpine
```
Dit Definieert de image die zal worden gebruikt in de container. `node:18-alpine` is de officiële image en is afkomstig van **Docker Hub**.

```
WORKDIR /app
```
Hiermee wordt de werkdirectory in de container ingesteld op `/app`, waardoor alle volgende commando's in deze directory uitgevoerd zullen worden.

```
COPY . .
```
Kopieert alle bestanden uit de huidige directory van je local machine naar de container in de app-directory. Dit zorgt ervoor dat je de benodigde bestanden voor je applicatie hebt in de container.

```
RUN yarn install --production
```
Dit commando gaat alle nodige production-dependencies voor het project installeren. Hier start de Node-js server mee op.
In dit geval zal alleen production-dependencies met `yarn` installeren. De `--production` flag zorgt ervoor zorgt ervoor dat alleen de dependencies voor productie worden geïnstalleerd, waardoor de image effiëcenter en kleiner te maken.

```
CMD ["node", "src/index.js"]
```
Dit bepaalt het standaardcommando dat wordt uitgevoerd wanneer de container start. In dit geval wordt de Node.js-applicatie gestart met het commando node src/index.js.

## Hoe kan je een Docker-image builden vanuit een Dockerfile naar een container?
Om een **Docker Image** te builden vanuit een dockerfile, hebben we een specifiek commando nodig die we moeten uitvoeren in de **terminal**.

### Met dit commando kun je een Docker-image bouwen vanuit een Dockerfile.
```
docker build -t mijn-applicatie .
```
* `-t mijn-applicatie` Dit heeft je container een naam. Je kunt natuurlijk een andere naam kiezen.
* de punt `.` aan het einde van het commando verwijst naar de huidige directory.

>[!IMPORTANT]
> **Let op!** Zorg ervoor dat je je in de `directory` van Dockerfile bevindt.
> Anders kan Docker de Dockerfile niet vinden en zal het builden mislukken.

Nu we weten hoe structuur werkt, is het tijd om het commando `docker build -t mijn-applicatie .` eens uit te testen! 😉 

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/876d888f-8bb5-4b0d-9f98-795343849218" width="850">

Wanneer je in de **terminal** of **Docker Desktop** bij Images gaat kijken, zie je dat de `mijn-applicatie` nu als Docker Image is aangemaakt.

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/0b5c913e-5004-4ad4-860b-a3176bf8f80a" width="850">

Nu onze image is gemaakt in Docker, is het tijd om het als Docker Container op te starten.
Dit kan gedaan worden met het volgende commando:

```
docker run -d --name mijn-container mijn-applicatie
```
* `d` Deze flag zorgt ervoor dat de container in de achtergrond draait (detached mode).
* `--name mijn-container` Hiermee geef je je container een naam. Je kunt dit aanpassen naar wat je wilt.
* `mijn-applicatie` Dit is de naam van de image die we net hebben gebuild.

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/60a5f4ad-db21-4733-8bab-9b5d7c786ee9" width="850">


# Wat is Docker Compose?
Nu dat je weet wat Docker is en containers/images kan maken zal je opgemerkt hebben dat het wel best hinderlijk is om veel verschillende containers te zien staan je in dashboard of je **terminal**. Wanneer je een applicatie ontwikkelt, weet je dat een applicatie meestal bestaat uit verschillende componenten, zoals een front-end en een back-end.

Dit is precies waar Docker voor is: het biedt isolatie voor individuele componenten van je applicatie.

Om het beheer van meerdere containers eenvoudiger te maken, kun je gebruik maken van Docker Compose. 

Deze tool maakt het mogelijk om meerdere containers tegelijk te starten en te stoppen. 
Zodat je je applicatie als een samenhanged geheel kan functioneren ideaal voor onze front-end en back-end applicatie doen laten samenwerken.

## Hoe maak je een Docker Compose file aan?
Je maakt een Docker Compose bestand aan door een nieuw bestand te creëren met de naam `docker-compose.yaml`.

>[!IMPORTANT]
> **Let op!** Het **`docker-compose.yaml`** bestand moet zich op hetzelfde niveau bevinden als de **Dockerfile**.

### Voorbeeld van een Docker Compose bestand
_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/e943a9f5-7f73-4655-9363-e7061a7f8874" width="450">

### Wat gebeurt er in deze compose file?
In dit voorbeeld definieert het `docker-compose.yaml` bestand twee services:

1. **`app`** gebaseerd op de image `node:18-alpine`
2. **`mysql`** gebaseerd op de image `mysql:8.0`

**Service: `app`**
* Onder `command` voert deze container het commando yarn install && yarn run dev uit om de dependencies te installeren en de development server te starten.
* In `ports` van de container wordt ingesteld op `3000`, zodat je dit lokaal in browser kunt openen.
* De `working_dir` De map van het project wordt gemount op `/app` in de container.

**Service: `mysql`**
* Deze service zorgt voor een **MySQL** database.
* Bij `volumes`wordt de data opgeslagen en zorgt ervoor dat de data bewaard blijft in de container.
* In de `environment` worden een root-wachtwoord en de naam van de database ingesteld.

Helemaal onderaan in het voorbeeld zie je ook **`volumes`** staan.
Dit zorgt ervoor dat de **MySQL** data persistent opgeslagen blijft, zelfs wanneer je de container heropstart of stopt.

## De Compose File opstarten
Nu dat onze **`docker-compose.yaml`** file hebben aangemaakt, kan de applicatie opgestart worden!
Om de applicatie op te starten gebruiken we het `docker compose up` commando.
De flag `-d` zorgt ervoor dat Docker in **detached mode** draait, dus op de background.

```
docker compose up -d
```

**Als we dit uitvoeren, zouden we uitvoer als deze moeten zien:**

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/a09a6a11-1a69-4194-a93e-96a9fd8a9d34" width="850">


### Resultaat in Docker Desktop
Als alles succesvol is opgestart, kun je dit ook terugzien in de ** Docker Desktop Dashboard**.
Daar zul je zien dat er een nieuwe container aangemaakt is met een dropdown.
Wanneer je deze openklapt, zie je dat beide services `app` en `mysql` nu onder dezelfde groep valt.

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/cddc761e-8281-4f45-a6f6-a99a5d98906c" width="850">


# Bronnen:

* [**Wat is Docker?**](https://www.combell.com/nl/blog/wat-is-docker/)

* [**Wat is Docker en waarom wil je ermee werken?**](https://learn.microsoft.com/nl-nl/dotnet/architecture/microservices/container-docker-introduction/docker-defined)

* [**What is a Dockerfile?**](https://www.geeksforgeeks.org/what-is-dockerfile/)

* [**Dockerfile Overview**](https://docs.docker.com/build/concepts/dockerfile/)

* [**Docker Cheatsheet**](https://docs.docker.com/get-started/docker_cheatsheet.pdf)

* [**Docker in 100 Seconds**](https://www.youtube.com/watch?v=Gjnup-PuquQ)

* [**Docker Tutorial for Beginners by mCoding**](https://www.youtube.com/watch?v=b0HMimUb4f0&ab_channel=mCoding)


Documenteer (Wiki)

    Inleiding tot Docker
    Duidelijke en beknopte uitleg wat Docker is en waarom het gebruikt wordt
    Historische context en huidige toepassingen
    Installatie-instructies (adhv eigen screenshots)
    Stap-voor-stap handleiding voor de installatie van Docker
    Basiscommando’s (adhv eigen terminal)
    De essentiële Dockercommando's
    Uitleg wat ze doen, welke opties ze hebben, ...
    Voorbeeldgebruik
    Dockerfile
    Duidelijke uitleg wat een Dockerfile is
    voorbeeld van een Dockerfile met een duidelijke uitleg van elke regel
    Docker Compose
    Uitgebreide uitleg van wat Docker Compose is en waarvoor het gebruikt wordt
    Voorbeeld van een Docker Compose bestand, met uitleg wat er aangemaakt wordt.
