# Wat is Docker?
Docker is een open-source platform waar software-ontwikkelaars eenvoudig applicaties kunnen delen en ontwikkelen.
De software of applicatie wordt verpakt in containers en de software-ontwikkelaars kunnen daarop verder distribueren.



> [!NOTE]
> Binnen Docker kan je dus geen besturingssysteem installeren zoals een virtuele machine bv.

## Waarom wordt Docker tot op de dag van vandaag gebruikt?
* Het lost _It works on my machine probleem op_ zodat iedere developer in dezelfde versie kan programmeren.
* 

## Hoe installeer je Docker?

Docker kan je installeren via de officiële website: [https://www.docker.com/](https://www.docker.com/)

Nadat het programma geinstalleeërd is, is het aangeraden om nog eens je computer opnieuw op te starten zodat Docker correct kan opstarten.

> [!Warning] 
> Zorg dat je de correcte versie kiest die overeenkomt met jouw besturingssysteem.

![image](https://github.com/user-attachments/assets/80972b5f-d95a-499b-b0b2-f860a3c59d5b)

Zodra **Docker is geïnstalleerd,** kun je in de **Terminal** het commando `docker version` **uitvoeren** om te controleren of de **installatie** **geslaagd** is
en om te zien welke **versie** van **Docker** je hebt.

![image](https://github.com/user-attachments/assets/47117f1e-f8d0-4444-811f-33688f76e652)


# Hoe maak je container aan?
Voordat je een container kan aanmaken/bouwen moet je eerst een Docker File hebben.


# Hoe maak je een Image aan?

## Basiscommando's Docker
```
docker build -t getting-started .
```

## Essentiële Dockercommando's
### Lijst van alle actieve containers

```
docker ps
```
_(Bekijk onderstaande screenshot)_

![image](https://github.com/user-attachments/assets/ad6c8549-5d7a-4ea5-98a3-24196fe0d30c)

### Lijst alle actieve en niet actieve containers

```
docker ps --al
```
_(Bekijk onderstaande screenshot)_
![image](https://github.com/user-attachments/assets/c4c03794-64b7-43b3-ad9a-7d6cb43c107e)


### Stoppen van een container
```
docker stop <container_id>
```
_(Bekijk onderstaande screenshot)_
![image](https://github.com/user-attachments/assets/d355c757-521e-4c4d-b26a-72f637bf49b7)

### Container verwijderen
```
bash docker rm <container_id>
```
### Container stoppen en verwijderen
```
docker rm –f <container_id>
```
>[!NOTE]
> Gelieve op de plaats <container_id> wel de container ID te plaatsen bv. docker start f7a6fce88905

## Wat is een Dockerfile?
Een **Dockerfile **is een **bestand zonder extensie** waarbij je **instructies instelt** hoe een **Docker-Image moet gebouwd worden.** 
Wanneer je als Developer/ontwikkelaar een applicatie wilt uitwerken en dit op een **Docker Container wilt draaien **
dan ben je **verplicht **om een **Dockerfile **aan te maken. Dit zorgt ervoor dat je **software **op **elke computer of server op dezelfde manier werkt.**


Screenshot waar de **Dockerfile **wordt  geplaats

![image](https://github.com/user-attachments/assets/b7db39cc-8865-4d82-8a19-92b1ed3d9c20)


> [!Warning] 
> **Let op!** Wanneer je een Docker File aanmaakt mag je geen bestandsextentie achteraan toevoegen zoals `.txt` of `.docker`
> 
> Het is aangeraden om de Docker File helemaal bovenaan in je root folder te plaatsen op hetzelfde niveau waar de package.json file zich bevindt.


### Wat bestaat een Dockerfile uit?

_Bekijk onderstaande screenshot_

![image](https://github.com/user-attachments/assets/4f07a437-401f-4cab-a277-b55ff43a179b)

Je merkt op dat de file uit verschillende lagen bestaat. 
Ik licht even kort toe wat ze lijn per lijn daadwerkelijk doen:

`FROM node:18-alpine`
Definieert de image die zal worden gebruikt in de container.

`WORKDIR /app`
Hiermee wordt de working directory in de container ingesteld en zorgt ervoor dat alle volgende commando's in deze directory zullen worden uitgevoerd.

`COPY..`
Kopieert alle bestanden uit de huidige directory van je local machine naar de container in de app-directory.

`RUN yarn install --production`
Dit commando gaat alle nodige production-dependencies voor het project installeren. Hier start de Node-js server mee op.

`CMD`
Dit bepaalt het standaardcommando dat wordt uitgevoerd wanneer de container start.


## Wat doet Docker Compose?
Docker Compose is een tool om 


Zie screenshot
![image](https://github.com/user-attachments/assets/e943a9f5-7f73-4655-9363-e7061a7f8874)



### Bronnen:

[Wat is Docker?](https://www.combell.com/nl/blog/wat-is-docker/)

[Wat is Docker en waarom wil je ermee werken?](https://learn.microsoft.com/nl-nl/dotnet/architecture/microservices/container-docker-introduction/docker-defined)

[What is a DOckerfile?](https://www.geeksforgeeks.org/what-is-dockerfile/)

[Dockerfile Overview](https://docs.docker.com/build/concepts/dockerfile/)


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
