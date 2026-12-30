# Masto-Notif
> Notifications with Discord (or compatibles, like Fluxer) webhooks for admins

> [!NOTE]  
> While you may use plain Python, I really recommend using [uv](https://docs.astral.sh/uv/getting-started/) to keep your dependencies isolated, locked, and let it manage/use the correct Python version.


## Important note

This code is provided as-is and without intention of providing additional help.  
There may be unannounced broken changes and no support will be provided.


## Quick start

```bash
# Install deps
# -- using uv
uv sync --managed-python
# -- or plain pip
pip install -U .

# Copy the base config file
cp config.py.dist config.py

# Edit it with your infos (see below for the token)
$EDITOR config.py

# Run
# -- using uv
uv run newRegs.py
uv run newTrends.py
# -- or plain python
python newRegs.py
python newTrends.py

# Add a cron like
#   */10 * * * * bash -c "cd ~/masto-notif && ./cron.sh" > ~/masto-notif/cron.log 2>&1
# Note that the provided script uses uv.
```


## Access token

You'll need to create an access token for your Mastodon instance: go to your settings, then the "Development" page and click the "New application" button. You can leave `urn:ietf:wg:oauth:2.0:oob` as the redirect URI.

If you want to set-and-forget about the scopes, pick `admin:read` and `admin:write`. This is unfortunately required for the `newTrends.py` script to work, as it needs to fetch pending trends and approve them, but they are not available as a grained scope.  
If you want to tighten the scopes for what you might just need (in case you only run `newRegs.py`), here's the list of endpoints and their scope:

- `newRegs.py`:
  - `GET /api/v1/admin/accounts`: `admin:read:accounts`  
    *We need to list recent accounts.*
  - `POST /api/v1/admin/accounts/:id/reject`: `admin:write:accounts`  
    *Auto-reject accounts using disposable email domains or matching the `reject_regex`.*
  - `POST /api/v1/admin/email_domain_blocks`: `admin:write:email_domain_blocks`  
    *Auto-block known disposable email domains.*
- `newTrends.py`:
  - `GET /api/v1/trends/links`: none  
    *Get the public view of the trending links.*
  - `GET /api/v1/trends/statuses`: none  
    *Get the public view of the trending statuses.*
  - `GET /api/v1/admin/trends/links`: `admin:read`  
    *Get the trending links including the unapproved ones.*
  - `GET /api/v1/admin/trends/statuses`: `admin:read`  
    *Get the trending statuses including the unapproved ones.*
  - `POST /api/v1/admin/trends/statuses/:id/approve`: `admin:write`  
    *Auto-approve trending statuses not filtered by `trends_hold`, if `trends_auto` is set.*

After creating your application, open it back again, copy the "Your access token" string and paste it in the `token` variable in the config file.


## External services

A few external services are used in `newRegs.py`:

- [Stop Forum Spam](https://www.stopforumspam.com/) is used to check if an IP or email is in their database.
- [SkipSend](https://skipsend.com/api-docs/) to check for disposable addresses.
- [FakeFilter](https://fakefilter.net/static/docs/restful/) to check for disposable domains.
- [Team Cymru](https://www.team-cymru.com/ip-asn-mapping) for the ASN, network name and (fallback) country.
- DNS Blocklists: Spamhaus ZEN (with IPv6 support), SpamCop, UCEPROTECT (level 1), DroneBL and EFnet RBL.

Optionally, set `maxmind_db` in the config to a [GeoLite2 Country database](https://www.maxmind.com/en/geolite2/signup) for a better GeoIP.

> [!NOTE]  
> Spamhaus refuses queries coming from public resolvers (Google, Cloudflare, ...) and heavy volumes.  
> Use your own/ISP resolver, or the lookup will be reported as "query refused".
