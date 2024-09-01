## Requirements
 - NodeJS 20.9.0 (or probably anything 20+, but everything is pinned to 20.9.0)
 - NPM (shoud be installed with NodeJS)

## Initial setup

1. Clone the repo
2. Install dependencies
   - Go to `shared`, run `npm install`
   - Go to `client`, run `npm install`
   - Go to `server`, run `npm install`
3. Go to `server` and run `npm run all` to start local development server

## Changing configuration

Server configuration is located at `server/.env` but that's a commited file with default development settings, you should instead create a new `server/.env.local` file and do your changes there, that file is loaded before `.env` and is ignored by git.
