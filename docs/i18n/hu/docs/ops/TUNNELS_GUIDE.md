# Tunnels Guide (Magyar)

🌐 **Languages:** 🇺🇸 [English](../../../../ops/TUNNELS_GUIDE.md) · 🇪🇹 [am](../../../am/docs/ops/TUNNELS_GUIDE.md) · 🇸🇦 [ar](../../../ar/docs/ops/TUNNELS_GUIDE.md) · 🇦🇿 [az](../../../az/docs/ops/TUNNELS_GUIDE.md) · 🇧🇬 [bg](../../../bg/docs/ops/TUNNELS_GUIDE.md) · 🇧🇩 [bn](../../../bn/docs/ops/TUNNELS_GUIDE.md) · 🇧🇦 [bs](../../../bs/docs/ops/TUNNELS_GUIDE.md) · 🇨🇿 [cs](../../../cs/docs/ops/TUNNELS_GUIDE.md) · 🇩🇰 [da](../../../da/docs/ops/TUNNELS_GUIDE.md) · 🇩🇪 [de](../../../de/docs/ops/TUNNELS_GUIDE.md) · 🇬🇷 [el](../../../el/docs/ops/TUNNELS_GUIDE.md) · 🇪🇸 [es](../../../es/docs/ops/TUNNELS_GUIDE.md) · 🇪🇪 [et](../../../et/docs/ops/TUNNELS_GUIDE.md) · 🇮🇷 [fa](../../../fa/docs/ops/TUNNELS_GUIDE.md) · 🇫🇮 [fi](../../../fi/docs/ops/TUNNELS_GUIDE.md) · 🇫🇷 [fr](../../../fr/docs/ops/TUNNELS_GUIDE.md) · 🇮🇪 [ga](../../../ga/docs/ops/TUNNELS_GUIDE.md) · 🇮🇳 [gu](../../../gu/docs/ops/TUNNELS_GUIDE.md) · 🇳🇬 [ha](../../../ha/docs/ops/TUNNELS_GUIDE.md) · 🇮🇱 [he](../../../he/docs/ops/TUNNELS_GUIDE.md) · 🇮🇳 [hi](../../../hi/docs/ops/TUNNELS_GUIDE.md) · 🇭🇷 [hr](../../../hr/docs/ops/TUNNELS_GUIDE.md) · 🇦🇲 [hy](../../../hy/docs/ops/TUNNELS_GUIDE.md) · 🇮🇩 [id](../../../id/docs/ops/TUNNELS_GUIDE.md) · 🇳🇬 [ig](../../../ig/docs/ops/TUNNELS_GUIDE.md) · 🇮🇹 [it](../../../it/docs/ops/TUNNELS_GUIDE.md) · 🇯🇵 [ja](../../../ja/docs/ops/TUNNELS_GUIDE.md) · 🇬🇪 [ka](../../../ka/docs/ops/TUNNELS_GUIDE.md) · 🇰🇭 [km](../../../km/docs/ops/TUNNELS_GUIDE.md) · 🇮🇳 [kn](../../../kn/docs/ops/TUNNELS_GUIDE.md) · 🇰🇷 [ko](../../../ko/docs/ops/TUNNELS_GUIDE.md) · 🇱🇹 [lt](../../../lt/docs/ops/TUNNELS_GUIDE.md) · 🇱🇻 [lv](../../../lv/docs/ops/TUNNELS_GUIDE.md) · 🇮🇳 [ml](../../../ml/docs/ops/TUNNELS_GUIDE.md) · 🇮🇳 [mr](../../../mr/docs/ops/TUNNELS_GUIDE.md) · 🇲🇾 [ms](../../../ms/docs/ops/TUNNELS_GUIDE.md) · 🇲🇹 [mt](../../../mt/docs/ops/TUNNELS_GUIDE.md) · 🇲🇲 [my](../../../my/docs/ops/TUNNELS_GUIDE.md) · 🇳🇵 [ne](../../../ne/docs/ops/TUNNELS_GUIDE.md) · 🇳🇱 [nl](../../../nl/docs/ops/TUNNELS_GUIDE.md) · 🇳🇴 [no](../../../no/docs/ops/TUNNELS_GUIDE.md) · 🇮🇳 [or](../../../or/docs/ops/TUNNELS_GUIDE.md) · 🇮🇳 [pa](../../../pa/docs/ops/TUNNELS_GUIDE.md) · 🇵🇭 [phi](../../../phi/docs/ops/TUNNELS_GUIDE.md) · 🇵🇱 [pl](../../../pl/docs/ops/TUNNELS_GUIDE.md) · 🇵🇹 [pt](../../../pt/docs/ops/TUNNELS_GUIDE.md) · 🇧🇷 [pt-BR](../../../pt-BR/docs/ops/TUNNELS_GUIDE.md) · 🇷🇴 [ro](../../../ro/docs/ops/TUNNELS_GUIDE.md) · 🇷🇺 [ru](../../../ru/docs/ops/TUNNELS_GUIDE.md) · 🇱🇰 [si](../../../si/docs/ops/TUNNELS_GUIDE.md) · 🇸🇰 [sk](../../../sk/docs/ops/TUNNELS_GUIDE.md) · 🇸🇮 [sl](../../../sl/docs/ops/TUNNELS_GUIDE.md) · 🇷🇸 [sr](../../../sr/docs/ops/TUNNELS_GUIDE.md) · 🇸🇪 [sv](../../../sv/docs/ops/TUNNELS_GUIDE.md) · 🇰🇪 [sw](../../../sw/docs/ops/TUNNELS_GUIDE.md) · 🇮🇳 [ta](../../../ta/docs/ops/TUNNELS_GUIDE.md) · 🇮🇳 [te](../../../te/docs/ops/TUNNELS_GUIDE.md) · 🇹🇭 [th](../../../th/docs/ops/TUNNELS_GUIDE.md) · 🇹🇷 [tr](../../../tr/docs/ops/TUNNELS_GUIDE.md) · 🇺🇦 [uk-UA](../../../uk-UA/docs/ops/TUNNELS_GUIDE.md) · 🇵🇰 [ur](../../../ur/docs/ops/TUNNELS_GUIDE.md) · 🇺🇿 [uz](../../../uz/docs/ops/TUNNELS_GUIDE.md) · 🇻🇳 [vi](../../../vi/docs/ops/TUNNELS_GUIDE.md) · 🇳🇬 [yo](../../../yo/docs/ops/TUNNELS_GUIDE.md) · 🇨🇳 [zh-CN](../../../zh-CN/docs/ops/TUNNELS_GUIDE.md) · 🇹🇼 [zh-TW](../../../zh-TW/docs/ops/TUNNELS_GUIDE.md)

