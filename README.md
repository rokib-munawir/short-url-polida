# Ringkas URL Polida

## Deployment

This project uses Astro's Node adapter in standalone mode. Deploy it to a Node.js
host with Node.js 22.12 or newer:

```sh
npm ci
npm run db:migrate
npm run build
npm start
```

Set these environment variables in the hosting provider before starting the
application:

- `DATABASE_URL`: MySQL connection URL for the production database.
- `BETTER_AUTH_SECRET`: a long, random secret used to sign authentication data.
- `BETTER_AUTH_URL`: the public origin of this deployment, such as
  `https://links.example.com`.

The migration command applies the SQL files in `src/db/migrations` to the
configured production database. Run it before serving traffic. Configure
`SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, and `MAIL_FROM` as well
if verification emails should be delivered.
