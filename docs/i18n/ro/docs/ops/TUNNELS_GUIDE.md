# Tunnels Guide (Română)

🌐 **Languages:** 🇺🇸 [English](../../../../ops/TUNNELS_GUIDE.md) · 🇪🇹 [am](../../../am/docs/ops/TUNNELS_GUIDE.md) · 🇸🇦 [ar](../../../ar/docs/ops/TUNNELS_GUIDE.md) · 🇦🇿 [az](../../../az/docs/ops/TUNNELS_GUIDE.md) · 🇧🇬 [bg](../../../bg/docs/ops/TUNNELS_GUIDE.md) · 🇧🇩 [bn](../../../bn/docs/ops/TUNNELS_GUIDE.md) · 🇧🇦 [bs](../../../bs/docs/ops/TUNNELS_GUIDE.md) · 🇨🇿 [cs](../../../cs/docs/ops/TUNNELS_GUIDE.md) · 🇩🇰 [da](../../../da/docs/ops/TUNNELS_GUIDE.md) · 🇩🇪 [de](../../../de/docs/ops/TUNNELS_GUIDE.md) · 🇬🇷 [el](../../../el/docs/ops/TUNNELS_GUIDE.md) · 🇪🇸 [es](../../../es/docs/ops/TUNNELS_GUIDE.md) · 🇪🇪 [et](../../../et/docs/ops/TUNNELS_GUIDE.md) · 🇮🇷 [fa](../../../fa/docs/ops/TUNNELS_GUIDE.md) · 🇫🇮 [fi](../../../fi/docs/ops/TUNNELS_GUIDE.md) · 🇫🇷 [fr](../../../fr/docs/ops/TUNNELS_GUIDE.md) · 🇮🇪 [ga](../../../ga/docs/ops/TUNNELS_GUIDE.md) · 🇮🇳 [gu](../../../gu/docs/ops/TUNNELS_GUIDE.md) · 🇳🇬 [ha](../../../ha/docs/ops/TUNNELS_GUIDE.md) · 🇮🇱 [he](../../../he/docs/ops/TUNNELS_GUIDE.md) · 🇮🇳 [hi](../../../hi/docs/ops/TUNNELS_GUIDE.md) · 🇭🇷 [hr](../../../hr/docs/ops/TUNNELS_GUIDE.md) · 🇭🇺 [hu](../../../hu/docs/ops/TUNNELS_GUIDE.md) · 🇦🇲 [hy](../../../hy/docs/ops/TUNNELS_GUIDE.md) · 🇮🇩 [id](../../../id/docs/ops/TUNNELS_GUIDE.md) · 🇳🇬 [ig](../../../ig/docs/ops/TUNNELS_GUIDE.md) · 🇮🇹 [it](../../../it/docs/ops/TUNNELS_GUIDE.md) · 🇯🇵 [ja](../../../ja/docs/ops/TUNNELS_GUIDE.md) · 🇬🇪 [ka](../../../ka/docs/ops/TUNNELS_GUIDE.md) · 🇰🇭 [km](../../../km/docs/ops/TUNNELS_GUIDE.md) · 🇮🇳 [kn](../../../kn/docs/ops/TUNNELS_GUIDE.md) · 🇰🇷 [ko](../../../ko/docs/ops/TUNNELS_GUIDE.md) · 🇱🇹 [lt](../../../lt/docs/ops/TUNNELS_GUIDE.md) · 🇱🇻 [lv](../../../lv/docs/ops/TUNNELS_GUIDE.md) · 🇮🇳 [ml](../../../ml/docs/ops/TUNNELS_GUIDE.md) · 🇮🇳 [mr](../../../mr/docs/ops/TUNNELS_GUIDE.md) · 🇲🇾 [ms](../../../ms/docs/ops/TUNNELS_GUIDE.md) · 🇲🇹 [mt](../../../mt/docs/ops/TUNNELS_GUIDE.md) · 🇲🇲 [my](../../../my/docs/ops/TUNNELS_GUIDE.md) · 🇳🇵 [ne](../../../ne/docs/ops/TUNNELS_GUIDE.md) · 🇳🇱 [nl](../../../nl/docs/ops/TUNNELS_GUIDE.md) · 🇳🇴 [no](../../../no/docs/ops/TUNNELS_GUIDE.md) · 🇮🇳 [or](../../../or/docs/ops/TUNNELS_GUIDE.md) · 🇮🇳 [pa](../../../pa/docs/ops/TUNNELS_GUIDE.md) · 🇵🇭 [phi](../../../phi/docs/ops/TUNNELS_GUIDE.md) · 🇵🇱 [pl](../../../pl/docs/ops/TUNNELS_GUIDE.md) · 🇵🇹 [pt](../../../pt/docs/ops/TUNNELS_GUIDE.md) · 🇧🇷 [pt-BR](../../../pt-BR/docs/ops/TUNNELS_GUIDE.md) · 🇷🇺 [ru](../../../ru/docs/ops/TUNNELS_GUIDE.md) · 🇱🇰 [si](../../../si/docs/ops/TUNNELS_GUIDE.md) · 🇸🇰 [sk](../../../sk/docs/ops/TUNNELS_GUIDE.md) · 🇸🇮 [sl](../../../sl/docs/ops/TUNNELS_GUIDE.md) · 🇷🇸 [sr](../../../sr/docs/ops/TUNNELS_GUIDE.md) · 🇸🇪 [sv](../../../sv/docs/ops/TUNNELS_GUIDE.md) · 🇰🇪 [sw](../../../sw/docs/ops/TUNNELS_GUIDE.md) · 🇮🇳 [ta](../../../ta/docs/ops/TUNNELS_GUIDE.md) · 🇮🇳 [te](../../../te/docs/ops/TUNNELS_GUIDE.md) · 🇹🇭 [th](../../../th/docs/ops/TUNNELS_GUIDE.md) · 🇹🇷 [tr](../../../tr/docs/ops/TUNNELS_GUIDE.md) · 🇺🇦 [uk-UA](../../../uk-UA/docs/ops/TUNNELS_GUIDE.md) · 🇵🇰 [ur](../../../ur/docs/ops/TUNNELS_GUIDE.md) · 🇺🇿 [uz](../../../uz/docs/ops/TUNNELS_GUIDE.md) · 🇻🇳 [vi](../../../vi/docs/ops/TUNNELS_GUIDE.md) · 🇳🇬 [yo](../../../yo/docs/ops/TUNNELS_GUIDE.md) · 🇨🇳 [zh-CN](../../../zh-CN/docs/ops/TUNNELS_GUIDE.md) · 🇹🇼 [zh-TW](../../../zh-TW/docs/ops/TUNNELS_GUIDE.md)