---

> **Az igazság forrása:** `src/lib/{cloudflaredTunnel,ngrokTunnel,tailscaleTunnel}.ts`, `src/app/api/tunnels/`

OmniRoute a helyi szerverét (`http://localhost:20128`) három alagút-háttérrendszeren keresztül teszi elérhetővé a nyilvános internet számára. Ez hasznos:

- OAuth visszahívások felhőszolgáltatóktól (Antigravity, Gemini, Cursor), amelyeknek nyilvánosan elérhető URL átirányításra van szükségük.
- A helyi példány megosztása csapattársaival VM telepítése nélkül.
- Mobil, távoli vagy hálózatokon átívelő tesztelés.

Mindhárom hátteret a folyamaton belül kezelik: — OmniRoute starts/stops az alapul szolgáló bináris vagy SDK az irányítópultról vagy REST API. Nincs szükség fordított proxyra vagy rendszerbeállításra.

## A háttérrendszerek áttekintése

| Háttérrendszer              | Állandóság                                                      | Költség                        | Beállítás                                                  |
| --------------------------- | --------------------------------------------------------------- | ------------------------------ | ---------------------------------------------------------- |
| **Cloudflare Quick Tunnel** | Ideiglenes (az URL minden újraindításkor megváltozik)           | Ingyenes                       | Nincs — automatikusan telepíti a `cloudflared` programot   |
| **ngrok**                   | Stabil, amíg fizetős csomag vagy rögzített domain van beállítva | Ingyenes szint + fizetős       | ngrok-fiók és authtoken szükséges                          |
| **Tailscale Funnel**        | Csomópontonként stabil a tailneten belül                        | Személyes használatra ingyenes | Tailscale-telepítés, bejelentkezés és Funnel ACL szükséges |

