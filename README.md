# Travlr Getaways

A shared trip catalog with two interfaces. Visitors browse server-rendered destinations. Staff use an Angular dashboard to add trips and edit the same records. Express and MongoDB provide the API and data store for both.

[Project case study](https://samimdawood.dev/projects/travlr-getaways/) · [API routes](app_api/routes/index.js) · [Angular client](app_admin/src/app) · [Local setup](#run-locally)

| Visitor catalog | Staff dashboard |
| --- | --- |
| [![Public trip cards with destination images and descriptions](assets/trip-listing-page.png)](assets/trip-listing-page.png) | [![Angular dashboard with controls for editing trips](assets/admin-page.png)](assets/admin-page.png) |

<details>
<summary>See the add and edit forms</summary>

| Add a trip | Edit a trip |
| --- | --- |
| [![Form for adding a new destination](assets/add-trip.png)](assets/add-trip.png) | [![Form populated with an existing trip](assets/update-trip.png)](assets/update-trip.png) |

</details>

## Follow an edit through the stack

Suppose a staff member changes the description of Gale Reef, one of the three [sample trips](data/trips.json).

1. The [Angular edit form](app_admin/src/app/edit-trip/edit-trip.ts) uses the [trip data service](app_admin/src/app/services/trip-data.ts) to submit `PUT /api/trips/GALR210214`. An [HTTP interceptor](app_admin/src/app/utils/jwt-interceptor.ts) attaches the current bearer token.
2. The [Express router](app_api/routes/index.js) sends the request through JWT middleware. The [trip controller](app_api/controllers/trips.js) looks up the record by code and updates it through the [Mongoose model](app_api/models/travlr.js).
3. The next time a visitor opens `/travel`, the [server controller](app_server/controllers/travel.js) fetches the catalog from `GET /api/trips`. [Handlebars](app_server/views/travel.hbs) renders the updated description.

The shared API keeps database access in one place. Each client controls how it presents a trip. Angular handles form state and navigation in the browser, while the public page gets fresh data on each request.

## Run locally

Use Node.js 22.12 or later in the 22.x line, or Node.js 24, with npm and a local MongoDB instance. The Angular project includes its CLI. Both clients expect the API on port 3000, and Express allows the Angular origin on port 4200.

> [!IMPORTANT]
> This is a coursework application. Use an isolated development database and disposable test data. The current middleware logs authentication details. Keep the service off public networks and remove that logging before any shared deployment.

### 1. Install the API

```sh
git clone https://github.com/SamimDW/CS465-Fullstack.git
cd CS465-Fullstack
npm ci
```

Start MongoDB locally. The [database module](app_api/models/db.js) uses `mongodb://127.0.0.1/travlr` by default. If you override `DB_HOST`, set it in the shell before launching either process. The server imports the database module before loading dotenv.

### 2. Load sample data if needed

**The seed script deletes all trips in the selected database before inserting the three examples.** Skip this step if you want to keep existing trips. Run it only against a disposable database, from the repository root.

```sh
node app_api/models/seed.js
```

### 3. Start the server and dashboard

Set `JWT_SECRET` in the server’s local environment to a fresh development-only value before testing sign-in. Keep it out of Git. Start the Express server from the root.

```sh
npm start
```

In a second terminal, start the dashboard from the same repository.

```sh
cd app_admin
npm ci
npm start
```

Open the [public catalog](http://localhost:3000/travel), [JSON API](http://localhost:3000/api/trips) or [Angular dashboard](http://localhost:4200/). The sample data contains trips only. Login uses a separate test user.

## API and verification

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/trips` | List trips as JSON |
| GET | `/api/trips/:tripCode` | Return matching trips as an array |
| POST | `/api/register` | Register a user with a name, email and password |
| POST | `/api/login` | Authenticate a user and issue a JWT |
| POST | `/api/trips` | Add a trip through the JWT middleware |
| PUT | `/api/trips/:tripCode` | Update a trip through the JWT middleware |

I used Postman to check API responses and MongoDB Compass to inspect stored documents. To trace the sample data yourself, start with two read-only requests.

```sh
curl http://localhost:3000/api/trips
curl http://localhost:3000/api/trips/GALR210214
```

On a fresh seed, the first response lists three trips and the second contains Gale Reef. To verify an edit, change its description in the dashboard with a test account, repeat the second request and reload `/travel`. A new read checks the saved value independently of the form.

The current scope covers browsing, adding and editing trips. Booking, payments, deletion and staff-specific roles are outside this version.

## Course reflection

I built Travlr Getaways for CS-465, Full Stack Development at Southern New Hampshire University. Working on the same trip in two frontends made the tradeoffs concrete. A server template was enough for the public listing. The dashboard benefited from reusable trip cards, shared services and separate form components. Testing the API independently helped me distinguish a rendering problem from a persistence problem.

[SamimDW on GitHub](https://github.com/SamimDW) · [LinkedIn](https://www.linkedin.com/in/samim-fnu/)
