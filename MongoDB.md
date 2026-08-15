# MongoDB

## Wat is MongoDB?

MongoDB is een **NoSQL database**.

Bij een klassieke relationele database wordt data meestal opgeslagen in tabellen met rijen en kolommen.

MongoDB werkt anders. Data wordt opgeslagen in documenten die lijken op JSON.

Een voordeel hiervan is dat de structuur van de data flexibeler kan zijn.

MongoDB wordt vaak gebruikt voor:

* webapplicaties;
* applicaties met veel data;
* snel veranderende data;
* API's;
* projecten waarbij een vaste tabelstructuur minder handig is.

---

## MongoDB starten met Docker Compose

Voor deze opdracht heb ik MongoDB gestart met **Docker Compose**.

Ik gebruikte ook **Mongo Express** als beheertool.

Mijn `compose.yaml` zag er zo uit:

```yaml
services:
  mongo:
    image: mongo:8.0
    container_name: mongodb
    restart: unless-stopped
    ports:
      - "27017:27017"
    volumes:
      - mongodb_data:/data/db

  mongo-express:
    image: mongo-express:latest
    container_name: mongo-express
    restart: unless-stopped
    depends_on:
      - mongo
    ports:
      - "8084:8081"
    environment:
      ME_CONFIG_MONGODB_SERVER: mongo

volumes:
  mongodb_data:
```

Daarna heb ik de containers gestart met:

```powershell
docker compose up -d
```

Met:

```powershell
docker compose ps
```

kon ik controleren of MongoDB en Mongo Express actief waren.

<img width="1907" height="auto" alt="Mongo 01" src="https://github.com/user-attachments/assets/19d98d10-b38d-4f88-b0f0-7a3372a89b50" />


---

## Mongo Express

Mongo Express is een webinterface waarmee MongoDB beheerd kan worden.

Ik kon de interface openen via:

```text
http://localhost:8084
```

Hier kon ik databases en collections bekijken en aanpassen.

<img width="1854" height="auto" alt="mongo 02" src="https://github.com/user-attachments/assets/fe7b5b3d-d18a-4b1a-8c27-bdf4b17967d3" />

---

## Database en collection maken

Om te testen of MongoDB werkte, heb ik een eigen database gemaakt met de naam:

```text
itlandscape
```

Daarin heb ik een collection gemaakt met de naam:

```text
studenten
```

In deze collection heb ik een document toegevoegd met informatie over mezelf.

Bijvoorbeeld:

```json
{
  "naam": "Kobe Benditz",
  "opleiding": "Graduaat Programmeren",
  "school": "UCLL"
}
```

<img width="1844" height="auto" alt="mongo 03" src="https://github.com/user-attachments/assets/cdd05588-9daf-44d2-a429-9f4c6bad2b64" />


Hier is te zien dat de database, collection en het document effectief bestaan.

---

## MongoDB container beheren

Ik heb de MongoDB container ook beheerd met gewone Docker commando's.

De container stoppen:

```powershell
docker stop mongodb
```

Alle containers bekijken:

```powershell
docker ps -a
```

De container opnieuw starten:

```powershell
docker start mongodb
```

Actieve containers bekijken:

```powershell
docker ps
```

<img width="1907" height="auto" alt="mongo 04" src="https://github.com/user-attachments/assets/d8ad81c3-c181-4d12-81ea-4ff797787b48" />


Hierop is te zien dat de MongoDB container eerst gestopt en daarna opnieuw gestart werd.

---

## Docker volume

Voor MongoDB heb ik een Docker volume gebruikt:

```yaml
volumes:
  mongodb_data:
```

Dit volume wordt gekoppeld aan:

```text
/data/db
```

in de MongoDB container.

Het voordeel hiervan is dat de databasegegevens niet verdwijnen wanneer de container verwijderd wordt.

Om dit te testen heb ik de containers verwijderd met:

```powershell
docker compose down
```

Daarna heb ik ze opnieuw gestart met:

```powershell
docker compose up -d
```

Na het opnieuw starten was mijn database `itlandscape` en mijn document nog altijd aanwezig.

<img width="1855" height="auto" alt="mongo 05" src="https://github.com/user-attachments/assets/a67e1f7e-9337-45d1-bd7b-3c909a42fbf3" />

Hiermee is te zien dat de data bewaard gebleven is.

---

## Back-ups

Een MongoDB database kan geback-upt worden met tools zoals:

```powershell
mongodump
```

Met `mongodump` kan de inhoud van een database naar bestanden gekopieerd worden.

Een backup kan later teruggezet worden met:

```powershell
mongorestore
```

Back-ups zijn belangrijk zodat gegevens teruggezet kunnen worden wanneer er bijvoorbeeld data verloren gaat.

---

## Schaalbaarheid

MongoDB kan ook opgeschaald worden wanneer een applicatie groter wordt.

Een voorbeeld hiervan is **replicatie**. Hierbij kunnen meerdere MongoDB servers dezelfde data bevatten.

Dit zorgt ervoor dat de database beschikbaar kan blijven wanneer één server problemen heeft.

MongoDB kan ook data verdelen over meerdere servers. Dit wordt **sharding** genoemd.

Hierdoor kan een grotere hoeveelheid data verdeeld worden over meerdere systemen.

---

## Conclusie

Tijdens deze opdracht heb ik MongoDB gestart met Docker Compose.

Ik heb ook Mongo Express gebruikt om MongoDB via een webinterface te beheren.

Daarnaast heb ik:

* een eigen database gemaakt;
* een collection gemaakt;
* een document toegevoegd;
* de MongoDB container gestopt en gestart;
* een Docker volume gebruikt;
* gecontroleerd dat mijn data bewaard bleef;
* basisinformatie over back-ups en schaalbaarheid bekeken.

Hierdoor heb ik geleerd hoe MongoDB via Docker opgezet en beheerd kan worden.