---

> **Sursa adevărului:** `src/lib/{cloudflaredTunnel,ngrokTunnel,tailscaleTunnel}.ts`, `src/app/api/tunnels/`

OmniRoute își poate expune serverul local (`http://localhost:20128`) la internetul public prin intermediul a trei backend-uri de tunel. Acest lucru este util pentru:

- apeluri OAuth de la furnizorii de cloud (Antigravity, Gemini, Cursor) care au nevoie de o redirecționare accesibilă publicului URL.
- Partajarea instanței locale cu colegii de echipă fără a instala un VM.
- Testare pe mobil, la distanță sau pe mai multe rețele.

Toate cele trei backend-uri sunt gestionate în timpul procesului — OmniRoute starts/stops binarul de bază sau SDK din tabloul de bord sau REST API. Nu este necesară configurarea reverse-proxy sau systemd.

## Backenduri pe scurt

| Backend                     | Persistență                                                    | Cost                        | Configurare                                                |
| --------------------------- | -------------------------------------------------------------- | --------------------------- | ---------------------------------------------------------- |
| **Cloudflare Quick Tunnel** | Efemeră (URL-ul se schimbă la fiecare repornire)               | Gratuit                     | Niciuna — instalează automat `cloudflared`                 |
| **ngrok**                   | Stabilă când este configurat un plan plătit sau un domeniu fix | Nivel gratuit + contra cost | Necesită cont ngrok + authtoken                            |
| **Tailscale Funnel**        | Stabilă pentru fiecare nod din tailnetul dvs.                  | Gratuit pentru uz personal  | Necesită instalarea Tailscale + autentificare + ACL Funnel |

