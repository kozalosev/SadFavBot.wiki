External Сomponents
===================
![DeploymentDiagram](https://user-images.githubusercontent.com/25857981/230764336-87397a05-2ef8-4060-a12e-3cb947fcebf9.svg)

The bot requires the following infrastructure components, which can be run in containers using Docker Compose, to work:
* PostgreSQL database;
* Redis as a fast KV storage with TTL support to persist the command states temporary;
* Reverse proxy to manage certificates and decrypt TLS traffic into plain HTTP ([nginx-proxy](https://github.com/nginx-proxy/nginx-proxy) with [acme-companion](https://github.com/nginx-proxy/acme-companion) are pretty well for this);
* _(optional)_ Prometheus to scrape and view metrics. 