A megvalósítások a `src/lib/cloudflaredTunnel.ts`,
`src/lib/ngrokTunnel.ts` és `src/lib/tailscaleTunnel.ts` fájlokban találhatók.
Mindhárom azonos szerkezetű `status` objektumot ad vissza `phase`, `running`,
`publicUrl`, `apiUrl`, `targetUrl` és `lastError` mezőkkel, így az irányítópult
egységesen jelenítheti meg őket.

## 1. Cloudflare Tunnel (Quick Tunnel + Named Tunnel)

A `src/lib/cloudflaredTunnel.ts` gyermekfolyamatként futtatja a `cloudflared`
programot. Két módot támogat, amelyek közül az elnevezett alagút konfigurációjának
megléte alapján választ:

- **Gyors alagút (alapértelmezett).** Futtatja a `cloudflared tunnel --url
http://localhost:<apiPort>` parancsot, és a szabványos kimenetből kinyeri a
  hozzárendelt `*.trycloudflare.com` URL-t. Az URL-ek ideiglenesek, és minden
  újraindításkor megváltoznak.
- **Elnevezett alagút (külön engedélyezhető).** Amikor a `CLOUDFLARED_CONFIG` egy
  helyileg kezelt cloudflared `config.yml` fájlra mutat, az OmniRoute a
  `cloudflared tunnel --no-autoupdate --config <path> run` parancsot futtatja,
  így **stabil, elnevezett állomásnevet** biztosít. A konfiguráció adja meg az
  alagút UUID-jét, a `credentials-file` értékét és az `ingress` útválasztását,
  ezért a rendszer nem ad át `--url` kapcsolót, és nincs szükség Zero Trust
  irányítópulttokenre. A `run` a konfigurációban szereplő abszolút
  `credentials-file` elérési útról olvassa be a hitelesítő adatokat — nincs
  szükség `cert.pem` fájlra (az csak az alagút életciklusának kezeléséhez használatos).

Főbb működési jellemzők:

- **Automatikus telepítés.** Az első használatkor az OmniRoute letölti a legújabb
  `cloudflared` bináris állományt a hivatalos GitHub-kiadásokból (a kezelt
  telepítés a `DATA_DIR/cloudflared/` alatt található). A letöltött csomag SHA256
  ellenőrzőösszegét a rendszer végrehajtás előtt összeveti a kiadási jegyzékkel.
- **Folyamatfelügyelet.** A cloudflared PID-je és a feloldott URL a
  `quick-tunnel-state.json` fájlban marad meg, így az irányítópult újratöltések
  után is folytathatja az állapot megjelenítését.

### Elnevezett alagút beállítása (stabil állomásnév)

1. Hozzon létre egy helyileg kezelt alagutat a cloudflared CLI használatával
   (egyszeri művelet):

   ```bash
   cloudflared tunnel login
   cloudflared tunnel create omniroute
   cloudflared tunnel route dns omniroute ai.example.com
   ```

2. Hozzon létre egy `~/.cloudflared/config.yml` fájlt, amely az állomásnevet az
   OmniRoute helyi API-portjára irányítja (alapértelmezés szerint 20128):

   ```yaml
   tunnel: <UUID-from-create>
   credentials-file: /home/you/.cloudflared/<UUID>.json
   ingress:
     - hostname: ai.example.com
       service: http://127.0.0.1:20128
     - service: http_status:404
   ```

