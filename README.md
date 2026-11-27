# VeraPelle

E-commerce full-stack di pelletteria artigianale: borse, portafogli, cinture, guanti e accessori in vera pelle.
Progetto sviluppato per il corso di **Piattaforme Software per Applicazioni sul Web (PSW)**.

![Java](https://img.shields.io/badge/Java-23-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4-6DB33F)
![Angular](https://img.shields.io/badge/Angular-19-DD0031)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791)
![Keycloak](https://img.shields.io/badge/Keycloak-26-4D4D4D)

---

## Indice

- [Funzionalità](#funzionalità)
- [Architettura](#architettura)
- [Stack tecnologico](#stack-tecnologico)
- [Struttura del repository](#struttura-del-repository)
- [Modello dei dati](#modello-dei-dati)
- [Gestione della concorrenza](#gestione-della-concorrenza)
- [API REST](#api-rest)
- [Avvio in locale](#avvio-in-locale)
- [Limiti noti e sviluppi futuri](#limiti-noti-e-sviluppi-futuri)

---

## Funzionalità

**Area cliente**
- Catalogo prodotti con filtro per categoria e barra di ricerca con suggerimenti
- Scheda prodotto con varianti colore, galleria immagini e disponibilità per variante
- Carrello utilizzabile anche da utente anonimo, con **merge automatico** nel carrello personale al login
- Checkout con indirizzo di spedizione e pagamento simulato
- Pagina di conferma ordine e storico ordini
- Profilo utente modificabile

**Area amministrazione**
- CRUD prodotti con categorie multiple e varianti colore con stock dedicato
- Upload e gestione delle immagini prodotto
- CRUD categorie e colori
- Gestione utenti

**Autenticazione**
- Login/registrazione delegati a **Keycloak** (OpenID Connect)
- Il backend è un *OAuth2 Resource Server* che valida i JWT emessi da Keycloak
- Ruoli realm e client estratti dal token e mappati su authority Spring (`ROLE_*`)
- Interceptor Angular che allega automaticamente il bearer token alle richieste

---

## Architettura

```
┌──────────────────────┐        OIDC login        ┌──────────────────────┐
│   Angular 19 SPA     │ ───────────────────────▶ │      Keycloak        │
│  localhost:4200      │ ◀─────── JWT ─────────── │   localhost:8081     │
└──────────┬───────────┘                          └──────────┬───────────┘
           │  REST + Bearer JWT                              │ JWKS / issuer
           ▼                                                 │
┌──────────────────────┐                                     │
│  Spring Boot 3.4 API │ ◀───────── validazione token ───────┘
│  localhost:8080      │
└──────────┬───────────┘
           │ JPA / Hibernate
           ▼
┌──────────────────────┐        ┌──────────────────────┐
│     PostgreSQL       │        │  /uploads (immagini) │
│     VeraPelleDB      │        │  filesystem locale   │
└──────────────────────┘        └──────────────────────┘
```

Il backend segue la classica architettura a strati:
`Controller → Service → Repository → Entity`, con **DTO** dedicati per separare il modello di persistenza da ciò che viene esposto via API (es. `ProductDTO` per l'admin, `ProductPublicDTO` per il catalogo pubblico).

---

## Stack tecnologico

| Livello        | Tecnologie |
|----------------|------------|
| Frontend       | Angular 19 (standalone components), TypeScript 5.7, RxJS, SCSS, keycloak-js |
| Backend        | Java 23, Spring Boot 3.4, Spring Web, Spring Data JPA, Spring Security, Bean Validation, Lombok |
| Sicurezza      | Keycloak 26, OAuth2 Resource Server, JWT |
| Persistenza    | PostgreSQL, Hibernate |
| Build          | Maven (wrapper incluso), Angular CLI / npm |

---

## Struttura del repository

```
VeraPelle_PSW/
├── VeraPelle/                         # Backend Spring Boot
│   └── src/main/java/psw/verapelle/
│       ├── config/                    # Bean e configurazione web (risorse statiche /uploads)
│       ├── controller/                # Endpoint REST
│       ├── DTO/                       # Oggetti di trasferimento dati
│       ├── entity/                    # Entità JPA
│       ├── repository/                # Spring Data repository
│       ├── security/                  # SecurityConfig, conversione JWT Keycloak
│       └── service/                   # Logica di business
├── VeraPelle_front_standalone/        # Frontend Angular
│   └── src/app/
│       ├── core/                      # Servizi, modelli, guard, interceptor, header/footer
│       └── features/
│           ├── admin/                 # Console amministrativa (lazy-loaded)
│           ├── cart/                  # Carrello, checkout, conferma ordine
│           ├── home/
│           ├── profilo/
│           └── store/                 # Lista e dettaglio prodotti
├── uploads/                           # Immagini prodotto caricate
└── kcCommand.txt                      # Comandi di avvio Keycloak
```

---

## Modello dei dati

| Entità           | Descrizione |
|------------------|-------------|
| `Customer`       | Utente, sincronizzato con l'identità Keycloak |
| `Product`        | Prodotto, associato a una o più `Category` |
| `ProductVariant` | Combinazione prodotto–`Color` con il proprio `stockQuantity` |
| `ProductImage`   | Immagini associate al prodotto |
| `Cart` / `CartItem` | Carrello del cliente, ogni riga riferisce prodotto e colore scelto |
| `Orders` / `OrderItem` | Ordine con indirizzo di spedizione, righe e prezzo storicizzato |
| `OrderStatus`    | `CREATED`, `PAID`, `DECLINED`, `CANCELLED` |

---

## Gestione della concorrenza

Tutte le entità principali usano **optimistic locking** tramite `@Version`.

Il punto critico è il checkout:

1. Ogni modifica al carrello forza l'incremento della versione (`LockModeType.OPTIMISTIC_FORCE_INCREMENT`).
2. Il client invia al checkout la `cartVersion` che ha visualizzato.
3. Se la versione sul DB non coincide (carrello modificato da un'altra scheda/sessione), il server risponde **`409 Conflict`** e l'utente deve ricaricare il carrello.
4. A pagamento approvato, lo stock viene decrementato sulle singole `ProductVariant`, anch'esse versionate: due acquisti concorrenti sull'ultima unità non possono andare entrambi a buon fine.

In questo modo l'utente paga esattamente ciò che ha visto, e lo stock non può andare in negativo.

---

## API REST

Base URL: `http://localhost:8080/api`. Gli endpoint che contengono `/auth/` o `/admin/` richiedono un JWT valido.

| Area | Metodo | Endpoint | Descrizione |
|------|--------|----------|-------------|
| Catalogo | `GET` | `/products` | Lista prodotti pubblici |
| | `GET` | `/products/{id}` | Dettaglio prodotto |
| | `GET` | `/products/suggestions` | Suggerimenti per la ricerca |
| | `GET` | `/categories` | Lista categorie |
| Carrello | `GET` | `/cart` | Carrello corrente |
| | `POST` | `/cart/items` | Aggiunge un articolo |
| | `PUT` | `/cart/items/{itemId}` | Aggiorna la quantità |
| | `DELETE` | `/cart/items/{itemId}` | Rimuove un articolo |
| | `DELETE` | `/cart` | Svuota il carrello |
| | `POST` | `/cart/auth/merge` | Unisce il carrello anonimo a quello dell'utente |
| Cliente | `POST` | `/customer/auth/register` | Registra il cliente dopo il primo login |
| | `GET` / `PUT` | `/customer/auth/me` | Legge / aggiorna il profilo |
| Ordini | `POST` | `/auth/orders` | Crea l'ordine (checkout) |
| | `GET` | `/auth/orders` | Storico ordini |
| | `GET` | `/auth/orders/{orderId}` | Dettaglio ordine |
| Admin | `GET` `POST` `PUT` `DELETE` | `/admin/products[/{id}]` | Gestione prodotti |
| | `GET` `POST` `DELETE` | `/admin/products/{productId}/images[/{imageId}]` | Gestione immagini |
| | `GET` `POST` `PUT` `DELETE` | `/admin/colors[/{id}]` | Gestione colori |
| | `GET` `POST` `PUT` `DELETE` | `/categories/admin/...` | Gestione categorie |
| | `GET` `PUT` `DELETE` | `/admin/auth/users[/{id}]` | Gestione utenti |

---

## Avvio in locale

### Prerequisiti

- JDK 23
- Node.js 20+ e npm
- PostgreSQL
- Keycloak 26.x

### 1. Database

```sql
CREATE DATABASE "VeraPelleDB";
```

Lo schema viene generato automaticamente da Hibernate (`ddl-auto: update`).

### 2. Keycloak

Avviare Keycloak sulla porta **8081**:

```bash
bin/kc.sh start-dev --http-port=8081
```

Configurare dalla console di amministrazione:

- Realm: `ProgettoPSW_PelleVera`
- Client: `pelle-vera-api` (public client, redirect URI `http://localhost:4200/*`, web origin `http://localhost:4200`)
- Un ruolo amministratore da assegnare agli utenti admin

### 3. Backend

Verificare in `VeraPelle/src/main/resources/application.yml` le credenziali del database e il percorso `app.uploads.dir`, poi:

```bash
cd VeraPelle
./mvnw spring-boot:run
```

L'API sarà disponibile su `http://localhost:8080`.

### 4. Frontend

```bash
cd VeraPelle_front_standalone
npm install
npm start
```

L'applicazione sarà disponibile su `http://localhost:4200`.

---

## Limiti noti e sviluppi futuri

- **Pagamento simulato**: il checkout usa uno stub; il passo successivo è l'integrazione con un provider reale (es. Stripe) tramite webhook.
- **Autorizzazione per ruolo lato backend**: oggi gli endpoint `/admin/**` richiedono autenticazione, ma il controllo sul ruolo amministratore va reso esplicito con `@PreAuthorize("hasRole(...)")` o con una regola dedicata nella `SecurityFilterChain`.
- **Configurazione esternalizzata**: credenziali DB e percorso upload sono in `application.yml`; vanno spostati in variabili d'ambiente o profili Spring.
- **Storage immagini**: attualmente su filesystem locale; in produzione andrebbe usato un object storage (S3 o equivalente).
- **Test**: la copertura automatica è minima; servono test d'integrazione sul flusso carrello → ordine, in particolare sui casi di conflitto di versione.
- **Containerizzazione**: un `docker-compose` con PostgreSQL, Keycloak e backend renderebbe l'avvio riproducibile con un solo comando.

---

## Autore

**Mario Costabile** — [GitHub](https://github.com/mariocostabile)
