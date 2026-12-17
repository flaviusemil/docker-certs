# docker-certs

**Local HTTPS for Docker services behind Traefik.** Give a container a rule like
``Host(`whoami.localhost`)`` and docker-certs uses [mkcert](https://github.com/FiloSottile/mkcert)
to issue a certificate for that name. Traefik picks it up through its file provider.

[Quick start](#quick-start) · [Add a service](#add-a-service) · [Configuration](#configuration) · [Docker Hub](https://hub.docker.com/r/flaviusemil/docker-certs)

## Quick start

The [Compose demo](docker-compose.yaml) runs Traefik, docker-certs and a small
HTTP service called whoami. You'll need Docker with Compose, [mkcert](https://github.com/FiloSottile/mkcert#installation)
and free ports **80** and **443**. These commands use a POSIX shell. The
[Dockerfile](Dockerfile) downloads the Linux amd64 build of mkcert.

> [!IMPORTANT]
> Use a trusted development machine. The demo publishes both ports on all interfaces.
> docker-certs can access the [Docker socket](https://docs.docker.com/engine/security/#docker-daemon-attack-surface)
> and read your [CA private key](https://github.com/FiloSottile/mkcert#installation).
> Keep `rootCA-key.pem` private. Other clients only need `rootCA.pem` to trust your CA.

```sh
git clone https://github.com/flaviusemil/docker-certs.git
cd docker-certs
mkcert -install
export CAROOT="$(mkcert -CAROOT)"
mkdir -p certs && touch certs/dynamic.yaml
docker compose up -d --no-build --wait
```

Open [**whoami.localhost**](https://whoami.localhost/) to see the container's
hostname and request headers. The [Traefik dashboard](https://traefik.localhost/dashboard/)
shows both HTTPS routers.

To verify TLS even if your system doesn't resolve `*.localhost`, run this from the same shell.

```sh
curl --resolve whoami.localhost:443:127.0.0.1 \
  --cacert "$CAROOT/rootCA.pem" https://whoami.localhost/
```

Stop the demo with `docker compose down`. Generated certificates stay in `./certs/` for the next run.

## Add a service

Add this example under `services:` in the same Compose file, then run
`docker compose up -d api` and open [api.localhost](https://api.localhost/).

```yaml
  api:
    image: traefik/whoami
    labels:
      traefik.enable: "true"
      traefik.http.routers.api.rule: "Host(`api.localhost`)"
      traefik.http.routers.api.entrypoints: websecure
      traefik.http.routers.api.tls: "true"
```

For multiple names, use ``Host(`api.localhost`) || Host(`v2.localhost`)``.
Keep each term to one backtick-quoted hostname. The label parser splits on `||`
and extracts the text between the first and last backticks in each term.
Combining `Host` with `PathPrefix` in one term can produce an invalid name.

## Configuration

docker-certs scans running containers at startup and listens for Docker events.
It reads `traefik.http.routers.*.rule` labels across the Docker daemon, even on
containers outside this Compose project. If you also use ACME, keep public
hostnames in a separate Traefik file provider configuration to avoid issuing
local certificates for them.

| Setting | Default | What it controls |
| --- | --- | --- |
| `CAROOT` on the host | `~/.local/share/mkcert` | Directory mounted read-only at `/root/rootCerts` in docker-certs. Set it to the output of `mkcert -CAROOT`. |
| `APP_MDNS_PUBLISHING` | `true` | Advertise `.local` services over mDNS until the container stops. The `.localhost` demo works without mDNS. |
| `APP_DEBUG` | `false` | Log Docker event details and mkcert output. |

Set the `APP_*` variables under `services.docker-certs.environment` in Compose.
For `.local` names, multicast and a reachable network address are required.
If discovery fails, point the name at the Traefik host using DNS or your hosts file.

### Generated files

Each hostname gets a certificate and a private key alongside the shared TLS configuration.

```text
certs/
├── dynamic.yaml             # Traefik TLS configuration
├── whoami.localhost.pem     # Server certificate
└── whoami.localhost-key.pem # Server private key
```

The demo mounts `./certs` at `/app/certs` in docker-certs and `/certs` in Traefik.
Keep `dynamic.yaml` dedicated to docker-certs. It rewrites that file when it issues a certificate.

### Troubleshooting

- **Expired certificate** — docker-certs checks certificates on startup and container
  start events. It reuses certificates that verify against the current CA. Run
  `docker compose restart docker-certs` to rescan. There is no renewal timer.
- **Untrusted certificate** — compare `mkcert -CAROOT` with the mount shown by
  `docker compose config`. Check `docker compose logs docker-certs traefik` for errors.
- **Docker reports “client version 1.24 is too old”** — update the demo's Traefik
  image to a release with [Docker API negotiation](https://github.com/traefik/traefik/releases/tag/v3.6.1)
  (v3.6.1 or later), then run `docker compose up -d traefik`.

## Optional Ansible setup

The [playbook](install_mkcert.yaml) can install mkcert and trust a local CA in
place of the manual `mkcert -install` step. With Ansible installed, target the
local machine using the [included inventory](inventory.ini).

```sh
ansible-playbook -i inventory.ini --limit local -K install_mkcert.yaml
```

By default, mkcert creates or reuses the host's own CA. No secrets file is required.
If you already manage this host's CA in [Ansible Vault](https://docs.ansible.com/projects/ansible/latest/vault_guide/index.html),
pass both `ssl_root_cert` and `ssl_root_key` as PEM strings in an encrypted file.
The playbook imports them only when the CA directory is empty. Git and Docker
builds ignore local `secrets.yaml` files.

```sh
ansible-playbook -i inventory.ini --limit local -K --ask-vault-pass \
  -e @secrets.yaml install_mkcert.yaml
```

## Build from source

With Go 1.22 or newer, run `go build .`. To build the image for the demo locally, run
`docker build -t flaviusemil/docker-certs .` before starting Compose.

## License

[BSD 3-Clause](LICENSE) © Flavius Condurache
