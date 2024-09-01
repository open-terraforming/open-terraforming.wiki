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

## Coding style

All projects have ESLint setup so you should use ESlint plugin for whatever IDE/Editor you're using. Do not use Prettier extensions, Prettier is intergated into ESLint.

If you're in doubt, try to take inspiration from existing files, whatever is most common will be accepted in PR. Basic checks are hopefully implemented in the ESLint config.
