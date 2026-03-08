# Email Aggregator — Ark Node Module

> Unified inbox — aggregate Gmail, Yahoo, Outlook and any IMAP account

**Icon:** ✉️  
**Version:** 1.0.0  
**Author:** ArkNodeOS

## Installation

Install via the Ark Node dashboard or CLI:

```bash
ark install email
```

Or from the registry directly:

```bash
ark install https://github.com/ArkNodeOS/module-email
```

## What it does

Unified inbox — aggregate Gmail, Yahoo, Outlook and any IMAP account.

This module integrates with the Ark Node platform to provide a self-hosted `email` service on your personal server.

## Permissions Required

```json
["network", "storage"]
```

## API Routes

See `src/index.ts` for all available routes. All routes are served under `/modules/email/`.

## Development

```bash
# Clone ark-node-core for local dev
git clone https://github.com/ArkNodeOS/ark-node-core
cd ark-node-core
npm install

# Run tests for this module
node --experimental-strip-types --test tests/apps/email.test.ts
```

## Contributing

Open issues or PRs at [ArkNodeOS/module-email](https://github.com/ArkNodeOS/module-email).  
For platform issues, visit [ArkNodeOS/ark-node-core](https://github.com/ArkNodeOS/ark-node-core).

## License

MIT © ArkNodeOS