Implementările se află în `src/lib/cloudflaredTunnel.ts`,
`src/lib/ngrokTunnel.ts` și `src/lib/tailscaleTunnel.ts`. Toate trei returnează un
obiect `status` cu aceeași structură și câmpurile `phase`, `running`, `publicUrl`,
`apiUrl`, `targetUrl` și `lastError`, astfel încât panoul de control să le poată afișa uniform.

## 1. Cloudflare Tunnel (Quick Tunnel + Named Tunnel)

`src/lib/cloudflaredTunnel.ts` rulează `cloudflared` ca proces copil. Acceptă
două moduri, selectate în funcție de furnizarea unei configurații pentru tunel denumit:

- **Tunel rapid (implicit).** Rulează `cloudflared tunnel --url
http://localhost:<apiPort>` și preia URL-ul `*.trycloudflare.com` alocat
  din stdout. URL-urile sunt efemere și se schimbă la fiecare repornire.
- **Tunel denumit (opțional).** Când `CLOUDFLARED_CONFIG` indică un
  `config.yml` cloudflared gestionat local, OmniRoute rulează `cloudflared tunnel --no-autoupdate
--config <path> run`, oferindu-vă un **nume de gazdă stabil și denumit**. Configurația
  furnizează UUID-ul tunelului, `credentials-file` și rutarea `ingress`, astfel încât
  nu este transmis niciun `--url` și nu este necesar niciun token pentru panoul de control Zero Trust. `run` citește
  acreditările din calea absolută `credentials-file` a configurației — nu este necesar niciun `cert.pem`
  (acesta este utilizat numai pentru gestionarea ciclului de viață al tunelului).

Comportamente esențiale:

- **Instalare automată.** La prima utilizare, OmniRoute descarcă cel mai recent binar
  `cloudflared` din versiunile oficiale GitHub (instalarea gestionată se află în
  `DATA_DIR/cloudflared/`). SHA256 al resursei descărcate este verificat în raport cu
  manifestul versiunii înainte de execuție.
- **Supervizarea procesului.** PID-ul cloudflared și URL-ul rezolvat sunt salvate în
  `quick-tunnel-state.json`, astfel încât panoul de control să poată relua afișarea stării după reîncărcări.

### Configurarea unui tunel denumit (nume de gazdă stabil)

1. Creați un tunel gestionat local cu CLI-ul cloudflared (o singură dată):

   ```bash
   cloudflared tunnel login
   cloudflared tunnel create omniroute
   cloudflared tunnel route dns omniroute ai.example.com
   ```

2. Creați un fișier `~/.cloudflared/config.yml` care să direcționeze numele de gazdă către portul
   API local al OmniRoute (implicit 20128):

   ```yaml
   tunnel: <UUID-from-create>
   credentials-file: /home/you/.cloudflared/<UUID>.json
   ingress:
     - hostname: ai.example.com
       service: http://127.0.0.1:20128
     - service: http_status:404
   ```

3. Indicați configurația către OmniRoute și (re)porniți tunelul:

   ```bash
   export CLOUDFLARED_CONFIG="/home/you/.cloudflared/config.yml"
   # opțional — suprascrie numele de gazdă raportat de OmniRoute; în caz contrar, acesta este citit din
   # prima regulă ingress a configurației:
   # export CLOUDFLARED_HOSTNAME="ai.example.com"
   ```

   Activați tunelul în același mod ca pe un tunel rapid (REST / panou de control / CLI
   mai jos). Un tunel denumit nu emite niciun URL public care să poată fi extras, astfel încât starea de pregătire este detectată
   din conexiunea edge înregistrată de cloudflared, iar `publicUrl`/`apiUrl` sunt
   raportate din `CLOUDFLARED_HOSTNAME` (sau din primul nume de gazdă ingress al configurației).

