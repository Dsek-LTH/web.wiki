Welcome to the wiki! These pages contain more in-depth information about how to contribute to the project and some information about the design philosophy that shapes it.

# Dump from old README
### Setup `.env.local`

Copy .env into .env.local

- Override `DATABASE_URL` if you do not use the same names and ports as below
- Insert `KEYCLOAK_CLIENT_SECRET` (secret)
- Insert `MINIO_ROOT_USER` and `MINIO_ROOT_PASSWORD`
### Create a local database

We use PostgreSQL 14. Use whatever method you like to do this, below is an example script you can run (all you need is docker) to setup a database called "dwww_web" on port 5432.

```bash
docker compose up
```
### MINIO (File system)

This project uses the minio sandbox instance hosted on our servers, contact an admin to receive an access token
### Building

To create a production version of your app:

```bash
pnpm build
```
You can preview the production build with `pnpm preview`.

> To deploy your app, you may need to install an [adapter](https://kit.svelte.dev/docs/adapters) for your target environment.
