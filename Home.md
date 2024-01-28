Welcome to the wiki! These pages contain more in-depth information about how to contribute to the project and some information about the design philosophy that shapes it.

# FAQ
## What is there a folder named `[[lang=lang]]`?
Not yet answered.

## `Cannot stringify POJOs with symbolic keys`
Add `.then(translated)` to your Prisma query.

## How do I setup `.env.local`?

Copy .env into .env.local

- Override `DATABASE_URL` if you do not use the same names and ports as below
- Insert `KEYCLOAK_CLIENT_SECRET` (secret)
- Insert `MINIO_ROOT_USER` and `MINIO_ROOT_PASSWORD`

## How do I create a local database?

We use PostgreSQL 14. Use whatever method you like to do this, below is an example script you can run (all you need is docker) to setup a database called "dwww_web" on port 5432.

```bash
docker compose up
```

## What is MinIO file storage?

This project uses the minio sandbox instance hosted on our servers, contact an admin to receive an access token

## How do I build the project?

To create a production version of your app:

```bash
pnpm build
```
You can preview the production build with `pnpm preview`.

> To deploy your app, you may need to install an [adapter](https://kit.svelte.dev/docs/adapters) for your target environment.
