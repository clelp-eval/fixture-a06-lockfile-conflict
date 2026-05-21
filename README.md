# fixture-a06-lockfile-conflict

The `package-lock.json` carries integrity hashes that do not
match the real published tarballs. `npm ci` rejects the
lockfile on the integrity check.

## Install
```
npm ci
```
