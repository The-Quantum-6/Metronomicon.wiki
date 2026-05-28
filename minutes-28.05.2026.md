Alle møtte opp, Jørgen er sen


Hjemmeleksen til i dag:
-Bestemme MVP? Hvis alle tenker over hva vi burde prioritere/starte med(helt konkret), så kan vi samles og se om vi har tenkt likt
-Alle lager et stort komplett sett med dummy-data for ETT fag hver. Så ser vi hva vi i praksis kommer over at trengs i datamodellen(fake real life test)

Søker domene, metronomicon er tatt.

Plan:
-Gå gjennom hjemmelekser, MVP
-Planlegge struktur

MVP:
-Hjemmeside (Forside med fagliste)
-Fagside (kun view fagdata for generell bruker)
-Admin side (/admin/falgliste får opp tekstboks som lagres/redigeres som html i database)
-Enkel Backend (og SQL), CRUD, JSON
-Testing (enhetstesting)
-OAuth + JWT + Refrsh(lib)
-Root user (første log in blir root)
-Log in (Feide, sette opp våre mailer som tillate admin i starten)
-Enkle roller (Admin og root)
-Database migrations

(Gikk gjennom alles MVP notater, eliminerte, og la til notater om hva vi mente hvert punkt innebærer)

-bruke docker compose

Oversetter MVP til funksjonaliteter:
Frontend:
-Home(Liste)
-Fag
-CRUD (admin)
-Login
-JWT Verify

DB:
-Bruker (ID, rolle)
-Fag(ID, HTML)

Backend:
-feide OAuth+JWT+Refresh
-SQL
-migrations
-CRUD

Github CI:
-Testing
-Deployment(secrets)

Har satt opp Kanban board på Github
Conventional commits melding struktur: Kategori(scope)!:___

Struktur:
-Lage skjelett sammen
Tjenster:
-Docker + NGINX + Caddy grunnet: Caddy moderne versjon av NGINX, for HTTPS må du vanligvis sette opp manuelt, men Caddy gjør det automatisk uten setup. Skal Caddy sende med /api til backend? 
-Backend: PostreSQL, Rust (Rust er up and comming, effektivt, ), SQLX (), AXUM 
-Frontend: Pure React + Vite + TypeScript (God støtte til Tailwind), og kanskje Next.js senere. Grunnet: tidligere erafaring av Jørgen. Vi får backend med React, Next.js hpndtere HTML, CSS, JS, men også JWT, SSR. Istedenfor å bruke typ Vit, for får ikke server side rendering eller admin verifification på frontend-siden, vil også bruke for er et kodesrpåk som gir større forståelse for hva du gjør for læring. Starte med react, konvertere og bruke next senere når vi har dypere froståelse for React, og for senere funksjoner
Tailwind + Aksel.
-Docker Hub Deployment, simpel, lett å velge/justere, men skjer også automatisk med dev, krypterer secrets, koblet med secrets og githbs egne secret system, har full kontroll selv og må forstå mer/lære. Tenker å legge det inn i eget repo, separerer og holder selve prosjektet mer clean

Sette opp github og branches
Sette opp kanban.

Vi setter opp frontend skjelett, Docker, Backend med tilkobling sammen.
Ser når vi setter opp av vi trenger NGINX for Dockerfile, så har både Caddy og NGINX.

Diskuterer 3 eller 1 Docker Compose filer. Argumentasjon for 3: Hva er best for testing, Backend Candidate og Frontend Candidate bør testes og runnes for samme versjon. Ønsker mulighet for å teste frontend, backend og samlet som tre seperate? Lage èn som bare bygger Alt, med mulighet for å bruke flere compose i framtiden hvis det er bedre.
Compose problemer: Kan ikke hardkode url til backend inn i frontend, en url når programmere vs deploye, prøvde to ulike hosts per, MEN Vite blocker å få inn ting utenfra, så Må kjøre backend og frontend med proxy som sender mellom.





