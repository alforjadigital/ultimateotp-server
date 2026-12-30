# UltimateOTP server

Sync server for the UltimateOTP app, ready to run with Docker Compose. It only stores encrypted data:
your codes are encrypted on the phone, and the server cannot read them.

This repository holds the installation files and the source of the server, which arrives with each version
of the app. Problems and questions are welcome in its issues.

**Early development, not audited.** Keep your own export of the codes. The app also works without a server.

- Image: `ghcr.io/alforjadigital/ultimateotp-server` (amd64 and arm64), no sign-in needed
- Needs: Docker with Compose, HTTPS in front (a reverse proxy or `tailscale serve`), and an SMTP
  account to send the login codes

## Install

```sh
git clone https://github.com/alforjadigital/ultimateotp-server.git
cd ultimateotp-server
cp .env.example .env              # then edit it
mkdir -p secrets && chmod 700 secrets
nano secrets/resend_api_key       # the password or API key of your mail account, on one line
chmod 644 secrets/resend_api_key  # the container does not run as your user
docker compose up -d
```

The server listens on `127.0.0.1:8047`. Publish it with HTTPS through your proxy, and set the address
of that proxy in `UOTP_TRUSTED_PROXIES`. Do not publish `/metrics`, `/healthz` or `/readyz`.

## Create your account

Accounts are closed by default. Open them for a few minutes:

1. Add `UOTP_SIGNUP=enabled` to `.env` and run `docker compose up -d`.
2. In the app, choose **Create account**: server address, email, the code you receive and a password.
   Write down the 24 recovery words.
3. Remove that line and run `docker compose up -d` again. While it is open, anyone who reaches the
   server can create an account.

## Update

```sh
docker compose exec -T api ultimateotp backup /data/backup.db   # a copy first
docker compose cp api:/data/backup.db ./backup.db
git pull                          # then copy the new UOTP_VERSION from .env.example to .env
docker compose pull && docker compose up -d
```

If you used `ghcr.io/qtekfun/ultimateotp-server` before, only the image name changes. Keep the same
folder and `.env`, so that Docker uses the same `data` volume.

## Check or build the image yourself

GitHub builds the image here ([image.yml](.github/workflows/image.yml)) and signs which commit it came from:

```sh
gh attestation verify oci://ghcr.io/alforjadigital/ultimateotp-server:X.Y.Z --repo alforjadigital/ultimateotp-server
docker build -f server/Dockerfile -t ultimateotp-server .   # your own build
```

The check works from version 0.9.0 on.

## License

GPL-3.0-or-later, see [LICENSE](LICENSE).
