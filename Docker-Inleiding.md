# Wat is Docker?
Docker is een open-source platform om applicaties te delen.

Binnen Docker kan je dus geen besturingssysteem installeren zoals in een virtuele machine.

## Waarom wordt Docker op de dag van vandaag gebruikt?
* Het zorgt _It works on my machine probleem op_ zodat iedere developer op de zelfde versie kan programmeren
* 

## Hoe installeer je Docker?

Docker kan je installeren via de officiële website: [https://www.docker.com/](https://www.docker.com/)

Nadat het programma geinstalleeërd is het aangeraden om nog eens je computer opnieuw op starten zodat Docker correct kan opstarten.

> [!Warning] 
> Zorg dat je de correct versie kiest die overeenkomt met jouw besturingssysteem.

![image](https://github.com/user-attachments/assets/80972b5f-d95a-499b-b0b2-f860a3c59d5b)


## Basiscommando's Docker
```
docker build -t getting-started .
```

## Essentiële Dockercommando's

Toont in de Terminal van alle containers die opgestart zijn.

```
docker ps
```

Verschil met dit command is dat ook nog eens de gestopte/niet actieve containers laat zien.

```
docker ps --al
```

Dit commando zorgt ervoor om een container op niet actief te zetten.

```
docker stop <container_id>
```

Zorgt ervoor om een container te verwijderen.

```
bash docker rm <container_id>
```

Deze uitbreiding zorgt ervoor dat je container die actief staat dat je kan stoppen en verwijderen.

```
docker rm –f <container_id>
```

## Wat is een Dockerfile?


## Wat doet Docker Compose?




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