### Activare / dezactivare prin REST

Endpointul utilizează un corp `{action: "enable" | "disable"}`, nu căi separate
`start`/`stop`. Este necesară autentificarea pentru administrare (sesiune de administrator sau cheie API de administrator).

```bash
# Activare
curl -X POST http://localhost:20128/api/tunnels/cloudflared \
  -H "Content-Type: application/json" \
  -H "Cookie: auth_token=..." \
  -d '{"action":"enable"}'

# Stare
curl http://localhost:20128/api/tunnels/cloudflared \
  -H "Cookie: auth_token=..."

# Dezactivare
curl -X POST http://localhost:20128/api/tunnels/cloudflared \
  -H "Content-Type: application/json" \
  -H "Cookie: auth_token=..." \
  -d '{"action":"disable"}'
```

Sau prin panoul de control: **Setări → Tuneluri → Cloudflare**.

### Variabile de mediu opționale

| Variabilă                                            | Scop                                                                                                                                                                                     |
| ---------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `CLOUDFLARED_BIN`                                    | Suprascrie calea către fișierul binar. Dacă este setată și validă, OmniRoute o utilizează în loc să descarce fișierul.                                                                   |
| `CLOUDFLARED_PROTOCOL` / `TUNNEL_TRANSPORT_PROTOCOL` | Protocolul de transport (implicit `http2`; sunt disponibile și `quic`, `auto`).                                                                                                          |
| `CLOUDFLARED_CONFIG`                                 | Calea către un fișier cloudflared `config.yml` gestionat local. Când este setată, OmniRoute rulează un tunel **denumit/persistent** (`tunnel --config <path> run`) în locul unuia rapid. |
| `CLOUDFLARED_HOSTNAME`                               | Suprascrie numele de gazdă public raportat al tunelului denumit (de ex. `ai.example.com`). Dacă nu este setată, acesta este citit din primul nume de gazdă `ingress` din configurație.   |

## 2. ngrok

`src/lib/ngrokTunnel.ts` folosește**`@ngrok/ngrok` SDK** (în proces, fără subproces CLI ). Modulul nativ este importat leneș la prima pornire, astfel încât platformele fără binare prefabricate să nu rupă aplicația la pornire.

### Cerințe preliminare

1. Înscrieți-vă la <https://ngrok.com>.
2. Copiați codul de autorizare din tabloul de bord ngrok.
3. Furnizați-l fie prin:
   - `.env`: `NGROK_AUTHTOKEN=<token>`, sau
   - Bord:** Setări → Tuneluri → ngrok** , sau
   - REST body (one-shot): `{"action":"enable","authToken":"<token>"}`, acceptat numai de la această mașină sau rețeaua locală a acesteia (loopback sau privat LAN, niciodată printr-un proxy invers). Un tablou de bord la distanță activează tunelul cu `NGROK_AUTHTOKEN` ul serverului.

Dacă niciunul nu este configurat, starea returnează `phase: "needs_auth"`.

### Activați/dezactivați prin REST

```bash
# Enable (uses NGROK_AUTHTOKEN from env)
curl -X POST http://localhost:20128/api/tunnels/ngrok \
  -H "Content-Type: application/json" \
  -H "Cookie: auth_token=..." \
  -d '{"action":"enable"}'

# Enable with inline token (this machine or its LAN only; a remote caller gets 403)
curl -X POST http://localhost:20128/api/tunnels/ngrok \
  -H "Content-Type: application/json" \
  -H "Cookie: auth_token=..." \
  -d '{"action":"enable","authToken":"2abc..."}'

# Status
curl http://localhost:20128/api/tunnels/ngrok \
  -H "Cookie: auth_token=..."

# Disable
curl -X POST http://localhost:20128/api/tunnels/ngrok \
  -H "Content-Type: application/json" \
  -H "Cookie: auth_token=..." \
  -d '{"action":"disable"}'
```

