# PANW AI Red Teaming — Network Channel Client (Docker)

> [!WARNING]
> **Deprecated.** Palo Alto Networks now ships an official Docker Compose install for the Network Channel client (multi-arch, hardened, adapter sidecar included). This repository is no longer maintained and will be archived.
>
> - Docs: [Network Channels management](https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/network-channels/networks-channels-management)
> - Portal: [Strata Cloud Manager → AI Red Teaming → Network Channels](https://stratacloudmanager.paloaltonetworks.com/ai-security/red-teaming/configurations/network-channels), pick **Docker Compose**
>
> See [Migrating to the official install](#migrating-to-the-official-install).

## Migrating to the official install

Run from the directory where this script installed the client:

1. Stop the old client: `docker compose down`
2. In the portal, open your channel's **Docker Compose** setup and run the `docker login` command it shows (requires Docker Compose v2.35+).
3. Keep your `.env`. Its `CLIENT_ID`, `CLIENT_SECRET` and `CHANNEL_ID` are what the official compose reads; other keys are ignored.
4. Start the client with the `docker compose -f oci://… up -d -y` command copied from the portal.
5. Check the logs for `Connected to the server`, or click **Validate Channel** in the portal.
6. Remove the files this script generated. The backups hold old secrets:
   ```bash
   rm -f docker-compose.yml .env.runtime .env.runtime.bak docker-compose.yml.bak .env.old
   ```

---

A [Network Channel](https://docs.paloaltonetworks.com/ai-runtime-security/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/network-channels) lets Prisma AIRS AI Red Teaming reach your internal AI endpoints without opening inbound ports or changing firewall rules. The client is a lightweight daemon that runs in your infrastructure: it opens an outbound WebSocket to the AI Red Teaming servers and relays scan traffic to your targets.

This is a one-command Docker Compose install of that client. No Kubernetes, no Helm. Runs on any server with Docker (EC2, VM, bare metal).

![Demo](demo.svg)

## Install

```bash
curl -fLO https://github.com/PaloAltoNetworks/ai-redteam-network-client-docker/releases/latest/download/setup-panw-network-client.sh
chmod +x setup-panw-network-client.sh
./setup-panw-network-client.sh
```

Prompts for **region**, **Client ID**, **Client Secret**. Everything else auto-discovered (TSG ID, registry credentials, image, channel).

Verify: `./setup-panw-network-client.sh --validate` — expect `Connected to the server`.

Releases ship with a Sigstore build-provenance attestation, and cloning from source is covered in the [Reference](docs/reference.md).

## Docs

- **[Reference](docs/reference.md)** — CLI modes, tunables, security, operations, K8s migration
- **Troubleshooting** — run `./setup-panw-network-client.sh --diagnose`
