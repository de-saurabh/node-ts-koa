# Node TS Koa

A minimal boilerplate for a [Koa](https://koajs.com) server written in TypeScript, with a layered controller / service / route structure.

## Includes

- Koa with `koa-router`, `koa-bodyparser`, `koa-json` and `koa-logger`
- One example endpoint: `GET /hello-user`
- Controller → service layout under `src/`

## Getting started

```bash
npm install
npx tsc
node dist/server.js
```

The server listens on http://localhost:3000.

## Structure

```
src/
  server.ts        App setup and middleware
  routes/          Route definitions
  controllers/     Request handlers
  services/        Business logic
```