Răspunsul include `publicUrl` alocat (de ex. `https://abcd-1234.ngrok-free.app`). Domeniile, regiunile și regulile de politică personalizate trebuie configurate în tabloul de bord ngrok — OmniRoute însuși redirecționează numai URL țintă local către SDK.

## 3. Tailscale

`src/lib/tailscaleTunnel.ts` orchestrează sistemul `tailscale` CLI pentru a expune portul local API prin** Pâlnie** ( ieșirea pe internet public a lui Tailscale pentru servire). Acceptă întregul ciclu de viață: instalare, autentificare, pornire demon, activare, dezactivare.

Implementarea invocă `tailscale funnel --bg <port>` (modul de fundal). Publicul URL are forma `https://<machine>.<tailnet>.ts.net/`.

### Cerințe preliminare

1. Instalați Tailscale (sau lăsați OmniRoute să o facă — să vedeți punctul final `install` mai jos).
2. Conectați-vă (`tailscale login` sau prin punctul final `login` al lui OmniRoute).
3. Activați Funnel pentru tailnet-ul dvs. în consola de administrare Tailscale :
   <https://login.tailscale.com/admin/settings/features>.

Pe Linux și macOS demonul (`tailscaled`) necesită `sudo` pentru a controla. Punctele finale POST acceptă un câmp `sudoPassword` opțional care este redirecționat către memoria cache a parolei MITM a OmniRoute(`getCachedPassword` / `setCachedPassword`) pe durata apelului. Windows utilizează serviciul de instalare implicit la `C:\Program Files\Tailscale\tailscale.exe`.

### Ce Activare și Oprire schimbare

OmniRoute gestionează o intrare în Tailscale: `/` pe portul 443, indicând propriul său port API.

**Permite** deschide acea intrare. Când portul 443 este deja utilizat de o altă intrare Tailscale sau când intrările curente nu pot fi citite, răspunde `409` cu motivul și nu schimbă nimic.

**Stop** închide acea intrare, apoi citește din nou intrările pentru a o confirma. Dacă acest lucru nu poate fi confirmat, răspunde `500`, tunelul rămâne marcat ca activat și puteți verifica starea cu `tailscale funnel status`. Răspunsul are încă două câmpuri:

| Domeniu  | Valoare          | Sens                                                                               |
| -------- | ---------------- | ---------------------------------------------------------------------------------- |
| `funnel` | `closed`         | Pâlnia este închisă                                                                |
| `funnel` | `closed_port`    | Pâlnia este închisă, iar pâlnia este acum oprită pentru întregul port 443          |
| `funnel` | `open_elsewhere` | Intrarea lui OmniRoute este închisă, dar o alta menține portul 443 deschis         |
| `daemon` | `stopped`        | OmniRoute începuse `tailscaled` și s-a terminat                                    |
| `daemon` | `not_ours`       | OmniRoute nu a pornit `tailscaled`, așa că continuă să ruleze                      |
| `daemon` | `needs_password` | OmniRoute a început `tailscaled`, dar are nevoie de `sudoPassword` pentru a-l opri |
| `daemon` | `unverified`     | Nu este sigur că OmniRoute a început `tailscaled` sau că s-a terminat              |
| `daemon` | `kept_in_use`    | OmniRoute a început `tailscaled`, dar altceva este servit prin el                  |

Pe Windows, Tailscale este un serviciu al întregii mașini și OmniRoute nu o oprește niciodată.

### puncte finale REST

Tailscale are o suprafață mai bogată decât celelalte backend-uri, deoarece instalarea, autentificarea, demonul și tunelul sunt preocupări separate.

