# Starlink dish monitoring for Zabbix

Monitor a Starlink dish natively with Zabbix [browser monitoring](https://www.zabbix.com/documentation/current/en/manual/config/items/itemtypes/browser), with no agents, scripts on the dish, or API keys.

The template opens the Starlink web application (`http://webapp.starlink.com`) in a WebDriver-controlled Chrome. It then clicks **Diagnostics**, reads the diagnostics JSON, and turns it into Zabbix items, triggers and automatically discovered dish alerts.

Background and walkthrough: [Monitoring a Starlink dish with Zabbix](https://blog.zabbix.com/monitoring-a-starlink-dish-with-zabbix/31543/) (Zabbix blog).

## Templates

| Zabbix version | Template | Vendor / revision | File |
|----------------|----------|-------------------|------|
| 8.0 | Starlink dish by Browser | AlexPG / `8.0-0` | [template_starlink_dish/8.0/template_starlink_dish.yaml](template_starlink_dish/8.0/template_starlink_dish.yaml) |
| 7.4 | Starlink dish by Browser | AlexPG / `7.4-0` | [template_starlink_dish/7.4/template_starlink_dish.yaml](template_starlink_dish/7.4/template_starlink_dish.yaml) |

```
template_starlink_dish/
├── 7.4/
│   ├── README.md                    # full reference: macros, items, triggers, LLD
│   └── template_starlink_dish.yaml
└── 8.0/
    ├── README.md
    └── template_starlink_dish.yaml
```

The template follows the [Zabbix community template guidelines](https://www.zabbix.com/documentation/guidelines/en/thosts/community_templates) and supports the **Host Wizard**.

## What is monitored

| Area | Data |
|------|------|
| Inventory | Dish ID, hardware version, software (firmware) version, UTC offset. Hardware and software versions also populate host inventory. |
| Service | Disablement code (*OK*, *No active account*, *Too far from service address*, *Blocked area*, …) and overage rate limiting |
| Health | Hardware self-test status and codes, stowed state |
| Alerts | Every alert the dish reports (e.g. `obstructed`, `motorsStuck`, `dishThermalThrottle`, `slowEthernetSpeeds`, `softwareInstallPending`) is discovered automatically and gets its own item and trigger |

### Triggers

| Trigger | Severity |
|---------|----------|
| Dish: Failed to get data | Warning |
| Dish: Service is disabled | Average |
| Dish: Hardware self-test failed | Average |
| Dish: Data rate is limited due to overage | Warning |
| Dish: Is stowed | Warning |
| Dish: Software version has changed | Info |
| Alert [{#ALERT}]: Alert is active | Warning |

## How it works

```
Zabbix server/proxy ──► WebDriver (Chrome) ──► webapp.starlink.com ──► Starlink dish (LAN)
        ▲                                                                     │
        └──────────────── diagnostics JSON ◄──────────────────────────────────┘
```

The browser item script runs every 3 minutes and does the following:

1. Starts Chrome with **HTTPS-First mode disabled**. The web application is served over plain HTTP, and Chrome would otherwise replace it with a "This site doesn't support a secure connection" warning that WebDriver cannot see or click.
2. Opens `{$STARLINK.URL}` and waits for the **Diagnostics** button.
3. Clicks **Diagnostics**. If another element covers the button, it focuses the button and presses Enter instead. Only the Diagnostics button itself is ever pressed, never **Reboot** or **Stow**.
4. Waits for the diagnostics JSON, then parses and returns it. Dependent items and a discovery rule process it, so the dish is queried only once per check.

The web application talks to the dish over the local network, so **the WebDriver must run on the same network as the Starlink dish and router.** The host needs no interface.

## Requirements

- Zabbix server or proxy **7.4 or 8.0** on the Starlink network.
- A WebDriver with Chrome, for example Selenium standalone Chrome.

## Setup

### 1. Run a WebDriver

```bash
podman run --name webdriver -d \
  -p 4444:4444 \
  -p 7900:7900 \
  --shm-size="2g" \
  --restart=always \
  docker.io/selenium/standalone-chrome:latest
```

Docker works the same way: replace `podman` with `docker`.

- `4444` is the WebDriver endpoint.
- `7900` is NoVNC. Open `http://<host>:7900` to watch the browser, which helps with troubleshooting.

### 2. Enable browser monitoring in Zabbix

In `zabbix_server.conf` (or `zabbix_proxy.conf` if a proxy monitors the dish):

```ini
WebDriverURL=http://localhost:4444
StartBrowserPollers=5
```

```bash
systemctl restart zabbix-server   # or zabbix-proxy
```

### 3. Import the template and create a host

1. Import the YAML for your Zabbix version in **Data collection → Templates → Import**.
2. Create a host and link **Starlink dish by Browser**, or use the **Host Wizard**.
3. If a proxy monitors the dish, set **Monitored by** to that proxy.

Data appears after the first check.

## Macros

| Macro | Default | Description |
|-------|---------|-------------|
| `{$STARLINK.URL}` | `http://webapp.starlink.com` | Starlink web application URL. Use `http`, not `https`. |
| `{$STARLINK.DISH.DIAG.BUTTON.XPATH}` | `//button[normalize-space(.)='Diagnostics']` | XPath of the **Diagnostics** button. Matches the exact text only. |
| `{$STARLINK.DISH.DATA.XPATH}` | `//pre[contains(@class,'Json-Format')]/div[contains(@class,'Json-Text')]` | XPath of the diagnostics JSON element. |
| `{$STARLINK.DISH.DATA.WAIT}` | `15` | Maximum seconds to wait for the page and the diagnostics data. |
| `{$STARLINK.DISH.NODATA.TIMEOUT}` | `15m` | Time without data before "Dish: Failed to get data" fires. |
| `{$STARLINK.DISH.ALERT.MATCHES}` | `.*` | Regex of dish alerts to discover. |
| `{$STARLINK.DISH.ALERT.NOT_MATCHES}` | `CHANGE_IF_NEEDED` | Regex of dish alerts to exclude. |

## Multiple Starlink sites

Each site needs its own Zabbix proxy and WebDriver on that site's Starlink network. Create one host per dish and set it to be monitored by the proxy at that site.

Monitoring does **not** work if the proxy reaches the internet through a VPN placed after the Starlink router, because the browser then cannot reach the dish.

For larger fleets, the Starlink API for business customers may be a better fit.

## Troubleshooting

Check the error message of **Dish: Get data** in *Monitoring → Latest data* first. Then look up the error in the table below.

| Error / symptom | Cause and fix |
|-----------------|---------------|
| `the browser shows an empty page for http://webapp.starlink.com/` | Chrome blocked the HTTP page, usually with the HTTPS-First warning. The template disables HTTPS-First mode, so if this still happens, check for a Chrome policy such as `HttpsOnlyMode` on the WebDriver host. Also make sure `{$STARLINK.URL}` uses `http`. |
| `the "Diagnostics" button was not found` | The web application did not load or cannot reach the dish. Check in NoVNC that the page shows your dish, or increase `{$STARLINK.DISH.DATA.WAIT}`. |
| `element click intercepted … Other element would receive the click` | Something covers the Diagnostics button in the WebDriver window. The current revision falls back to pressing Enter on the button, so update to the latest template. |
| `diagnostics data was not found after clicking the "Diagnostics" button` | The web application layout changed. Update `{$STARLINK.DISH.DIAG.BUTTON.XPATH}` / `{$STARLINK.DISH.DATA.XPATH}`. |
| `Cannot execute script: undefined return value` | You are running the original template (*Starlink browser monitoring template*). Upgrade to **Starlink dish by Browser**. |

## Upgrading from the original template

The original `starlink_dish70.yaml` / `starlink_dish74.yaml` files (template *Starlink browser monitoring template*) are replaced by **Starlink dish by Browser**. Importing the new template updates the old one in place, because the UUIDs are kept. Note these changes:

- `{$LINK}` is now `{$STARLINK.URL}`, so re-apply any host-level override.
- Item keys were renamed to follow the Zabbix guidelines (e.g. `starlink.dish` → `starlink.dish.get`), so the history of the old keys won't line up with new data.
- Hardware self-test status values are now `0` = No result, `1` = Passed, `2` = Failed.
- Self-test codes are read from `hardwareSelfTestCodes` (with a fallback to the older `hardwareSelfTestCodesList`).
- New item and trigger for `overageRateLimited`.
- Alert triggers resolve automatically; manual close was removed.
- The original XPath no longer matches the current web application. The script now clicks **Diagnostics** itself and uses shorter XPaths.

## Changelog

### 7.4-0 / 8.0-0

- First release of **Starlink dish by Browser**, restructured to follow the Zabbix community template guidelines.
- Navigates the current Starlink web application: disables HTTPS-First mode, clicks **Diagnostics**, and falls back to the keyboard when the click is intercepted.
- New: overage rate limiting item and trigger, self-test, stowed, service disabled and failed-to-get-data triggers, Host Wizard support.

## Author

Aleksandrs Petrovs-Gavrilovs (AlexPG)

Issues and pull requests are welcome.

## License

[MIT](LICENSE), as required for the [Zabbix community templates repository](https://github.com/zabbix/community-templates).
