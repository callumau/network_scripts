# Network Scripts

Collection of network testing and troubleshooting tools.

## Scripts

### `http/`

| Script | Purpose |
|--------|---------|
| `eches` | Raw ECH (Encrypted Client Hello) blocking test. Sends TLS 1.3 ClientHello with ECH extension via raw TCP socket using ephemeral keypair. Detects middleboxes that block/drop ECH. Supports proper ECH, GREASE ECH, and baseline (no ECH) modes. |