3. Állítsa be, hogy az OmniRoute a konfigurációt használja, majd indítsa el vagy
   indítsa újra az alagutat:

   ```bash
   export CLOUDFLARED_CONFIG="/home/you/.cloudflared/config.yml"
   # opcionális — felülírja az OmniRoute által jelentett állomásnevet; ellenkező esetben
   # a konfiguráció első ingress szabályából olvassa be:
   # export CLOUDFLARED_HOSTNAME="ai.example.com"
   ```

   Az alagutat ugyanúgy engedélyezheti, mint egy gyors alagutat (REST /
   irányítópult / az alábbi CLI). Az elnevezett alagút nem bocsát ki kinyerhető
   nyilvános URL-t, ezért a készenléti állapotot a cloudflared regisztrált
   peremhálózati kapcsolata alapján észleli a rendszer, a `publicUrl`/`apiUrl`
   értékét pedig a `CLOUDFLARED_HOSTNAME` (vagy a konfiguráció első ingress
   állomásneve) alapján jelenti.

### Engedélyezés / letiltás REST használatával

A végpont különálló `start`/`stop` útvonalak helyett
`{action: "enable" | "disable"}` törzset használ. Kezelői hitelesítés
(rendszergazdai munkamenet vagy rendszergazdai API-kulcs) szükséges.

```bash
# Engedélyezés
curl -X POST http://localhost:20128/api/tunnels/cloudflared \
  -H "Content-Type: application/json" \
  -H "Cookie: auth_token=..." \
  -d '{"action":"enable"}'

# Állapot
curl http://localhost:20128/api/tunnels/cloudflared \
  -H "Cookie: auth_token=..."

# Letiltás
curl -X POST http://localhost:20128/api/tunnels/cloudflared \
  -H "Content-Type: application/json" \
  -H "Cookie: auth_token=..." \
  -d '{"action":"disable"}'
```

Vagy az irányítópulton keresztül: **Beállítások → Alagutak → Cloudflare**.

### Opcionális környezeti változók

| Változó                                              | Cél                                                                                                                                                                                     |
| ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `CLOUDFLARED_BIN`                                    | Felülírja a bináris fájl elérési útját. Ha be van állítva és érvényes, az OmniRoute ezt használja a letöltés helyett.                                                                   |
| `CLOUDFLARED_PROTOCOL` / `TUNNEL_TRANSPORT_PROTOCOL` | Átviteli protokoll (alapértelmezett: `http2`; további lehetőségek: `quic`, `auto`).                                                                                                     |
| `CLOUDFLARED_CONFIG`                                 | A helyileg kezelt cloudflared `config.yml` elérési útja. Ha be van állítva, az OmniRoute egy **elnevezett/állandó** alagutat (`tunnel --config <path> run`) futtat gyorsalagút helyett. |
| `CLOUDFLARED_HOSTNAME`                               | Felülírja az elnevezett alagút által jelentett nyilvános állomásnevet (pl. `ai.example.com`). Ha nincs beállítva, a konfiguráció első `ingress` állomásnevéből olvassa ki.              |

## 2. ngrok

`src/lib/ngrokTunnel.ts`**`@ngrok/ngrok` SDK** (folyamatban, nincs CLI alfolyamat). A natív modult lustán importálják az első indításkor, így az előre beépített binárisok nélküli platformok nem törik meg az alkalmazást rendszerindításkor.

### Előfeltételek

1. Regisztráljon a <https://ngrok.com>.
2. Másolja ki a hitelesítési kódot a ngrok irányítópultjáról.
3. Adja meg az alábbi módon:
   - `.env`: `NGROK_AUTHTOKEN=<token>`, vagy
   - Műszerfal:** Beállítások → Alagutak → ngrok** , vagy
   - REST body (one-shot): `{"action":"enable","authToken":"<token>"}`, csak erről a gépről vagy annak helyi hálózatáról fogadható el (loopback vagy privát LAN, soha nem fordított proxyn keresztül). A távoli irányítópult lehetővé teszi az alagutat a kiszolgáló `NGROK_AUTHTOKEN` jével.

Ha egyik sincs beállítva, az állapot `phase: "needs_auth"` értékkel tér vissza.

### Engedélyezés / letiltás REST keresztül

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

A válasz tartalmazza a hozzárendelt `publicUrl` (pl. `https://abcd-1234.ngrok-free.app`). Az egyéni tartományokat, régiókat és házirendszabályokat a ngrok irányítópulton kell konfigurálni. — OmniRoute maga csak a helyi URL célt továbbítja a SDK nek.

## 3. Tailscale tölcsér

