# Scholarship Finder

A web app that helps students find funding opportunities. Browse scholarships, grants, fellowships and prizes, narrow them down by type and personal eligibility, save the ones you like, and open a detail page with award, deadline and eligibility information.

**Demo video:** https://canva.link/28xbwxrtg2iqf5l
**Live site:** [umutesim.tech](https://www.umutesim.tech/)

The data comes from the [Open Scholarships API](https://rapidapi.com/chrismoore044/api/open-scholarships) on RapidAPI, built by Chris Moore ([GitHub](https://github.com/Grudged/open-scholarships)).

## Features

- **Search** scholarships by their names.
- **Filter by type** (scholarship, grant, fellowship, prize) with chips
- **sort** by default order (the result from the api), A-Z, or due date.
- **Tailored matches:** There is a dialog with a form to enter your residency, education level, field of study and GPA to see scholarships you are eligible for. Your profile appears as removable tags, and removing a tag updates the results. A scholarship with no restriction listed is considered as open to everyone and so if shows up in results always.
- **Save scholarships** with the bookmark button and the saved items can be viewed from `Saved` tab. Saved items persist in the browser.
- **Details page** with award amount, deadline, renewability, eligibility checklist, notes, and links to apply or learn more. These links take you to the offical page of the scholarship sponsors
- **Caching:** responses are cached in the browser, and failures show an error message in the page. 

## Tech stack


- Frontend:  HTML, CSS, vanilla JavaScript (no framework) 
- Backend:  Node.js, Express, axios, dotenv |
- Web server: nginx 
- Load balancer:  HAProxy 
- Process management:  systemd 

## How it works

```
Browser ──► Load balancer ──► web-01 (nginx ──► Node API) ──► Open Scholarships API
                         └─► web-02 (nginx ──► Node API) ──► Open Scholarships API
```

The browser doesn't access the external API directly. It calls `/api/scholarships` on this app's own server, and the Node server adds the secret API key, host and structures the url that gets forwarded as the request. This was done to help keep the key out of the client code, otherwise it would have been accessible in the browser developer tools.

## Project structure

```
scholarship-finder/
├── data/
│   └── states.json          # State codes and names for the residency dropdown
├── server/
│   ├── server.js            # Express server that proxies the API and hides the key
│   ├── .env.example          # Template for the required environment variables
│   └── package.json
├── index.html / index.js / styles.css      # Home page: search, filters, cards
├── details.html / details.js / details.css # Scholarship details page
├── utils.js                 # Shared helpers 
└── README.md
```

## Run it locally

Requires Node.js 18 or newer and a free [RapidAPI](https://rapidapi.com/chrismoore044/api/open-scholarships) key.

```bash
git clone https://github.com/UmutesiMMA/scholarship-finder
cd scholarship-finder/server
npm install
cp .env.example .env      # fill in API_KEY, BASE_URL, API_HOST
node server.js
```

Then open <http://localhost:3000>. The Express server serves both the pages and the API.

### Environment variables

| Variable | Purpose |
|---|---|
| `API_KEY` | Your RapidAPI key |
| `API_HOST` | The API's RapidAPI host name |
| `BASE_URL` | The scholarships endpoint URL |

`.env` is ignored(placed in `.gitignore`) and so `.env.example` shows the structure without any secrets.

## API

```
GET /api/scholarships
```

Returns the list of scholarships from the upstream API. Query parameters are passed through. This is the only endpoint the app supports. Any attempt to use a different route results into an error.

## Deployment

The app runs on two web servers behind a load balancer.

| Server | Address |
|---|---|
| web-01 | [13.40.65.165](http://13.40.65.165/) |
| web-02 | [18.134.248.244](http://18.134.248.244/) |
| Load balancer | [umutesim.tech](https://www.umutesim.tech/) |

On each web server:
- nginx serves the static files and proxies `/api/` to the Node server on `127.0.0.1:3000`.
- The Node server runs as a dedicated no-login system user under systemd, so it starts on boot and restarts after a crash.
- The `.env` file is readable only by that user, and only the public files are exposed through nginx.



On the load balancer, HAProxy distributes requests round-robin and the web servers accept connections on port 80 only from the load balancer.

### Steps taken to achieve this
#### Web-01 and web-02
**Node and git dependencies**: installed git and more recent node  to be compatible with what I used in the development
**user creation and project codes**: 
```bash
   sudo useradd --system --home /opt/scholarship-finder --shell /usr/sbin/nologin scholarship
   sudo git clone <repo-url> /opt/scholarship-finder
   cd /opt/scholarship-finder/server && sudo npm ci
   ```
**secrets**: copied `.env.example` to `.env` and filled in the right values
**Service**: To have the server running in the background and be automatically started on crash, I set up a unit file
```ini
   [Unit]
   Description=Scholarship finder API
   After=network.target

   [Service]
   User=scholarship
   WorkingDirectory=/opt/scholarship-finder/server
   ExecStart=/usr/bin/node server.js
   Restart=on-failure
   Environment=NODE_ENV=production

   [Install]
   WantedBy=multi-user.target
   ```
**Stati files**: I copied the static files from `/opt/scholarship-finder` to `/var/www/scholarship-finder` so that nginx can serve them
**nginx**: I created a folder for the project under sites-enabled and configured it as follows:
```nginx
   server {
    listen 80 default_server;
    server_name _;
    root /var/www/scholarship-finder;
    index index.html;


    add_header X-Served-By $hostname always;
    location /api/ {
      proxy_pass http://127.0.0.1:3000;
    }

    location ~ /\. { deny all; }
    location / { try_files $uri $uri/ =404; }
  }
   ```
   ```bash
   sudo ln -s /etc/nginx/sites-available/scholarship-finder /etc/nginx/sites-enabled/
   sudo rm /etc/nginx/sites-enabled/default
   sudo nginx -t && sudo systemctl reload nginx
   ```
#### Load balancer setup: 
**Installations and other setup**: installed haproxy for load balancing, ufw for controlling the traffic and setup certification to enable a secure connection with ssl
This was built on top of the configurations made when working on intranet assignments and here is a snippet of how the configuration looks like
```backend my_servers
        mode http
        balance roundrobin
        option redispatch
        server 7173-web-01 13.40.65.165:80 check
        server 7173-web-02 18.134.248.244:80 check
frontend haproxy_inbound
        bind *:80
        bind *:443 ssl crt /etc/haproxy/certs/www.umutesim.tech.pem
        redirect scheme https code 301 unless { ssl_fc }
        default_backend my_servers
        mode http
```


## Known limitations

- Scholarship data depends on a third-party API and is limited by its rate limit, which both web servers share which is why I am caching the response.
- The response is capped to only 50 items for now.
- Details don't have a dedicated route in the server.js file, the request to get details passes through the endpoint specified above as scholarship id is sent to rapidAPI as parameter
- Saved scholarships are stored in the browser's `localStorage`, so they are not shared across devices.

## Credits

- Scholarship data: [Open Scholarships API](https://rapidapi.com/chrismoore044/api/open-scholarships) by Chris Moore.
- Express : [Express js](https://expressjs.com/) used for creating a minimal backend server
- Axios: [Axios](https://www.npmjs.com/package/axios) used to create http client
- Dotenv: [dotenv](https://www.npmjs.com/package/dotenv) by Scott Motte and it was used to access environment variables.