| Punct final                           | Metodă | Scop                                                                                    |
| ------------------------------------- | ------ | --------------------------------------------------------------------------------------- |
| `/api/tunnels/tailscale`              | `GET`  | Stare agregată a tunelului (`phase`, `tunnelUrl`, `apiUrl`, etc.)                       |
| `/api/tunnels/tailscale/check`        | `GET`  | Verificare la nivel inferior: instalat? autentificat? demonul rulează?                  |
| `/api/tunnels/tailscale/install`      | `POST` | Instalați Tailscale (evenimente de progres transmise în flux SSE) — Linux/macOS         |
| `/api/tunnels/tailscale/start-daemon` | `POST` | Începeți `tailscaled` pe Linux/macOS                                                    |
| `/api/tunnels/tailscale/login`        | `POST` | Începeți fluxul de conectare; returnează `authUrl` pentru a se deschide într-un browser |
| `/api/tunnels/tailscale/enable`       | `POST` | Porniți pâlnia pentru portul API                                                        |
| `/api/tunnels/tailscale/disable`      | `POST` | Opriți pâlnia                                                                           |

Toate punctele finale Tailscale necesită autentificare de gestionare (consultați `routeUtils.ts :: requireTailscaleAuth`).

Exemplu de activare:

```bash
curl -X POST http://localhost:20128/api/tunnels/tailscale/enable \
  -H "Content-Type: application/json" \
  -H "Cookie: auth_token=..." \
  -d '{"sudoPassword":"<linux-pwd>","port":20128}'
```

Dacă Canalul nu este activat în consola de administrare, răspunsul include `funnelNotEnabled: true` plus un `enableUrl` pentru a se deschide într-un browser.

### Opțional înv vars

| Variabilă       | Scop                                |
| --------------- | ----------------------------------- |
| `TAILSCALE_BIN` | Suprascrie calea binară `tailscale` |

## Rezumatul punctului final

| Punct final                           | Metodă | Corp                                | Auth       |
| ------------------------------------- | ------ | ----------------------------------- | ---------- |
| `/api/tunnels/cloudflared`            | `GET`  | —                                   | management |
| `/api/tunnels/cloudflared`            | `POST` | `{action: "enable" \| "disable"}`   | management |
| `/api/tunnels/ngrok`                  | `GET`  | —                                   | management |
| `/api/tunnels/ngrok`                  | `POST` | `{action, authToken?}`              | management |
| `/api/tunnels/tailscale`              | `GET`  | —                                   | management |
| `/api/tunnels/tailscale/check`        | `GET`  | —                                   | management |
| `/api/tunnels/tailscale/install`      | `POST` | `{sudoPassword?}` (SSE)             | management |
| `/api/tunnels/tailscale/start-daemon` | `POST` | `{sudoPassword?}`                   | management |
| `/api/tunnels/tailscale/login`        | `POST` | `{hostname?}`                       | management |
| `/api/tunnels/tailscale/enable`       | `POST` | `{sudoPassword?, hostname?, port?}` | management |
| `/api/tunnels/tailscale/disable`      | `POST` | `{sudoPassword?}`                   | management |

Nu există un punct final central `/api/settings/tunnels` — fiecare backend este independent.

ngrok `POST` acceptă un `authToken` în corp numai din loopback sau LAN privat; un apelant de la distanță primește `403` și activează tunelul cu `NGROK_AUTHTOKEN` al serverului.

## Considerații privind callbackurile OAuth

Atunci când expuneți OmniRoute printr-un tunel, tabloul de bord și fluxurile OAuth trebuie
să construiască URL-urile de callback folosind numele de gazdă **public**, nu `localhost`. În caz contrar,
furnizorul OAuth redirecționează utilizatorul către un URL pe care serverele sale nu îl pot accesa,
iar procesul de autentificare eșuează.