`src/lib/tailscaleTunnel.ts` hangszereli a rendszert `tailscale` CLI, hogy felfedje a helyi API portot** Tölcsér** (Tailscale nyilvános internetes kilépése a kiszolgáláshoz). Támogatja a teljes életciklust: telepítés, bejelentkezés, démon indítás, engedélyezés, letiltás.

A megvalósítás `tailscale funnel --bg <port>` (háttér mód) hívja meg. A nyilvános URL `https://<machine>.<tailnet>.ts.net/` alakú.

### Előfeltételek

1. Telepítse Tailscale (vagy hagyja, hogy OmniRoute tegye meg — lásd lent `install` végpontot).
2. Jelentkezzen be (`tailscale login` vagy OmniRoute `login` végpontján keresztül).
3. Engedélyezze a tölcsért a hátsó hálózathoz a Tailscale felügyeleti konzolban:
   <https://login.tailscale.com/admin/settings/features>.

Linux és macOS a démon (`tailscaled`) `sudo` igényel a vezérléshez. A POST végpontok elfogadnak egy opcionális `sudoPassword` mezőt, amelyet OmniRouteMITM jelszó-gyorsítótárába (`getCachedPassword` / `setCachedPassword`) továbbít a hívás idejére. Windows a `C:\Program Files\Tailscale\tailscale.exe` alapértelmezett szolgáltatástelepítését használja.

### A változtatás engedélyezése és leállítása

OmniRoute egy bejegyzést kezel Tailscale-ben: `/` a 443-as porton, a saját API portjára mutatva.

**Engedélyezés** megnyitja azt a bejegyzést. Ha a 443-as portot már használja egy másik Tailscale bejegyzés, vagy ha az aktuális bejegyzések nem olvashatók, akkor `409` válaszol az indoklással, és semmit sem változtat.

**Stop** bezárja a bejegyzést, majd újra elolvassa a bejegyzéseket a megerősítéshez. Ha ezt nem lehet megerősíteni, akkor `500` választ ad, az alagút engedélyezettként marad megjelölve, és `tailscale funnel status` segítségével ellenőrizheti az állapotot. A válasznak még két mezője van:

| Mező     | Érték            | Jelentése                                                                          |
| -------- | ---------------- | ---------------------------------------------------------------------------------- |
| `funnel` | `closed`         | A tölcsér zárva van                                                                |
| `funnel` | `closed_port`    | A tölcsér zárva van, és a tölcsér most ki van kapcsolva a teljes 443-as porton     |
| `funnel` | `open_elsewhere` | OmniRoute bejárata zárva van, de egy másik nyitva tartja a 443-as portot           |
| `daemon` | `stopped`        | OmniRoute elindította `tailscaled`, és véget is ért                                |
| `daemon` | `not_ours`       | OmniRoute nem indította el `tailscaled`, így tovább fut                            |
| `daemon` | `needs_password` | OmniRoute elindította `tailscaled`, de `sudoPassword` van szüksége a leállításához |
| `daemon` | `unverified`     | Nem biztos, hogy OmniRoute elkezdte `tailscaled`, vagy hogy véget ért              |
| `daemon` | `kept_in_use`    | OmniRoute elindította `tailscaled`, de ezen keresztül valami mást szolgálnak ki    |

Windows-n Tailscale az egész gép szolgáltatása, és OmniRoute soha nem állítja le.

### REST végpontok

Tailscale gazdagabb felülettel rendelkezik, mint a többi háttérprogram, mivel a telepítés, a bejelentkezés, a démon és az alagút különálló kérdések.

