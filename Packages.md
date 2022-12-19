## Main packages

> Note: `trifid` package is not up-to-date ; this will be done after all main plugins and handlers are ready.

Those are the main packages for Trifid:

- [`trifid`](https://github.com/zazuko/trifid)

- [`trifid-core`](https://github.com/zazuko/trifid-core)

The idea is that [`trifid`](https://github.com/zazuko/trifid) includes [`trifid-core`](https://github.com/zazuko/trifid-core) and some of the most-used Trifid plugins.

## Handlers

Trifid handlers provide a way to get some data, for example from a file or from a SPARQL endpoint.

Here is the list of the handlers that we provide:

- [`trifid-handler-fetch`](https://github.com/zazuko/trifid-handler-fetch)
- [`trifid-handler-sparql`](https://github.com/zazuko/trifid-handler-sparql)

They are all supporting the new configuration system.

## Plugins

Here is the list of plugins that supports the new configuration system:

- [`trifid-plugin-yasgui`](https://github.com/zazuko/trifid-plugin-yasgui)
- [`trifid-plugin-sparql-proxy`](https://github.com/zazuko/trifid-plugin-sparql-proxy)
- [`trifid-plugin-ckan`](https://github.com/zazuko/trifid-plugin-ckan)

Here is the list of the plugins that currently do not support the new configuration system:

- [`trifid-plugin-graph-explorer`](https://github.com/zazuko/trifid-plugin-graph-explorer)
- [`trifid-plugin-spex`](https://github.com/zazuko/trifid-plugin-spex)

## Deprecated

Those plugins will be deprecated with the new `trifid-core` version:

- [`trifid-renderer-simple`](https://github.com/zazuko/trifid-renderer-simple), replaced by [trifid-renderer-entity](https://github.com/zazuko/trifid-renderer-entity)
- [`trifid-plugin-renderer`](https://github.com/zazuko/trifid-plugin-renderer), replaced by [trifid-renderer-entity](https://github.com/zazuko/trifid-renderer-entity)
- [`trifid-handler-file`](https://github.com/zazuko/trifid-handler-file), replaced by [`trifid-handler-fetch`](https://github.com/zazuko/trifid-handler-fetch)
- [`trifid-handler-fs`](https://github.com/zazuko/trifid-handler-fs), replaced by [`trifid-handler-fetch`](https://github.com/zazuko/trifid-handler-fetch)
- [`trifid-plugin-i18n`](https://github.com/zazuko/trifid-plugin-i18n), will be included in [`trifid-core`](https://github.com/zazuko/trifid-core)

Those plugins are not maintained and will not be updated to support the new configuration system:

- [`trifid-plugin-hydra-box`](https://github.com/zazuko/trifid-plugin-hydra-box)
- [`trifid-plugin-markdown`](https://github.com/zazuko/trifid-plugin-markdown)