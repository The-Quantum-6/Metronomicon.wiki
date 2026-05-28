Alle møtte opp, Jørgen er sen


Hjemmeleksen til i dag:
-Bestemme MVP? Hvis alle tenker over hva vi burde prioritere/starte med(helt konkret), så kan vi samles og se om vi har tenkt likt
-Alle lager et stort komplett sett med dummy-data for ETT fag hver. Så ser vi hva vi i praksis kommer over at trengs i datamodellen(fake real life test)

Søker domene, metronomicon er tatt.

Plan:
-Gå gjennom hjemmelekser
-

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
