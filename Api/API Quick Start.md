### `api` Quick Start

_Follow these steps to get started with running the `api` package!_

**Preresquites**
This guide assumes you have already:

- Cloned the Repo
- Setup `yarn` and installed packages.

**Main Guide**

1. Install Redis Server
2. Populate `.env` files in `packages/web` and `packages/api`
   - If you used a custom port for redis, make sure to modify `OASIS_API_REDIS_URL`, otherwise leave it at it's default.
   - `OASIS_API_GITHUB_CLIENT_*` are obtainable from making a [Github OAuth developer application](https://docs.github.com/en/developers/apps/creating-an-oauth-app).
   - If running locally, `OASIS_API_GITHUB_CALLBACK_URL` is probably `http://localhost:3000/api/auth/github/callback`, but this can depnd on your setup.
3. Copy `packages/api/src/ormconfig.example.ts` to `packages/api/src/ormconfig.ts`
   - In this file you will need to replace `<path-to-sqlite-file>` with a `.sqlite` file, such as `db.sqlite` (this file will be created, it doesn't have to be an existing DB, it just needs a name).
4. You're set! You can now run the Oasis API locally!
