# Enable HTTPS

to enable integrated HTTPS for the UI modify the `nuxt.config.js` file located in `[instDir]/bin/` of the installation.
You need to uncomment the some lines at the beginning of the file.

```javascript
[...]

import path from 'path'
import fs from 'fs'

[...]

export default {
  [...]
  server: {
    [...]
    https: {
      key: fs.readFileSync(path.resolve(__dirname, 'server.key')),
      cert: fs.readFileSync(path.resolve(__dirname, 'server.crt'))
    }
  },
  [...]
}
```

Now you can place the `server.key` and `server.crt` file next to the `nuxt.config.js` file.

To generate new SSL Certificates use openssl.

Alternatively you can copy the certificate from the REST Server, this will be generated at the first launch and is Unique for every installation (or you copy it to some migrated host). You can find the files in the data root of you REST Server (e.g. `[instDir]/data/`) named `cert.key` and `cert.crt`.

You have the possibility to move or to copy the file into the UI Server, at a service restart the REST Server will create a new Certificate signed by the ca when missing.