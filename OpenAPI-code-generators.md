# Design Considerations

Each generator has a few main parts:

- CLI command module (see [yargs docs](https://yargs.js.org/docs/#api-reference-commandmodule) for more details), which should be located in `src/command.ts`. It is used by `@fresha/openapi-codegen-cli` to run a generator from command line
- 
- root generator, usually located in `part` subfolder

# Existing OpenAPI generators

- server-side
  - Elixir / Phoenix. [project](), [wiki]()
  - NestJS. [project](), [wiki]()
  - mock server, based on Mirage.js. [project](), [wiki]()
- client-side
  - Fresha client library. [project](https://github.com/fresha/api-tools/tree/main/packages/openapi-codegen-client-fresha), [wiki](OpenAPI-codegen---Fresha-API-client)
  - fetch() API. [project](https://github.com/fresha/api-tools/tree/main/packages/openapi-codegen-client-fetch), [wiki](OpenAPI-codegen---fetch-client)
