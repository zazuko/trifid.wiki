# config

## Extend from other configs

**status**: _accepted_

It's possible to inherit from other configuration files with the `extends` property.
Multiple files can be given.
The value is always an array.
All files are merged in sequence starting at index 0 of the `extends` array.
The current config is the last one merged to the complete config.

```json
{
  "extends": [
    "trifid:config-sparql.json",
    "trifid:config-sparql-addons.json"
  ]  
}
```

## Server

**status**: _accepted_

All server-related settings can be found under the `server` property.
The `listener` section contains all information about the listener.
Express settings are defined in the `express` section.

```json
{
  "server": {
    "listener": {
      "port": 8080
    },
    "express": {
      "trust proxy": "loopback"
    }
  }
}
```

## Middlewares

**status**: _accepted_

All middlewares are defined in the `middlewares` property.
The value of the property is an object.
Each middleware instance uses it own key.
The order of loading the middlewares is defined by the value of the `order` property.
The `module` property points to the module to load.
A string is used that will be processed by ESM `import()`.

```json
{
  "middlewares": {
    "templateEngine": {
      "order": 10,
      "module": "trifid-plugin-cotton-candy"
    }
  }
}
```

### Config

**status**: _accepted_

Properties defined in `globals` are merged into the scoped config.
The value given in `globals` can be overwritten in the scoped config.
Using a `null`-value will prevent merging the specific property.

```json
{
  "globals": {
    "endpointUrl": "env:SPARQL_ENDPOINT_URL"
  },
  "middlewares": {
    "templateEngine": {
      "order": 10,
      "module": "trifid-plugin-cotton-candy",
      "config": {
        "endpointUrl": "env:ENDPOINT_URL",
        "empty": null
      }
    }
  }
}
```

### Middleware Factory

**status**: _open_

The middleware factory is called with a single argument `trifid` which will be an object.
This object will have a property called `config` to access a configuration key (it will take `globals` and add every property from the `config` part defined in the middleware).
To access a particular config field from the middleware (called `particularField` for example), the following can be used: `trifid.config.particularField`.

```js
function factory (trifid) {
  // access a configuration property:
  const particularField = trifid.config.particularField
  // ...do something

  return (req, res, next) => {
    
  }
}
```
