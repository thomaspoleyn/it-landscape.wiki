![itl-cicd-banner](https://github.com/user-attachments/assets/047b32ed-bf34-4f37-8963-242eee913d46)


# Wat is CI/CD?
In de traditionele manier van werken wordt de code eerst gebuild, daarna getest en pas als laatste gedeployed naar een server.

Dit proces is traag en omslachtig. Stel: het developmentteam levert de code aan, de build wordt gemaakt, en daarna begint de testfase.  
Dan ontdekt Daan van Quality Assurance toch nog een fout in de test fase. Het gevolg? Het developmentteam raakt gefrustreerd omdat de bug pas zo laat wordt opgemerkt. Soms moeten ze zelfs helemaal opnieuw beginnen.

Dit soort progressen leidt tot vertragingen, inefficëntie, tijdverspilling en te late feedback.

## De oplossing: CI/CD 🔁

CI/CD zorgt ervoor dat Software development een continu proces wordt in de plaats van dat aanpassingen op het einde van het project gebeurt.  
Het maakt projecten flexibeler, efficiënter en productiever. 


### Voorbeeld
<img src="https://www.testaify.com/hubfs/CI-CD_Pipeline_2-01.webp" width="650">

_Deze afbeelding is afkomstig van [A Comprehensive History of CI/CD](https://www.testaify.com/blog/a-comprehensive-history-of-cicd)_

# Voordelen van CI/CD
* Snellere feedback
* Automatersing
* Flexilibteit 

# Tutorial: Het opzetten van een CI/CD pipeline
## Stap 1: Een applicatie kiezen
Voordat we beginnen met een **CI/CD Pipeline** hebben we natuurlijk een applicatie nodig.   
In deze tutorial maken we gebruik van een **getting-started applicatie** uit de officiële [Docker Documentatie](https://docs.docker.com/get-started/workshop/02_our_app/#prerequisites).

Je kunt de **code downloaden** op deze **link:** [Docker Getting Started App](https://github.com/docker/getting-started-app/tree/main) 

<img src="https://github.com/user-attachments/assets/309697a9-f00b-48a6-b3f1-c62e67b6c5ec" width="850">

> [!NOTE]
> Voel je zeker vrij om een andere applicatie te gebruiken,   
zolang je project een **Dockerfile** bevat kun je dezelfde stappen volgen.

## Stap 2: Dockerfile controleren
Voordat we kunnen builden hebben we een **Dockerfile** nodig.  
Maak een Dockerfile aan in de root folder en het `package.json` staat.

> [!TIP]
> Wil je meer weten hoe een Dockerfile in elkaar zit? Lees dan zeker mijn [Docker Documentatie](https://github.com/thomaspoleyn/IT_Landscape/wiki/Docker-Documentatie)


## Stap 3: GitHub Actions CI/CD workflow instellen

<img src="https://github.com/user-attachments/assets/455191fa-6f7d-4652-b4d2-912041505977" width="850">

 
<img src="https://github.com/user-attachments/assets/bafde700-74b5-4374-98b4-97d00ceaadff" width="850">


### Plak de Code

<img src="https://github.com/user-attachments/assets/1c15864c-f288-4d11-accf-be81360285cc" width="850">


## Stap 4: 
Voeg deze code toe aan de 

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
> Bij `branches` moet de juiste branchnaam staan van je project.

## Stap 5: Test de applicatie

Klik op de `Re-run` all jobs om de image te testen.
<img src="https://github.com/user-attachments/assets/313baa38-9bfb-494f-815a-16bb98d38c59" width="850">



# Bronnen: 
* [Wat is een CI/CD-pipeline?](https://www.servicenow.com/nl/products/devops/what-is-cicd-pipeline.html)
* [A Comprehensive History of CI/CD](https://www.testaify.com/blog/a-comprehensive-history-of-cicd)
* [How to build a CI/CD pipeline with GitHub Actions in four simple steps](https://github.blog/enterprise-software/ci-cd/build-ci-cd-pipeline-github-actions-four-steps/)
* [How to start a CI pipeline with Actions](https://www.youtube.com/watch?v=5MJRtldPOEI&ab_channel=GitHub)
* [CI/CD Tutorial using GitHub Actions - Automated Testing & Automated Deployments](https://www.youtube.com/watch?v=YLtlz88zrLg&ab_channel=TomShaw)
* [GitHub Actions Publish Docker Images](https://docs.github.com/en/actions/use-cases-and-examples/publishing-packages/publishing-docker-images#publishing-images-to-github-packages)
* [How to Create a CI/CD Pipeline with Docker](https://medium.com/@haroldfinch01/how-to-create-a-ci-cd-pipeline-with-docker-6d42509e37f6)
* [DevOps CI/CD Explained in 100 Seconds](https://www.youtube.com/watch?v=scEDHsr3APg&ab_channel=Fireship)