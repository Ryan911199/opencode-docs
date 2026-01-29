# Email Service

## Commands
- Run Dev: `npm run dev`
- Build: `npm run build`
- Start Prod: `npm run start`
- DB Setup: `npm run db:setup`
- Create Key: `npm run db:create-key`
- Cleanup: `npm run cleanup`
- Reindex Search: `npm run search:reindex`
- Check DNS: `./scripts/check-dns.sh`

## Tech Stack
- TypeScript, Node.js 20+
- Express.js
- smtp-server, mailparser, nodemailer
- Appwrite (dedicated `email-service` project)
- Meilisearch (optional)
- Docker

## Architecture
- **Inbound:** SMTP (25) -> Parser -> Storage/Webhook
- **Outbound:** API (3011) -> Auth -> Sender (DKIM) -> Direct/Relay
- **Relay:** SMTP (587) -> Auth -> Sender (for internal services)
- **Storage:** Appwrite (metadata), Filesystem (attachments)

## Guidelines
- Use `src/config.ts` for configuration.
- Follow `src/` directory structure (smtp, sender, parser, api, storage).
- Use `npm run db:create-key` for new API keys.
- DNS `mail.firefetch.org` must be proxied through Cloudflare.