| Végpont                               | Módszer | Cél                                                                                          |
| ------------------------------------- | ------- | -------------------------------------------------------------------------------------------- |
| `/api/tunnels/tailscale`              | `GET`   | Összesített alagútállapot (`phase`, `tunnelUrl`, `apiUrl` stb.)                              |
| `/api/tunnels/tailscale/check`        | `GET`   | Alsó szintű ellenőrzés: telepítve? bejelentkezve? démon fut?                                 |
| `/api/tunnels/tailscale/install`      | `POST`  | Telepítse Tailscale (SSE által közvetített folyamatban lévő események) — Linux/macOS         |
| `/api/tunnels/tailscale/start-daemon` | `POST`  | Indítsa `tailscaled` t Linux/macOS                                                           |
| `/api/tunnels/tailscale/login`        | `POST`  | Indítsa el a bejelentkezési folyamatot; visszaadja `authUrl` a böngészőben való megnyitáshoz |
| `/api/tunnels/tailscale/enable`       | `POST`  | Indítsa el a tölcsért a API porthoz                                                          |
| `/api/tunnels/tailscale/disable`      | `POST`  | Állítsa le a tölcsért                                                                        |

Minden Tailscale végponthoz felügyeleti hitelesítés szükséges (lásd: `routeUtils.ts :: requireTailscaleAuth`).

Példa engedélyezése:

```bash
curl -X POST http://localhost:20128/api/tunnels/tailscale/enable \
  -H "Content-Type: application/json" \
  -H "Cookie: auth_token=..." \
  -d '{"sudoPassword":"<linux-pwd>","port":20128}'
```

Ha a tölcsér nincs engedélyezve a felügyeleti konzolban, a válasz `funnelNotEnabled: true` és a `enableUrl` tartalmazza a böngészőben való megnyitáshoz.

### Opcionális env vars

| Változó         | Cél                                            |
| --------------- | ---------------------------------------------- |
| `TAILSCALE_BIN` | A `tailscale` bináris elérési út felülbírálása |

## Végpont összefoglaló

| Végpont                               | Módszer | Test                                | Auth        |
| ------------------------------------- | ------- | ----------------------------------- | ----------- |
| `/api/tunnels/cloudflared`            | `GET`   | —                                   | menedzsment |
| `/api/tunnels/cloudflared`            | `POST`  | `{action: "enable" \| "disable"}`   | menedzsment |
| `/api/tunnels/ngrok`                  | `GET`   | —                                   | menedzsment |
| `/api/tunnels/ngrok`                  | `POST`  | `{action, authToken?}`              | menedzsment |
| `/api/tunnels/tailscale`              | `GET`   | —                                   | menedzsment |
| `/api/tunnels/tailscale/check`        | `GET`   | —                                   | menedzsment |
| `/api/tunnels/tailscale/install`      | `POST`  | `{sudoPassword?}` (SSE)             | menedzsment |
| `/api/tunnels/tailscale/start-daemon` | `POST`  | `{sudoPassword?}`                   | menedzsment |
| `/api/tunnels/tailscale/login`        | `POST`  | `{hostname?}`                       | menedzsment |
| `/api/tunnels/tailscale/enable`       | `POST`  | `{sudoPassword?, hostname?, port?}` | menedzsment |
| `/api/tunnels/tailscale/disable`      | `POST`  | `{sudoPassword?}`                   | menedzsment |

Nincs központi `/api/settings/tunnels` végpont — minden háttér független.

A ngrok `POST` csak a visszacsatolásból vagy a privát LAN ből fogad `authToken` a törzsben; egy távoli hívó megkapja `403`, és engedélyezi az alagutat a szerver `NGROK_AUTHTOKEN` jével.

## Az OAuth-visszahívás szempontjai

Amikor alagúton keresztül teszi elérhetővé az OmniRoute-ot, az irányítópultnak és az OAuth-folyamatoknak
a **nyilvános** állomásnév alapján kell összeállítaniuk a visszahívási URL-eket, nem a `localhost` alapján. Ellenkező esetben
az OAuth-szolgáltató egy olyan URL-re irányítja vissza a felhasználót, amelyet a kiszolgálói nem tudnak elérni,
és a kézfogás meghiúsul.

Az irányítópulton végzett módosításokhoz és a beállítások mentéséhez nem szükséges rögzíteni az alagút állomásnevét a
`NEXT_PUBLIC_BASE_URL` változóban. A hitelesített irányítópult azonos eredetű, nem biztonságos
kéréseket küld egy munkamenethez kötött CSRF-tokennel, így az ideiglenes Cloudflare Quick Tunnel
állomásnevek a bejelentkezés után továbbra is használhatók a normál felületi kezeléshez.

