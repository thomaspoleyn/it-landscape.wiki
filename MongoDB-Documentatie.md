![itl-mongodb-banner](https://github.com/user-attachments/assets/a46e9a6a-7fea-4e35-beba-d731e09eda12)

# Wat is MongoDB?
Vroeger bestonden websites voornamelijk uit **statische tekst**, maar in het tijdperk van de **digitale revolutie** zou dat inmiddels **verouderd** aanvoelen. Tegenwoordig moet elke website niet alleen tekst bevatten, maar ook **video's**, **audio**, **integraties met social media** en een breed scala aan andere **datatypes**.

Al deze verschillende soorten gegevens moeten op een **efficiënte manier** worden opgeslagen. De traditionele manier om databases te bouwen is met **relationele databases**. Dit brengt echter **uitdagingen** met zich mee, omdat je vooraf al een **vaste structuur** moet definiëren. 

Zodra er **nieuwe en uiteenlopende datatypes** bijkomen, wordt het moeilijk om de database **flexibel uit te breiden**. Je krijgt vaak te maken met **prestatieproblemen**, en je kunt moeilijk nieuwe **gegevensmodellen** toevoegen zonder het hele systeem opnieuw te moeten **structureren**.

## De oplossing: MongoDB 🍃
**MongoDB** is ’s werelds meest geavanceerde en populairste **documentgebaseerde database**.
Het werd in **2007** ontwikkeld door een team dat werkte bij bedrijf **DoubleClick**, dat meer dan **400.000 advertenties per seconde** moest beheren. Traditionele relationele databases brachten **schaalbaarheids-** en **flexibiliteitsproblemen** met zich mee, waardoor een **nieuwe aanpak** nodig was.

Dit leidde tot het idee om alle data op te slaan in **documenten** in **JSON formaat**. In plaats van tabellen met schema's gebruikt **MongoDB flexibele documenten** die worden georganiseerd in **collections**. Elk document kan een **eigen structuur** hebben zonder migratie conflicten met andere documenten. Dit maakt **MongoDB flexibel en schaalbaar** voor **moderne toepassingen**.

**MongoDB** behoort tot de NoSQL-databases. **NoSQL** staat voor **`Not Only SQL`**, een benadering waarbij gegevens worden beheerd in verschillende modellen, zoals documenten, kolomgebaseerde structuren, graphs en key-value stores. 

### Relationele database vs NoSQL-database voorbeeld
<img src="https://github.com/user-attachments/assets/32aefe5c-87f4-4a6e-99b9-a166892f90cb" width="850">

_Deze afbeelding is afkomstig van [MongoDB: NoSQL Explained](https://www.mongodb.com/resources/basics/databases/nosql-explained)_

Dankzij deze flexibiliteit kan **MongoDB** efficiënt omgaan met verschillende datatypes en vereenvoudigt het zowel het opslaan als de toegang tot data in vergelijking met relationele databases.

# Voordelen van een NoSQL Database
Een van de grootste voordelen van een **`NoSQL`** database is de flexibiliteit. In tegenstelling tot relationele databases, waarbij de structuur vooraf nauwkeurig moet worden gedefinieerd, kun je bij **`NoSQL`** databases de datastructuur achteraf eenvoudig aanpassen zonder ingrijpende wijzigingen.

* **Flexibele datastructuur:** Geen strikt schema nodig, waardoor aanpassingen en uitbreidingen eenvoudiger verloopt.
* **Schaalbaarheid:** **`NoSQL`** databases schalen eenvoudig horizontaal over meerdere servers.
* **Snellere prestaties:** Gegevens worden vaak samen opgeslagen, waardoor joins overbodig zijn.
* **Budget vriendelijker:** **`NoSQL`** databases schalen horizontaal uit, waardoor het kosteneffectief is om de capaciteit uit te breiden.

# Praktische toepassingen van MongoDB
Nu we meer weten over **`NoSQL`** databases, rijst de vraag: waar wordt **MongoDB** gebruikt in het professionele IT-landschap?

Zoals eerder vermeld, blijft **MongoDB** in 2025 nog steeds razend populair voor het opslaan en beheren van grote hoeveelheden data, vooral wanneer deze ongestructureerd of semi-gestructureerd is.

Hieronder vind je enkele veelvoorkomende toepassingen van **MongoDB**:

* **Content Management Systems Platforms:** Vanwege de ondersteuning van verschillende dataformaten en multimediaopslag.
_Voorbeeld: The New York Times gebruikt MongoDB om artikelen en multimedia-inhoud te beheren._

* **Mobile Applications:** De documentgebaseerde structuur en cloudintegratie met MongoDB Atlas zorgen voor een naadloze. 
_Voorbeeld: Tinder gebruikt MongoDB om gebruikersgegevens en interacties te beheren._

* **E-commerce platforms:** Webshops gebruiken **MongoDB** om productcatalogi, klantgegevens en transacties te beheren. 
_Voorbeeld: Shopify gebruikt MongoDB om zijn grote hoeveelheid data te beheren en een soepele winkelervaring te bieden._


# Tutorial: Hoe installeer je MongoDB in Docker :whale:
In deze tutorial leer je hoe je **MongoDB** installeert en beheert in een **Docker** container, zowel via Docker commando’s als met **Docker Compose**. Daarnaast installeren we een grafische beheertool **Mongo Express** om gemakkelijker met de database te werken.

>[!IMPORTANT]
> Geen voorkennis in **Docker** of heb je het nog niet geïnstalleerd?<br /> 
> Aarzel dan niet om eerst mijn [Docker Documentatie](https://github.com/thomaspoleyn/IT_Landscape/wiki/Docker-Documentatie) door te nemen!

## MongoDB installeren via Docker
Voordat we beginnen moet Docker en Mongosh geïnstalleerd zijn op je computer.

* Installeer: [Docker](https://docs.docker.com/get-started/get-docker/)
* Installeer: [Mongosh](https://www.mongodb.com/docs/mongodb-shell/install/)

### De MongoDB Image ophalen via Docker Hub
Via `docker pull` halen we de officiële **MongoDB Community Edition** Image op vanuit Docker Hub.

```
docker pull mongodb/mongodb-community-server:latest
```

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/76f4781c-95b1-427b-abf6-ac1e00dbd81a" width="850">

### Start de Image op als een Docker Container
De volgende stap is het starten van de **MongoDB** container. 
Het onderstaande commando maakt een nieuwe **Docker** container aan en stelt de poorten correct in:
De `-p 27017:27017` optie stelt de container port op **27017**.
```
docker run --name mongodb -p 27017:27017 -d mongodb/mongodb-community-server:latest
```

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/1d63bc23-db70-4612-8630-54463ea840fd" width="850">

Als je nu **Docker Desktop Dashboard** opent, zie je dat er een nieuwe **Docker** container is aangemaakt.

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/27984229-3363-4c05-ba3e-50e6419c1346" width="850">

### Controleer of de container is opgestart
Wanneer de **Docker** container succesvol is gebuild en opgestart kunnen met `docker container ls` kijken naar alle draaiend docker containers.
```
docker container ls
```

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/b0ed139b-3ca3-40bf-9588-7759c754f46f" width="850">

## Verbind met de database via Mongosh Shell

Nu dat **MongoDB** is geïnstalleerd in een **Docker** container is nu de volgende stap om dit met mongosh te connecteren.
Open de **terminal** en voer het volgende commando uit om verbinding te maken met de **MongoDB** container via `mongosh`.
```
mongosh --port 27017
```

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/33f8f225-fe97-4f61-bbac-b73fd2c49835" width="850">

### Controlleren of MongoDB geconnecteerd is via Mongosh
Voer het volgende commando uit in de Mongosh om te bevestigen dat je MongoDB goed is gestart.

```
db.runCommand({ hello: 1 })
```
De uitvoer van dit commando zou een document moeten teruggeven met informatie over je **mongodb** deployment.

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/974c1ee3-0d8a-480d-80e9-40f092cd0d94" width="850">

Dit bevestigt dat de MongoDB instantie succesvol draait en goed is ingesteld.

# Basiscommando's in MongoDB
Nu **MongoDB** draait in **Docker**, kunnen we de database rechtstreeks beheren via de **Mongosh shell**. 
Hieronder een overzicht van enkele veelgebruikte commando's.

## Alle database tonen
Toon een lijst van alle beschikbare databases.
```
show dbs
```

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/8895d3f8-d3da-4232-9450-c31b961acf39" width="850">

## Wisselen tussen databases
Gebruik het volgende commando om naar een andere database te gaan.

```
use <database_name>
```

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/a680d12d-d5fe-4768-97ea-b3e173427891" width="850">

## Nieuwe database aanmaken
In **MongoDB** maak je een nieuwe database door er eerst naartoe te switchen en vervolgens gegevens toe te voegen.

```
use myDatabase
db.myCollection.insertOne({ name: "Bart" })
```

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/16a5379b-6ca2-4c91-804b-6efb0ef14808" width="850">

## Collections bekijken
Om een lijst te tonen van alle collecties in de huidige database.

```
show collections
```

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/2664c447-b0af-45bb-b605-f4e0d329bb45" width="850">

## Documenten bekijken in een collectie
Toon alle documenten in een collectie.

```
db.<collectie_name>.find()
```

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/c36c6cf4-488b-48fa-8c2a-8e7088e03591" width="850">

## Een Database verwijderen
Om een database te verwijderen moet je eerst switchen naar die database, en daarna het verwijdercommando uitvoeren.

```
use myDatabase
db.dropDatabase()
```

>[!WARNING]
> **`db.dropDatabase()`** verwijdert de hele database, inclusief alle collecties en de data!

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/59547f99-4146-41d3-9175-a386bc243f86" width="850">

# Tutorial: Gebruik van Docker Compose + Mongo Express
Nu je in staat bent om de **MongoDB** database manueel op te starten en te beheren in een **Docker** container.
Tonen we je een effciënter manier om dit proces eenvoudiger met behulp van Docker Compose.
 
Zo hoef je niet telkens manueel **Docker** run commando’s uit te voeren, en beheer je alles in één overzichtelijke configuratie.

Daarnaast willen we ook gebruik maken van een grafische interface **GUI**, want als je surft naar **`http://localhost:27017/`**, krijg je enkel een lege pagina te zien en jammer genoeg geen visuele interface.

We willen ook gebruik maken van een **GUI** interface want wanneer we naar `http://localhost:27017/` zien we dat niks te zien.

Om dit probleem op te lossen, maken we gebruik van [**Mongo Express**](https://github.com/mongo-express/mongo-express).

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/435504c0-c6bd-4c4c-b7ff-2d288c840da7" width="850">

In het volgende deel tonen we hoe je alles eenvoudig instelt met **Docker Compose**, in plaats van losse **Docker** commando’s te gebruiken.
Voor het schrijven van de configuratie gebruiken we [**Visual Studio Code**](https://code.visualstudio.com/download).

***

### Docker Compose configuratie instellen
Maak een nieuwe folder aan waarin we een **`docker-compose.yml`** file gaan aanmaken.
In het **`docker-compose.yml`** zetten we volgende instellingen:

```yml
version: "3.8"

services:
  mongodb:
    image: mongodb/mongodb-community-server:latest
    container_name: mongodb
    ports:
      - "27017:27017"
    volumes:
      - mongodbdata:/data/db
    restart: always

  mongo-express:
    image: mongo-express
    container_name: mongo-express
    ports:
      - "8081:8081"
    environment:
       - ME_CONFIG_MONGODB_SERVER=mongodb
       - ME_CONFIG_MONGODB_PORT=27017
       - ME_CONFIG_MONGODB_ADMINUSERNAME=admin
       - ME_CONFIG_MONGODB_ADMINPASSWORD=pass
    depends_on:
      - mongodb
    restart: always

volumes:
  mongodbdata:
    driver: local
```

In kort besaat deze **Docker Compose** file bestaat uit twee services `mongodb` en `mongoexpress`.
* **`mongodb`:** de **MongoDB** Database
* **`mongo-express`:** de **GUI** via de browser

Daarnaast wordt er in **`volumes`** een **volume** aangemaakt `mongodbdata` om ervoor te zorgen dat database inhoud bewaard blijft.

>[!NOTE]
> Meer informatie over **Docker Compose** kan je terug vinden op mijn [Docker Documentatie](https://github.com/thomaspoleyn/IT_Landscape/wiki/Docker-Documentatie)

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/dfe5cf52-58a3-4fdf-b638-cf4dc5edf028" width="850">

***

### Docker Compose file opstarten
Voer het volgende commando uit om de container te builden.
Het `-d` flag optie betekent dat het op achtergrond zal uitgevoerd worden in detached mode.

```
docker compose up -d
```

>[!IMPORTANT]
> **Let op!** Zorg ervoor dat je de terminal in de juiste root folder opent waar je `docker-compose.yml` file zich bevindt.
> Anders zul je error krijgen en zal het commando niet werken.

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/6d534ca6-f392-4596-adf3-276a5fe96811" width="850">

***

## Beheer MongoDB via Mongo Express
Open je browser en ga naar **`http://localhost:8081`** je krijgt nu toegang tot de Mongo Express GUI. 

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/9a901af4-422f-41af-9c42-cbcd1a8095fb" width="850">

Je ziet een pop-up venster waar je inlog gegevens moet invullen.
Log in met de gegevens die we in Compose file hebben ingesteld:
* **Username:** **`admin`**
* **Password:** **`pass`**

Zodra je inlogd bent zou je toegang moeten krijgen op MongoDB GUI.

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/1153047e-bb12-4f90-95c7-6826ba607276" width="850">

# Basisbeheersacties
Nu we **MongoDB** succesvol hebben kunnen installeren via **Docker** en een **Docker Compose** bestand hebben opgezet.
Kunnen we kijken naar enkele interessante technieken om je database verder te beheren.

## Back-up maken
Om een back-up van je **MongoDB** database te maken, gebruik je het **`mongodump`** commando. 
Dit commando maakt een export van alle gegevens en slaat die op in een **`dump`** map.

### Maak een back-up in de Docker container
Voer dit commando uit om een back-up van de database te maken. 
Dit commando draait binnen de MongoDB-container en maakt een map genaamd backup met alle data.

```
docker exec mongodb mongodump --out /data/db/backup
```

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/c9a9ae5c-5eb4-4477-bc3c-1c71cb7c8f17" width="850">

### Kopieer de back-up op naar je eigen computer
Nu willen we die backup-map ook op je pc hebben, zodat je het kunt bewaren of ergens anders gebruiken.
Dit commando kopieert de map **`backup`** uit de container naar je huidige map op je computer bijvoorbeeld: `C:\Users\thoma\backup`.

```
docker cp mongodb:/data/db/backup ./backup
```

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/d892f2c0-08b4-49a5-a158-cef8fb27f346" width="850">

## Back-up herstellen
Om een eerder gemaakte back-up terug te zetten, gebruik je **`mongorestore`**.

### Ga terug in de MongoDB Shell
Gebruik het volgende commando om toegang te krijgen tot de **MongoDB shell**. 

```
docker exec -it mongodb mongosh
```

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/bc21196e-0ae4-472a-b104-d7d04329d1c8" width="850">

### Maak de database leeg
Voer de volgende stappen uit om de database leeg te maken:
1. Gebruik **`use`** om de juiste database te selecteren bv. **myDatabase**.
2. Voer **`db.dropDatabase()`** uit om de geselecteerde database te verwijderen.
3. Typ **`exit`** om de **MongoDB shell** te verlaten en terug te keren naar de D**ocker terminal**.

```bash
use myDatabase
db.dropDatabase()
exit
```

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/f989482a-f7c8-4d0a-9aa4-f0d250f978c0" width="850">

### Kopieer de back-up terug naar de Docker-container
Gebruik het volgende commando om de back-up map terug naar de container te kopiëren.

```
docker cp ./backup mongodb:/data/db/restore
```

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/357f2572-7e9e-4326-8d90-77d94a7444aa" width="850">

### Zet de back-up terug in MongoDB
Voer dit commando uit om de back-up terug te zetten.

```
docker exec mongodb mongorestore /data/db/restore
```

_**(Bekijk onderstaande screenshot)**_













## Docker Volumes gebruiken

### Lijst van alle volumes
Toon een overzicht van alle volumes.
```
docker volume ls
```

_**(Bekijk onderstaande screenshot)**_

### Details van een volume bekijken
Bekijk gedetailleerde info over een specifiek volume.

```
docker volume inspect mongodbdata
```

_**(Bekijk onderstaande screenshot)**_

# Bronnen:
* [What is MongoDB](https://www.mongodb.com/company/what-is-mongodb)
* [MongoDB Use Case](https://hevodata.com/learn/mongodb-use-case/)
* [MongoDB in 100 Seconds](https://www.youtube.com/watch?v=-bt_y4Loofg&ab_channel=Fireship)
* [Learn MongoDB in 1 Hour 🍃](https://www.youtube.com/watch?v=c2M-rlkkT5o&ab_channel=BroCode)
* [What is NoSQL?](https://www.mongodb.com/resources/basics/databases/nosql-explained)
* [The Top 10 Real-World MongoDB Use Cases You Should Know in 2024](https://www.cdata.com/blog/mongodb-use-cases)
* [SQL versus NoSQL: Pros and Cons](https://www.datastax.com/blog/sql-vs-nosql-pros-cons)
* [Install MongoDB Community with Docker](https://www.mongodb.com/docs/manual/tutorial/install-mongodb-community-with-docker/)
* [How to Run MongoDB in Docker](https://www.youtube.com/watch?v=gFjpv-nZO0U&ab_channel=ScriptBytes)
* [MongoDB Cheat Sheet](https://www.mongodb.com/developer/products/mongodb/cheat-sheet/)
* [Mongo Express](https://github.com/mongo-express/mongo-express)
* [NoSQL, MongoDB, Mongo Express, and Docker](https://medium.com/javarevisited/nosql-mongodb-mongo-express-and-docker-d6a4355ff395)
* [The MongoDB Database Tools Documentation](https://www.mongodb.com/docs/database-tools/)

volg voor deze opdracht de volgende stappen:

    Zoek op hoe je via DockerCompose een MongoDB kan opzetten
    Start de MongoDB via docker
    Beheer de MongoDB container via docker commando's
    doe een bijkomende installatie van beheerssoftware (via docker), om zo de MongoDB te kunnen beheren
    Documenteer alles op GitHub Wiki

Je documenteert dus jouw opdracht op jouw Github wiki:

    Inleiding tot MongoDB
    Korte uitleg over MongoDB en de voordelen van een NoSQL database
    Praktische toepassingen van MongoDB
    Installatie (met eigen screenshots!)
    Gedetailleerde instructies voor het starten van een MongoDB container met docker
    Voorbeelden van docker commando's voor het beheren van een MongoDB container
    Bijkomendse installatie van een beheerssoftware met behulp van docker (+ het gebruik ervan)
     Beheer
    Uitleg van basisbeheersacties zoals het maken van back-ups, schaalbaarheid, ...
    Gebruik van docker volumes voor persistente opslag