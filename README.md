# Portfolio Website

Personal portfolio site, self-hosted on a Debian server and served at **https://rollot.dev**.

Built with plain HTML, CSS, and JavaScript (including some animations), served by nginx in Docker, and published to the internet through a named Cloudflare Tunnel. There's no router configuration or open inbound port. The site originally ran on GitHub Pages before moving here.

## How it works

```
Browser → Cloudflare (rollot.dev) → Cloudflare Tunnel → cloudflared container → nginx (web) container
```

| Service | Role |
|---|---|
| `web` | nginx serving the static site, configured by `nginx.conf` |
| `cloudflared` | Outbound-only named tunnel that connects the server to Cloudflare using `TUNNEL_TOKEN` |

## Project structure

```
portfolio-website/
├── index.html           # site entry point
├── static/              # site assets (CSS, JS, images)
├── contents/            # additional site content
├── nginx.conf           # nginx configuration
├── docker-compose.yml   # web + cloudflared services
├── .env.example         # template for secrets
├── .env                 # your real secrets (git-ignored, never committed)
├── .gitignore
├── LICENSE
└── README.md
```

## Requirements

- A Linux server with Docker Engine and the Docker Compose plugin
- Your user in the `docker` group: `sudo usermod -aG docker $USER`, then log out and back in
- A domain managed in Cloudflare
- A Cloudflare account with a named tunnel (free)

## Setup

**1. Clone the repo**

```bash
git clone git@github.com:tylerrollo/portfolio-website.git
cd portfolio-website
```

**2. Create a named tunnel in Cloudflare**

1. Open the Cloudflare dashboard, go to **Zero Trust → Networks → Tunnels**, and click **Create a tunnel**.
2. Choose **Cloudflared**, name the tunnel, and copy the **token** it shows.
3. Under **Public Hostname**, add your domain (`rollot.dev`) and set the service to `http://web:80`. Use the `web` service name and nginx's internal port from `docker-compose.yml`. Don't use `localhost`, because cloudflared runs in its own container.

**3. Create your `.env`**

```bash
cp .env.example .env
chmod 600 .env
nano .env
```

`.env.example`:

```bash
TUNNEL_TOKEN=CHANGE_ME
```

Paste the full token in place of `CHANGE_ME`.

**4. Start the site**

```bash
docker compose up -d
docker compose ps
```

**5. Verify**

```bash
docker compose logs cloudflared | grep -iE 'registered|error|failed' | tail
```

Look for `Registered tunnel connection` lines. In the Cloudflare dashboard, the tunnel should show **Healthy**. Then open your domain in a browser.

## Updating the site

```bash
git pull
docker compose up -d
```

If the site files are bind-mounted into nginx, changes appear after a browser refresh. If they're built into an image, use `docker compose up -d --build` instead.

## Common commands

```bash
docker compose up -d              # start or apply changes
docker compose ps                 # check status
docker compose logs -f web        # follow nginx logs
docker compose logs -f cloudflared
docker compose stop               # stop, keep containers
docker compose down               # remove containers and network
```

## Troubleshooting

| Problem | Fix |
|---|---|
| Domain returns **502** or **1033** | The tunnel's public hostname service URL is wrong. It must point to the nginx container by service name and internal port, for example `http://web:80` |
| Tunnel shows **Unauthorized** or **Invalid token** | `TUNNEL_TOKEN` in `.env` is wrong or truncated. Re-copy it from the Cloudflare dashboard |
| Tunnel is healthy but shows old content | Browser or Cloudflare cache. Try a private window or purge the cache in Cloudflare |
| `permission denied ... docker.sock` | Add your user to the `docker` group and log in again |
| Site not loading at all | Check `docker compose ps` and `docker compose logs web` |

## Security

- `.env` holds the tunnel token and is listed in `.gitignore`. **Never commit it.**
- If the token is ever exposed, rotate it in the Cloudflare dashboard (**Tunnels → your tunnel → refresh token**) and update `.env`.
- `docker compose config` prints the resolved token in plain text. Don't paste its output anywhere public.
- The tunnel is outbound-only, so the server needs no open inbound ports.

## License

See [LICENSE](LICENSE).
