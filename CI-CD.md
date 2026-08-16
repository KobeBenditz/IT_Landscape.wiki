# CI/CD

## Wat is CI/CD?

CI/CD is een manier om bepaalde stappen bij softwareontwikkeling automatisch uit te voeren.

**CI** staat voor Continuous Integration.

Dit betekent dat wijzigingen aan code automatisch verwerkt en gecontroleerd kunnen worden.

**CD** staat voor Continuous Delivery of Continuous Deployment.

Hierbij kan nieuwe software automatisch gebouwd en gepubliceerd worden.

Een voordeel van CI/CD is dat er minder handmatig werk nodig is. Het proces verloopt ook telkens op dezelfde manier.

---

## Mijn applicatie

Voor deze opdracht heb ik een eenvoudige HTML website gemaakt.

De bestanden staan in de map:

```text
cicd-app
```

De map bevat:

```text
Dockerfile
index.html
```

<img width="1834" height="auto" alt="cicd 01" src="https://github.com/user-attachments/assets/5b8f08e7-d6b5-4c07-b8bf-276f04bf5532" />


De `index.html` bevat een eenvoudige webpagina.

De Dockerfile zag er zo uit:

```dockerfile
FROM nginx:latest

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
```

Hierbij gebruik ik Nginx als basisimage en wordt mijn HTML bestand in de Docker image geplaatst.

---

## GitHub Actions

Daarna heb ik een GitHub Action gemaakt.

Het workflowbestand staat in:

```text
.github/workflows/docker-publish.yml
```

De workflow wordt automatisch gestart wanneer er een wijziging naar de `main` branch gepusht wordt.

Een deel van de configuratie:

```yaml
on:
  push:
    branches:
      - main
```

Hierdoor moet ik de workflow niet zelf starten.

---

## Docker image bouwen en publiceren

De GitHub Action voert automatisch verschillende stappen uit.

Eerst wordt de repository opgehaald.

Daarna logt GitHub Actions in bij de GitHub Container Registry.

Vervolgens wordt de Docker image gebouwd en gepubliceerd.

Na het aanpassen van de workflow werd deze succesvol uitgevoerd.

<img width="1849" height="auto" alt="cicd 02" src="https://github.com/user-attachments/assets/cd57a229-23be-4955-a6b1-1514ab32d57f" />

Op deze screenshot is te zien dat onder andere volgende stappen succesvol uitgevoerd werden:

* Checkout repository
* Log in to GitHub Container Registry
* Build and push Docker image

---

## GitHub Package

Na het uitvoeren van de workflow werd mijn Docker image gepubliceerd bij GitHub Packages.

De image kreeg de naam:

```text
ghcr.io/kobebenditz/it-landscape
```

<img width="1787" height="auto" alt="cicd 03" src="https://github.com/user-attachments/assets/0a310c96-7587-40de-966f-9e2fa152c8bc" />


Hier is te zien dat de image bestaat en dat er een `latest` versie gepubliceerd is.

---

## Automatische workflow testen

Om te controleren of de CI/CD pipeline automatisch werkte, heb ik daarna mijn `index.html` aangepast.

Na het opslaan van deze wijziging werd automatisch opnieuw een GitHub Action gestart.

De tweede workflow werd ook succesvol uitgevoerd.

<img width="1809" height="auto" alt="cicd 04" src="https://github.com/user-attachments/assets/18d6e188-bb94-4fd9-ad75-165b0e90ebea" />

Hier is te zien dat er meerdere workflow runs zijn uitgevoerd.

De eerste workflow bevatte nog een fout in de naam van de Docker image. Nadat dit werd aangepast, werden de volgende workflows succesvol uitgevoerd.

---

## Voordelen van CI/CD

Enkele voordelen van CI/CD zijn:

* minder handmatig werk;
* sneller nieuwe versies bouwen;
* automatisch uitvoeren van dezelfde stappen;
* fouten kunnen sneller gevonden worden;
* software kan eenvoudiger gepubliceerd worden.

---

## Conclusie

Tijdens deze opdracht heb ik een eenvoudige applicatie in mijn GitHub repository geplaatst.

Daarna heb ik GitHub Actions gebruikt om automatisch een Docker image te bouwen.

De image werd daarna automatisch gepubliceerd naar GitHub Packages.

Ik heb ook getest of een nieuwe wijziging opnieuw automatisch de workflow startte.

Hierdoor heb ik een eenvoudige CI/CD pipeline gemaakt.
