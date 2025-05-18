![itl-cicd-banner](https://github.com/user-attachments/assets/047b32ed-bf34-4f37-8963-242eee913d46)


# Wat is CI/CD?
Stel je voor: een team van developers werkt samen aan een applicatie. Na maanden coderen is het eindelijk tijd om de applicatie te testen en te deployen naar de server. Maar dan… Daantje van Quality Assurance vindt toch nog fouten in de code. De developers raken gefrustreerd, want ze moeten opnieuw tijd steken in het oplossen van bugs, het opnieuw testen én het opnieuw deployen van de applicatie.

Dit is een typisch voorbeeld van hoe softwareontwikkeling er vroeger vaak uitzag: handmatig testen, vertragingen, en frustratie bij elk probleem dat opduikt vlak voor oplevering.

## De oplossing: CI/CD 🔁
Gelukkig is daar de laatste jaren veel in veranderd. Sinds ongeveer **2010** zijn er krachtige tools ontwikkeld die dit proces sterk vereenvoudigen en automatiseren. Deze tools vallen onder **CI/CD**, wat staat voor:

### Continous Intergration (CI)
**Continuous Integration** is de eerste pijler van **CI/CD**. Hierbij draait het om het automatisch integreren van codewijzigingen in een gedeelde codebase, bijvoorbeeld op een platform zoals **Git**. Telkens wanneer een developer nieuwe code toevoegt, wordt automatisch een build gestart en worden tests uitgevoerd.

Het doel? Fouten zo snel mogelijk opsporen en zorgen dat de code stabiel blijft, ook al werken meerdere developers tegelijk aan het project.

### Continous Deployment (CD)
**Continuous Deployment** bouwt verder op **CI**. Zodra de code met succes is gebouwd en getest, wordt die automatisch gedeployed naar een staging of testing. Daardoor belanden nieuwe features of fixes sneller bij de eindgebruiker, zonder manuele tussenkomst.

Met **CD** hoeft een team dus niet meer te wachten tot een geplande release. 
Werkende code wordt meteen live gezet zodra die door alle tests komt.

## Het CI/CD proces in detail
Een typische **CI/CD pipeline** bestaat uit **meerdere fasen** die samen zorgen voor een **gestroomde** en **geautomatiseerd development proces**.

### Een visuele grafiek van het CI/CD proces
<img src="https://www.testaify.com/hubfs/CI-CD_Pipeline_2-01.webp" width="750">

_Deze afbeelding is afkomstig van [A Comprehensive History of CI/CD](https://www.testaify.com/blog/a-comprehensive-history-of-cicd)_

| Fase          | Beschrijving                                                                                      | Veelgebruikte tools |
|---------------|---------------------------------------------------------------------------------------------------|----------------------|
| **Plan**       | Nieuwe features en verbeteringen worden gepland via tickets of user stories.                     | Trello, GitHub Projects, YouTrack |
| **Code**       | Developers schrijven code en werken samen via versiebeheer in een centrale repository.           | Git, GitHub, Azure DevOps |
| **Build**      | De code wordt gecompileerd en gebundeld tot een uitvoerbaar bestand of een package.              | Maven, SBT, Webpack, Bazel |
| **Testing**       | Geautomatiseerde tests worden uitgevoerd om de functionaliteit van de code te controleren.       | JUnit, Selenium, Jenkins |
| **Deploy**     | De code wordt automatisch uitgerold naar verschillende omgevingen, zoals staging en productie.   | Docker, AWS, GitHub Actions |
| **Operate**    | De applicatie wordt beheerd en onderhouden in de productieomgeving.                              | Kubernetes, Chef, Ansible |
| **Monitor**    | Monitoring bewaakt de statistieken en prestaties van de applicatie in real-time.                 | Datadog, Nagios, Splunk |

# Belangrijke voordelen van CI/CD
* **CI/CD Versnelt de ontwikklingscycli:** Door automatische builds, test en deployments.

1. **CI/CD versnelt de ontwikkelingscyclus:**
  CI/CD automatiseert build, testing en deploy processen, waardoor software sneller en effiëcenter ontwikkeld kan worden.

2. **Fouten en bugs worden vroegtijdig opgespoord:**  
  Dankzij geautomatiseerde builds en tests worden problemen snel gedetecteerd, nog voor ze production bereiken.

3. **Betere samenwerking tussen teamleden:**  
  Teams van verschillende disciplines zoals coding en testing, werken samen via een gedeelde geautomatiseerde workflow.

4. **Nieuwe features kunnen sneller worden uitgerold:**  
  Door het CI/CD-proces kunnen nieuwe functionaliteiten snel en betrouwbaar bij de eindgebruiker terechtkomen, zonder manuele tussenstappen.

5. **Het reduceert risico’s bij releases:**  
  Continue feedback, automatische validatie en testomgevingen zorgen voor veilige en stabiele deployments.

# Tutorial: Het opzetten van een CI/CD pipeline
## Stap 1: Een applicatie kiezen
Voordat we beginnen met een **CI/CD Pipeline** hebben we natuurlijk een applicatie nodig.   
In deze tutorial maken we gebruik van een **getting-started applicatie** uit de officiële [Docker Documentatie](https://docs.docker.com/get-started/workshop/02_our_app/#prerequisites).

Je kunt de code vinden op deze **link:** [Docker Getting Started App](https://github.com/docker/getting-started-app/tree/main).  
Kloon deze repository naar je eigen **GitHub** Repository of download de code als een zip-bestand.

<img src="https://github.com/user-attachments/assets/309697a9-f00b-48a6-b3f1-c62e67b6c5ec" width="850">

> [!NOTE]
> Voel je zeker vrij om een andere applicatie te gebruiken,   
zolang je project een **Dockerfile** bevat kun je dezelfde stappen volgen.

## Stap 2: Dockerfile opzetten
Voordat we de applicatie kunnen builden, hebben we een **Dockerfile** nodig.  
Maak een **Dockerfile** aan en zorg ervoor dat deze zich in de `root` folder bevindt, dezelfde map waar ook de `package.json` file staat.

Kopieer de onderstaande code en plak deze in de **Dockerfile**:

```Dockerfile
FROM node:lts-alpine
WORKDIR /app
COPY . .
RUN yarn install --production
CMD ["node", "src/index.js"]
EXPOSE 3000
```

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/c374bd68-6b81-4a02-aad8-12592e9224bd" width="850">


> [!TIP]
> Wil je meer weten hoe een **Dockerfile** in elkaar zit?   
> Lees dan zeker mijn [Docker Documentatie](https://github.com/thomaspoleyn/IT_Landscape/wiki/Docker-Documentatie)

## Stap 3: GitHub Actions CI/CD workflow instellen
### GitHub Actions tabblad
De volgende stap is om  een **CI/CD Pipeline** in te stellen met behulp van **GitHub Actions**.   
Hiervoor keren we terug naar onze eigen **GitHub** Repository en klikken we op het tabblad `actions`.  

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/455191fa-6f7d-4652-b4d2-912041505977" width="850">

### Een eigen workflow aanmaken

We komen nu terecht op de pagina waar je workflows kunt beheren. Voor deze tutorial gaan we onze eigen workflow instellen.   
Klik hiervoor op de optie `set up a workflow yourself`.

_**(Bekijk onderstaande screenshot)**_
 
<img src="https://github.com/user-attachments/assets/bafde700-74b5-4374-98b4-97d00ceaadff" width="850">

Daarna opent zich een editor waarin je je eigen YAML configuratie in kunt stellen.

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/1c15864c-f288-4d11-accf-be81360285cc" width="850">

### Workflow code toevoegen

Plak daar de onderstaande workflow-code.
Deze code komt van de [**GitHub Actions** Documentatie](https://docs.github.com/en/actions/use-cases-and-examples/publishing-packages/publishing-docker-images#publishing-images-to-github-packages)

```yml
name: Build and publish Docker image

on:
  push:
    branches: ['main'] 

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  build-and-push-image:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
      attestations: write
      id-token: write

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract metadata (tags, labels)
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}

      - name: Build and push Docker image
        id: push
        uses: docker/build-push-action@v5
        with:
          context: ./getting-started-app-main  
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}

      - name: Generate artifact attestation
        uses: actions/attest-build-provenance@v2
        with:
          subject-name: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          subject-digest: ${{ steps.push.outputs.digest }}
          push-to-registry: true
```

> [!WARNING]
> **Let op!**
> Bij `branches` moet de juiste branchnaam staan van je project.  
> Als jouw project zich op een andere branch bevindt (bv. `main` of `dev`), pas dit dan aan.

### Hoe zit deze workflow configuratie in elkaar?
* **`name`** Dit is de naam van de workflow. 
* **`on`** Hiermee geef je aan wanneer de workflow getriggerd wordt. In deze tutorial wordt de workflow uitgevoerd bij een push naar de repository.
* **`jobs`** Definieert welke jobs/taken die moeten uitgevoerd worden. 
* **`runs-on`** Specificeert op welke virtuele machine de job draait. In dit voorbeeld is dat `ubuntu-latest`. 
* **`permissions`** Hier worden de benodigde rechten ingesteld voor de job, zoals lezen en schrijven voor packages.
* **`steps`** Geeft de verschillende stappen aan die binnen de job uitgevoerd worden.

### Workflow opslaan
Wanneer je rechtsboven op de groene knop `commit changes` klikt, verschijnt er een venster waarin je:
* De commit message en de description.
* De branch waarop je de workflow wilt opslaan.

Voor deze tutorial werken op de `main` branch, dus zorg dat deze juist ingesteld staat.
Klik vervolgens op de groene knop `Commit changes` om de workflow op te slaan. 

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/a752ab39-389f-4f79-bfb0-1963576c46a4" width="850">

## Stap 4: Test de applicatie
De laatste stap is het uitvoeren van een test op onze workflow.

### Workflow vinden in GitHub Actions
 
Ga terug naar het **GitHub Actions** tabblad in je repository, je ziet hier de aangemaakte workflow staan.
Klik dan op workflow om de details te bekijken.

<img src="https://github.com/user-attachments/assets/7230e0ff-6307-4d24-8367-2544d2a6eb84" width="850">

### Workflow opnieuw uitvoeren

Klik vervolgens op `Re-run all jobs` om de workflow opnieuw te starten en de** Docker** image te testen.

_**(Bekijk onderstaande screenshots)**_

<img src="https://github.com/user-attachments/assets/313baa38-9bfb-494f-815a-16bb98d38c59" width="850">

<img src="https://github.com/user-attachments/assets/dc1302e0-d2b7-47ee-a780-41f27a9613e5" width="850">

### Jobs en taken volgen

Onder het knopje jobs kun je de verschillende taken volgen die in de configuratie zijn ingesteld.
Zo je zie je welke stappen worden uitgevoerd tijdens het builden en deployen van de **Docker** image.

_**(Bekijk onderstaande screenshot)**_

<img src="https://github.com/user-attachments/assets/3d7f26af-2705-41fe-bf84-7fa8fa97af73" width="850">

### Package bekijken en gebruiken
Na een succesvolle build wordt automatisch een **Docker** package aangemaakt in je repository.  
Je vindt dit terug in het Packages overzicht in je repository.

_**(Bekijk onderstaande screenshots)**_

<img src="https://github.com/user-attachments/assets/44ac4d2e-aaa9-4b57-8c3d-25feb53ddbc6" width="850">

<img src="https://github.com/user-attachments/assets/d83f169f-f69a-4009-970f-41e6d4e65c12" width="850">

> [!TIP]
> **GitHub** heeft een eigen extensie voor **Actions** waarmee je workflows direct in **VS Code** kunt beheren.

# Bronnen: 
* [Wat is een CI/CD-pipeline?](https://www.servicenow.com/nl/products/devops/what-is-cicd-pipeline.html)
* [A Comprehensive History of CI/CD](https://www.testaify.com/blog/a-comprehensive-history-of-cicd)
* [How to build a CI/CD pipeline with GitHub Actions in four simple steps](https://github.blog/enterprise-software/ci-cd/build-ci-cd-pipeline-github-actions-four-steps/)
* [How to start a CI pipeline with Actions](https://www.youtube.com/watch?v=5MJRtldPOEI&ab_channel=GitHub)
* [CI/CD Tutorial using GitHub Actions - Automated Testing & Automated Deployments](https://www.youtube.com/watch?v=YLtlz88zrLg&ab_channel=TomShaw)
* [GitHub Actions Publish Docker Images](https://docs.github.com/en/actions/use-cases-and-examples/publishing-packages/publishing-docker-images#publishing-images-to-github-packages)
* [How to Create a CI/CD Pipeline with Docker](https://medium.com/@haroldfinch01/how-to-create-a-ci-cd-pipeline-with-docker-6d42509e37f6)
* [DevOps CI/CD Explained in 100 Seconds](https://www.youtube.com/watch?v=scEDHsr3APg&ab_channel=Fireship)
* [Viewing packages](https://docs.github.com/en/packages/learn-github-packages/viewing-packages)