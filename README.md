## Summary

This is a template for using [Apache](https://httpd.apache.org) with Docker.

## Setup

Use this template, or optionally, just copy the `docker-compose.yml` file into your existing project directory.

Configure `docker-compose.yml` as required.

Current defaults are;
* Put all files that you want to serve in `htdocs`

To run the server, execute the following command.

```sh
docker compose up
```

You can access your site on `localhost:8080`

## TODO

Manage configurations if necessary
