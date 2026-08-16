# Docker

## Wat is Docker?

Docker is een programma waarmee je applicaties in containers kan draaien.

Een container bevat alles wat nodig is om een applicatie te laten werken. Hierdoor kan dezelfde applicatie op verschillende computers op ongeveer dezelfde manier draaien.

Docker wordt veel gebruikt bij webapplicaties, databases, testen en CI/CD.

Docker bestaat sinds 2013 en heeft containers veel makkelijker gemaakt om te gebruiken.

Als voorbereiding heb ik de Docker 101 tutorial gevolgd. Hier heb ik de basis geleerd over images, containers, poorten en het uitvoeren van Docker commando’s.

---

## Docker installeren

Ik heb Docker Desktop geïnstalleerd op Windows.

Na de installatie heb ik gecontroleerd of Docker werkte met:

```powershell
docker --version
```

Ook heb ik gecontroleerd of Docker Compose aanwezig was:

```powershell
docker compose version
```

<img width="1070" height="auto" alt="docker 01" src="https://github.com/user-attachments/assets/762c104a-825e-4a65-908f-5d4f8f3dd74c" />

---

## Eerste container

Om Docker te testen heb ik de `hello-world` container gestart:

```powershell
docker run hello-world
```

Docker downloadde automatisch de nodige image en startte daarna de container.

De melding `Hello from Docker!` betekende dat Docker correct werkte.

<img width="1036" height="auto" alt="docker 02" src="https://github.com/user-attachments/assets/7007461f-5094-4e61-8376-9a833fc4e307" />


Met volgend commando kon ik alle containers bekijken:

```powershell
docker ps -a
```

<img width="1059" height="auto" alt="docker 03" src="https://github.com/user-attachments/assets/dda5f79e-5ee6-4da6-aba3-a28dda79a14a" />


---

## Nginx container

Daarna heb ik een Nginx webserver gestart.

```powershell
docker run -d --name mijn-nginx -p 8080:80 nginx
```

Daarna kon ik de actieve container bekijken met:

```powershell
docker ps
```

<img width="1809" height="auto" alt="docker 04" src="https://github.com/user-attachments/assets/8cd8d46f-4a24-4106-ac6a-ff0aee8343d7" />

Ik kon de website openen via:

```text
http://localhost:8080
```

Daar zag ik de standaard Nginx pagina.

<img width="1447" height="auto" alt="docker 05" src="https://github.com/user-attachments/assets/c99d828d-6eb7-4f10-b2e6-8650d876d406" />

### Enkele Docker commando's

Container stoppen:

```powershell
docker stop mijn-nginx
```

Container opnieuw starten:

```powershell
docker start mijn-nginx
```

Container herstarten:

```powershell
docker restart mijn-nginx
```

Logs bekijken:

```powershell
docker logs mijn-nginx
```

Een commando uitvoeren in de container:

```powershell
docker exec mijn-nginx nginx -v
```

<img width="1886" height="auto" alt="docker 06,1" src="https://github.com/user-attachments/assets/c94e2684-97ac-448f-b698-4f30ed6c7293" />
<img width="1860" height="auto" alt="docker 06,2" src="https://github.com/user-attachments/assets/985e48aa-9fd6-4c5e-ab02-e0a1c2658130" />

---

## Docker images

Met volgend commando kon ik mijn Docker images bekijken:

```powershell
docker image ls
```

Hier stonden onder andere `nginx`, `hello-world` en later ook mijn eigen image.

<img width="1108" height="auto" alt="docker 07" src="https://github.com/user-attachments/assets/fe26ee37-11d8-4797-b7c9-f330715e9578" />

---

## Dockerfile

Een Dockerfile bevat instructies waarmee Docker zelf een image kan bouwen.

Ik gebruikte deze Dockerfile:

```dockerfile
FROM nginx:latest

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
```

### Uitleg

`FROM nginx:latest`

Hiermee gebruik ik Nginx als basis.

`COPY index.html /usr/share/nginx/html/index.html`

Hiermee wordt mijn HTML-bestand naar de juiste map in de container gekopieerd.

`EXPOSE 80`

Dit geeft aan dat Nginx poort 80 gebruikt.

Daarna heb ik mijn eigen image gebouwd:

```powershell
docker build -t mijn-website:v1 .
```

<img width="1905" height="auto" alt="docker 08" src="https://github.com/user-attachments/assets/9342b381-a00f-498e-bb03-a8e98106942e" />


Ik startte de image daarna met:

```powershell
docker run -d --name mijn-website-container -p 8081:80 mijn-website:v1
```

Mijn eigen website kon ik openen via:

```text
http://localhost:8081
```

<img width="1189" height="auto" alt="docker 09" src="https://github.com/user-attachments/assets/9699280f-a4c5-4fb8-9bc6-590915c98b34" />


---

## Docker Compose

Docker Compose maakt het makkelijker om containers te configureren en te starten.

Hiervoor gebruikte ik een bestand met de naam `compose.yaml`.

```yaml
services:
  web:
    image: nginx:latest
    container_name: compose-nginx
    ports:
      - "8082:80"
    volumes:
      - ./index.html:/usr/share/nginx/html/index.html:ro
```

Hierin staat dat ik een Nginx container wil starten.

Poort `8082` op mijn computer wordt gekoppeld aan poort `80` van de container.

Mijn `index.html` bestand wordt ook in de container gebruikt.

Ik startte Docker Compose met:

```powershell
docker compose up -d
```

Daarna controleerde ik de container met:

```powershell
docker compose ps
```

<img width="1700" height="auto" alt="docker 11" src="https://github.com/user-attachments/assets/04f9462a-8b78-4f68-9d9c-c705761af383" />


De website was bereikbaar via:

```text
http://localhost:8082
```

<img width="903" height="auto" alt="docker 12" src="https://github.com/user-attachments/assets/85f6d671-4a85-4efb-9ae8-1ac1f1ede244" />


Enkele andere Compose commando's die ik getest heb:

```powershell
docker compose stop
docker compose start
docker compose logs
docker compose down
```
<img width="1751" height="auto" alt="docker 13" src="https://github.com/user-attachments/assets/ea41a420-f44e-428b-951a-70755f515c36" />
---



## Conclusie

Tijdens deze opdracht heb ik geleerd hoe ik Docker containers kan starten en beheren.

Ik heb ook zelf een Docker image gebouwd met een Dockerfile en Docker Compose gebruikt om een container via een configuratiebestand te starten.

Deze basis zal ik in de volgende opdrachten opnieuw gebruiken.