Modificările din tabloul de bord și salvarea setărilor nu necesită fixarea numelui de gazdă al tunelului în
`NEXT_PUBLIC_BASE_URL`. Tabloul de bord autentificat trimite cereri nesigure cu aceeași origine,
folosind un token CSRF asociat sesiunii, astfel încât gazdele efemere Cloudflare Quick Tunnel
pot fi utilizate în continuare pentru administrarea obișnuită prin interfața cu utilizatorul după autentificare.

Setați:

```bash
NEXT_PUBLIC_BASE_URL=https://<gazda-tunelului-dvs>
```

și reporniți OmniRoute înainte de a iniția OAuth. Pentru tunelurile efemere Cloudflare Quick
Tunnel, URL-ul se schimbă după fiecare repornire, așadar, pentru utilizarea OAuth în producție,
preferați ngrok cu un domeniu rezervat sau Tailscale Funnel.

## Stare și monitorizare

Tabloul de bord afișează starea tunelului în **Setări → Tuneluri**:

- Backendurile active și `phase` curentă (`stopped`, `starting`, `running`,
  `needs_auth`, `error`).
- URL-ul public curent și URL-ul API derivat (`<publicUrl>/v1`).
- URL-ul țintă local către care redirecționează tunelul.
- Ultimul mesaj de eroare, dacă există.

Pentru monitorizare programatică, interogați periodic endpointurile `GET` pentru fiecare backend. Este permisă rularea
simultană a mai multor backenduri; OmniRoute va urmări fiecare backend
în mod independent.

## Depanare

### „binarul cloudflared nu a fost găsit”

OmniRoute încearcă să se instaleze automat la prima utilizare. Dacă instalarea este blocată (rețea restricționată, fără acces GitHub ), descărcați manual `cloudflared` de la
<https://github.com/cloudflare/cloudflared/releases> și set
`CLOUDFLARED_BIN=/path/to/cloudflared`.

### „ngrok: este necesar un token de autorizare”

`phase: "needs_auth"` înseamnă că nu a fost găsit niciun simbol de autorizare. Setați `NGROK_AUTHTOKEN` în `.env`, configurați-l prin tabloul de bord sau, de pe această mașină sau din rețeaua sa locală, treceți `authToken` în corpul de activare POST.

### „tailscale: canalul nu este activat”

Când răspunsul de activare include `funnelNotEnabled: true`, Canalul este dezactivat pentru rețeaua ta de acces. Deschideți `enableUrl` returnat (sau pagina cu caracteristicile consolei de administrare) și activați Funnel.

### „Portul 443 este deja utilizat de o altă intrare Tailscale ”

Rulați `tailscale serve status` pentru a vedea ce folosește portul 443. Mutați acea intrare într-un alt port sau dezactivați-o, apoi activați din nou canalul.

### Tunelul URL modificări break OAuth

Utilizați ngrok cu un domeniu rezervat sau Tailscale Funnel (ambele stabile pe nod). Tunelele rapide Cloudflare sunt efemere prin design și nu sunt recomandate pentru apelurile OAuth de lungă durată.

### Permisiune refuzată pe Linux/macOS pentru Tailscale

`tailscaled` are nevoie de root. Furnizați `sudoPassword` la punctul final POST relevant sau rulați singur demonul (`sudo systemctl start tailscaled`).

## Vezi și

- [PROXY_GUIDE.md](./PROXY_GUIDE.md) — proxy de ieșire (1proxy, SOCKS5, HTTP) pentru
  traficul de ieșire.
- [ENVIRONMENT.md](../reference/ENVIRONMENT.md) — lista completă a variabilelor de mediu, inclusiv
  `NEXT_PUBLIC_BASE_URL`.
- [FLY_IO_DEPLOYMENT_GUIDE.md](./FLY_IO_DEPLOYMENT_GUIDE.md),
  [DOCKER_GUIDE.md](../guides/DOCKER_GUIDE.md) — alternative la tunelare pentru găzduire
  publică stabilă.
- Sursă: `src/lib/{cloudflaredTunnel,ngrokTunnel,tailscaleTunnel}.ts`,
  `src/app/api/tunnels/`.
