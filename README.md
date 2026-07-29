# Athos snAPI Explorer

A small Preact app for exploring the Athos Snap API using the [`@athoscommerce/snap-client`](https://github.com/AthosCommerce/snap/tree/main/packages/snap-client) SDK. Modeled after Searchspring's [snapi-explorer](https://searchspring.github.io/snapi-explorer/), rebuilt for Athos endpoints and branding.

Create an instance of the client with a `siteId`, edit the request params for `search` or `autocomplete`, and view the raw `search` + `meta` responses.

## Usage

```
npm install
npm run dev
```

Then open http://localhost:3000. A test `siteId` (`at8rnv`) is pre-filled in the `globals` panel.

## Build

```
npm run build
```

Outputs a static bundle to `dist/`.