Állítsa be:

```bash
NEXT_PUBLIC_BASE_URL=https://<az-alagút-állomásneve>
```

majd az OAuth elindítása előtt indítsa újra az OmniRoute-ot. Az ideiglenes Cloudflare Quick
Tunnelek URL-je minden újraindítás után megváltozik, ezért éles OAuth-használathoz részesítse előnyben a fenntartott
domainnel rendelkező ngrokot vagy a Tailscale Funnelt.

## Állapot és monitorozás

Az irányítópult az alagutak állapotát a **Beállítások → Alagutak** alatt jeleníti meg:

- Az aktív háttérrendszer(ek) és az aktuális `phase` (`stopped`, `starting`, `running`,
  `needs_auth`, `error`).
- Az aktuális nyilvános URL és az abból származtatott API-URL (`<publicUrl>/v1`).
- Az a helyi cél-URL, amelyre az alagút továbbít.
- Az utolsó hibaüzenet, ha van.

Programozott monitorozáshoz rendszeresen kérdezze le a háttérrendszerenkénti `GET` végpontokat. Egynél
több háttérrendszer egyidejű futtatása engedélyezett; az OmniRoute mindegyiket
függetlenül követi nyomon.

## Hibaelhárítás

### "Cloudflared bináris nem található"

OmniRoute megkísérli az automatikus telepítést az első használatkor. Ha a telepítés le van tiltva (korlátozott hálózat, nincs GitHub hozzáférés), töltse le manuálisan `cloudflared` innen
<https://github.com/cloudflare/cloudflared/releases> és állítsa be
`CLOUDFLARED_BIN=/path/to/cloudflared`.

### "ngrok: hitelesítés szükséges"

`phase: "needs_auth"` azt jelenti, hogy nem található hitelesítő. Állítsa be `NGROK_AUTHTOKEN` `.env`-ben, konfigurálja a műszerfalon keresztül, vagy erről a gépről vagy annak helyi hálózatáról adja át `authToken` az engedélyezési POST törzsben.

### "tailscale: tölcsér nincs engedélyezve"

Ha az engedélyezési válasz tartalmazza `funnelNotEnabled: true`, a tölcsér le van tiltva a hátsó hálózatnál. Nyissa meg a visszaküldött `enableUrl` (vagy a felügyeleti konzol szolgáltatásoldalát), és kapcsolja be a tölcsért.

### "A 443-as portot már használja egy másik Tailscale bejegyzés"

Futtassa `tailscale serve status`, hogy megtudja, mi használja a 443-as portot. Helyezze át a bejegyzést egy másik portra, vagy kapcsolja ki, majd engedélyezze újra a tölcsért.

### Alagút URL változások szünet OAuth

Használja ngrok lefoglalt domainnel vagy Tailscale tölcsérrel (mindkettő csomópontonként stabil). Cloudflare gyorsalagutak tervezésüknél fogva múlékonyak, és nem ajánlottak hosszú élettartamú OAuth visszahívásokhoz.

### Engedély megtagadva a Linux/macOS Tailscale számára

`tailscaled` nak root kell. Adja meg `sudoPassword` a megfelelő POST végponthoz, vagy futtassa saját maga a démont (`sudo systemctl start tailscaled`).

## Lásd még

- [PROXY_GUIDE.md](./PROXY_GUIDE.md) — kimenő proxy (1proxy, SOCKS5, HTTP) a kimenő
  forgalomhoz.
- [ENVIRONMENT.md](../reference/ENVIRONMENT.md) — a környezeti változók teljes listája,
  beleértve a `NEXT_PUBLIC_BASE_URL` változót.
- [FLY_IO_DEPLOYMENT_GUIDE.md](./FLY_IO_DEPLOYMENT_GUIDE.md),
  [DOCKER_GUIDE.md](../guides/DOCKER_GUIDE.md) — az alagútkezelés alternatívái stabil,
  nyilvános üzemeltetéshez.
- Forrás: `src/lib/{cloudflaredTunnel,ngrokTunnel,tailscaleTunnel}.ts`,
  `src/app/api/tunnels/`.
