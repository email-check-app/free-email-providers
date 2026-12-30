# Free email providers

[![npm version](https://img.shields.io/npm/v/@emailcheck/free-email-providers)](https://www.npmjs.com/package/@emailcheck/free-email-providers)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE.md)

A list of about 96,000 domains of free email providers, as one JSON array. Use it to tell personal addresses from business ones.

Temporary-mail domains are in this list too. To treat those differently, check [disposable-email-providers](https://github.com/email-check-app/disposable-email-providers) first.

## Use it

```bash
npm install @emailcheck/free-email-providers
```

### JavaScript

```javascript
const domains = new Set(require('@emailcheck/free-email-providers'));

function isFree(email) {
  return domains.has(email.split('@').pop().toLowerCase());
}

isFree('user@gmail.com'); // true
```

In an ES module: `import list from '@emailcheck/free-email-providers' with { type: 'json' }`.

### Python

```python
import json

with open('free-email-providers.json') as f:
    domains = set(json.load(f))

def is_free(email):
    return email.rsplit('@', 1)[-1].lower() in domains
```

## Contribute

Add or remove domains in `free-email-providers.json`, keep the list sorted, and run `npm test`: it checks that every entry is one
lowercase domain and appears once. A change that raises the version in `package.json` is published to npm when it reaches
`master`.

## Related

- [email-validator-js](https://github.com/email-check-app/email-validator-js): email validation with both lists built in
- [disposable-email-providers](https://github.com/email-check-app/disposable-email-providers)
- [email-check.app](https://email-check.app): email validation as a service
