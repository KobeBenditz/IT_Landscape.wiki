# CMS - WordPress

## Wat is WordPress?

Voor deze opdracht heb ik gekozen voor **WordPress**.

WordPress is een CMS. CMS staat voor Content Management System. Hiermee kan je een website maken en beheren zonder dat je alles zelf moet programmeren.

Ik heb voor WordPress gekozen omdat het makkelijk te gebruiken is en omdat er veel thema's en plugins voor bestaan.

WordPress gebruikt vooral **PHP** als programmeertaal. De inhoud van pagina's kan aangepast worden via de WordPress editor.

WordPress wordt gebruikt voor allerlei soorten websites zoals blogs, nieuwswebsites, bedrijfswebsites en portfolio's. Voorbeelden die WordPress zelf toont zijn onder andere NASA, TechCrunch, Rolling Stone en Time Magazine.

---

## WordPress opstarten met Docker

Ik heb WordPress gestart met **Docker Compose**.

Hiervoor heb ik twee containers gebruikt:

* een WordPress container;
* een MySQL database container.

Mijn `compose.yaml` zag er als volgt uit:

```yaml
services:
  db:
    image: mysql:8.4
    container_name: wordpress-db
    restart: unless-stopped
    environment:
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: wordpresspass
      MYSQL_ROOT_PASSWORD: rootpass
    volumes:
      - db_data:/var/lib/mysql

  wordpress:
    image: wordpress:latest
    container_name: wordpress-cv
    depends_on:
      - db
    ports:
      - "8083:80"
    restart: unless-stopped
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: wordpresspass
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - wordpress_data:/var/www/html

volumes:
  db_data:
  wordpress_data:
```

Daarna heb ik de containers gestart met:

```powershell
docker compose up -d
```

Met volgend commando controleerde ik of beide containers actief waren:

```powershell
docker compose ps
```


<img width="1901" height="auto" alt="CMS 01" src="https://github.com/user-attachments/assets/54829278-2aa1-4d3d-81d1-844e949d870e" />


Op deze screenshot zijn zowel de WordPress container als de database container actief.

---

## WordPress installeren

Na het starten van de containers kon ik WordPress openen via:

```text
http://localhost:8083
```

Daar heb ik de installatie van WordPress uitgevoerd.

Na de installatie kon ik inloggen op het WordPress dashboard.

<img width="1847" height="auto" alt="CMS 03" src="https://github.com/user-attachments/assets/d443f9ee-431d-44d2-afab-94a192e350d8" />


Vanuit het dashboard kon ik pagina's, afbeeldingen en het uiterlijk van mijn website beheren.

---

## Hulpbronnen

Als er problemen zijn bij het opstarten of gebruiken van WordPress kunnen deze bronnen gebruikt worden:

- [WordPress documentatie](https://wordpress.org/documentation/)
- [Officiële WordPress Docker image](https://hub.docker.com/_/wordpress)
- [Docker WordPress voorbeeld](https://docs.docker.com/reference/samples/wordpress/)

---

## Mijn CV website maken

Voor deze opdracht was het de bedoeling om mijn bestaande CV opnieuw te maken als een echte website.

Ik heb daarom niet gewoon mijn Word-document geüpload, maar de informatie verdeeld over verschillende WordPress pagina's.

Ik heb de volgende pagina's gemaakt:

* Home
* Over mij
* Werkervaring
* Opleiding
* Vaardigheden
* Contact

<img width="1847" height="auto" alt="4,2" src="https://github.com/user-attachments/assets/c4ac4306-c34a-4c41-9be9-b4b7a0b110f1" />

Hier is te zien dat de verschillende pagina's in WordPress zijn aangemaakt.

---

## Inhoud toevoegen

Daarna heb ik mijn informatie uit mijn CV toegevoegd aan de verschillende pagina's.

Bijvoorbeeld mijn profiel, opleidingen, werkervaring, vaardigheden en contactgegevens.

De inhoud werd rechtstreeks met de WordPress editor toegevoegd.

<img width="auto" height="auto" alt="4,8" src="https://github.com/user-attachments/assets/c3bb0d90-25c0-403e-9c08-505bb0599003" />


Op deze screenshot is de pagina **Over mij** te zien.

Ook mijn werkervaring werd als een aparte pagina opgebouwd.

<img width="1849" height="auto" alt="4,10" src="https://github.com/user-attachments/assets/473e66a8-664a-4b45-89a5-55426942e515" />


---

## Afbeeldingen gebruiken

Ik heb mijn profielfoto toegevoegd via de mediabibliotheek van WordPress.

<img width="1858" height="auto" alt="4,5" src="https://github.com/user-attachments/assets/d68d117b-7e1e-4cc7-9abc-a67b9a0f20d8" />


Hierdoor kon ik de afbeelding op mijn website gebruiken zonder ze rechtstreeks in de bestanden van de website te moeten plaatsen.

---

## Thema aanpassen

Om mijn website er beter uit te laten zien heb ik het **Astra thema** geïnstalleerd en geactiveerd.

Een WordPress-thema bepaalt voor een groot deel hoe een website eruitziet.

<img width="1855" height="auto" alt="4,4" src="https://github.com/user-attachments/assets/49f500e3-2290-49b8-85ba-2661a53c7452" />


Daarna heb ik het uiterlijk van de website verder aangepast.

<img width="1828" height="auto" alt="4,1" src="https://github.com/user-attachments/assets/ce310038-bb96-4c1f-9f65-dd5973c6f551" />


Ik heb geprobeerd de website simpel te houden en de stijl van mijn oorspronkelijke CV een beetje te volgen.

---

## Eindresultaat

Na het aanpassen van de pagina's en het thema was mijn CV als website beschikbaar via WordPress.

<img width="1854" height="auto" alt="4,6" src="https://github.com/user-attachments/assets/5e0cadaa-b581-4da7-a35d-009cad857ee8" />


Dit is de uiteindelijke homepage van mijn CV website.

De andere pagina's zijn bereikbaar via het navigatiemenu.

---

## Conclusie

Tijdens deze opdracht heb ik WordPress met Docker en een aparte database opgestart.

Daarna heb ik mijn bestaande CV opnieuw opgebouwd als een website. Ik heb hiervoor verschillende mogelijkheden van WordPress gebruikt, zoals:

* pagina's;
* de WordPress editor;
* de mediabibliotheek;
* navigatie;
* een aangepast thema.

Hierdoor heb ik een eenvoudige websiteversie van mijn CV gemaakt.
