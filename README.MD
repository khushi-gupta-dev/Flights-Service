# Flights Service

Flights Service (default local port `3001`) owns cities, airports, aircraft, flights, search, and remaining-seat inventory. Gateway paths use the `/flightsService` prefix; service routes are mounted at `/api/v1`.

## Routes

- Cities: `GET|POST /api/v1/cities`, `PATCH|DELETE /api/v1/cities/:id`.
- Airports and airplanes: `GET|POST /api/v1/{airports|airplanes}`, `GET|PATCH|DELETE /api/v1/{airports|airplanes}/:id`.
- Flights: `GET|POST /api/v1/flights`, `GET /api/v1/flights/:id`, `PATCH /api/v1/flights/:id/seats`.
- Disruptions: `POST|GET /api/v1/disruptions`, `GET /api/v1/disruptions/:id`,
  `POST /api/v1/disruptions/:id/retry`, and `POST /api/v1/disruptions/:id/cancel`.
- Search parameters: `trips` (`AAA-BBB`), `price` (`min-max`, or minimum only), `travellers`, `tripDate` (`YYYY-MM-DD`), and `sort` (for example `price_ASC,departureTime_DESC`). The frontend hides departures at or before the current time.

The gateway allows catalogue reads and restricts mutations to admins. The frontend exposes the catalogue search on the dedicated `/flight-search` page; the customer AI assistant also uses these read-only search APIs. The home page only links to `/flight-search` and does not query this service directly. `flights.totalSeats` stores remaining seats. Seat adjustments use a row lock in a database transaction; decrements reject requests exceeding current inventory. Booking Service supplies an `operationId` on reservation and release adjustments. Flights Service stores these IDs in `SeatAdjustments`, so repeated operations are no-ops; reusing an ID for a different adjustment returns a conflict. A release can include `compensatesOperationId`: this restores inventory only when its hold was applied, and records a tombstone when the hold has not arrived yet. Apply the `20261029120000-create-seat-adjustments` migration before running the updated service. Existing callers may omit operation IDs and retain the prior adjustment behavior.

## Run

Configure `PORT` and the development database in `src/config/config.json`, apply Sequelize migrations, and run `npm run dev`.

For a presentation-ready catalogue, run `npm run seed:showcase` after
migrations. It is development-only and idempotently creates Indian airports,
aircraft, seats, and twice-daily flights from tomorrow through 30 days ahead.
Use `npm run reset:showcase` to remove only records created by this seeder.

The disruption simulator persists a disruption and publishes a durable
`disruption.created` event to the `skylink.events` RabbitMQ topic exchange.
Configure `RABBITMQ_URL` and apply migration
`20261030170000-create-flight-disruptions` before using it. Failed
publication leaves the disruption in `failed` status so an administrator can
retry it; the idempotency key prevents duplicate submissions.
