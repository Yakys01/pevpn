# 🇵🇪 upvpn

[🇬🇧 English](README.en.md) | **🇵🇪 Español**

Proxy HTTP local que aprovecha el túnel VPN de una extensión de Brave (Urban VPN,
TunnelBear, VPN Browser) para que cualquier proceso pueda usarlo con `http_proxy`
— los navegadores ignoran el proxy de la extensión fuera del navegador.

## ⚙️ Cómo funciona

upvpn lee las credenciales de sesión de la extensión desde el almacenamiento de
Brave (`Local Extension Settings/<extension-id>`), las inyecta en el proxy
upstream y las renueva cuando recibe un `407`. VPN Browser es la excepción: su
token solo vive en la memoria del service worker, así que upvpn genera uno nuevo
a través de la API de la propia extensión usando el `securityToken` y la firma
`signature` del servidor que encuentra en el almacenamiento.

## 📋 Requisitos

- 🦁 Brave con una extensión soportada instalada y conectada.
- 🐹 Go 1.26 para compilar desde el código fuente.

## 🔨 Compilación

```sh
go build -o ~/.local/bin/upvpn ./cmd/upvpn
```

O instalar directamente:

```sh
go install github.com/xeri/upvpn/cmd/upvpn@latest
```

## 🚀 Uso

```sh
upvpn serve --port 8888        # proxy local (por defecto 127.0.0.1:8888)
upvpn curl -s https://api.ipify.org   # one-shot: ejecuta un comando con el proxy
upvpn --show                   # proveedores, endpoints, estado
upvpn --json                   # igual que --show, en JSON
upvpn --check                  # prueba HTTPS por proveedor, PASS si la IP de salida es su proxy
upvpn --self-test              # igual que --check, más una prueba HTTP plana
upvpn --print-config           # configuración efectiva (defaults + archivo + flags)
```

Luego apunta cualquier herramienta al proxy:

```sh
export http_proxy=http://127.0.0.1:8888 https_proxy=$http_proxy
curl https://api.ipify.org
```

### 🐧 Linux / WSL

En Linux nativo, `upvpn serve --port 8888` detecta Brave en
`~/.config/BraveSoftware/Brave-Browser`.

Si Brave está en Windows y upvpn corre en WSL, apunta `UPVPN_BRAVE_ROOT` a la
carpeta `User Data` de tu perfil de Windows (un nivel arriba de los perfiles, no
a `Default`). Esta línea la resuelve sin escribir tu usuario:

```sh
export UPVPN_BRAVE_ROOT="$(wslpath "$(cmd.exe /c 'echo %USERPROFILE%' 2>/dev/null | tr -d '\r')")/AppData/Local/BraveSoftware/Brave-Browser/User Data"
upvpn serve --port 8888
```

Para que Windows también pueda usar el proxy, haz que escuche en todas las
interfaces (queda sin auth; ver Límites):

```sh
upvpn serve --bind 0.0.0.0 --port 8888
```

Y en otra terminal de WSL:

```sh
export http_proxy=http://127.0.0.1:8888 https_proxy=$http_proxy
curl -s https://api.ipify.org
```

### 🪟 Windows

Con upvpn corriendo en WSL con `--bind 0.0.0.0`, en PowerShell:

```powershell
$ip = (wsl hostname -I).Trim().Split()[0]
$env:HTTP_PROXY = "http://${ip}:8888"
$env:HTTPS_PROXY = $env:HTTP_PROXY
curl.exe -s https://api.ipify.org
```

Para aplicaciones gráficas, configura el proxy manual en
**Configuración → Red e Internet → Proxy** con la IP que devuelve
`wsl hostname -I` y el puerto `8888`. La IP puede cambiar al reiniciar WSL;
`localhost:8888` también funciona con el reenvío de localhost de WSL.

## 🛠️ Configuración

`~/.config/upvpn/config.json` (opcional; se usan los valores por defecto si no existe):

```json
{
  "bind": "127.0.0.1",
  "port": 8888,
  "providers": [{ "name": "urbanvpn" }, { "name": "tunnelbearvpn" }],
  "selector": { "strategy": "round-robin", "maxFails": 1, "failTimeoutSeconds": 30 }
}
```

Precedencia: flags > env > archivo > defaults. Variables de entorno:
`UPVPN_PROVIDER`, `UPVPN_BIND`, `UPVPN_PORT`, `UPVPN_PROFILE_DIR`,
`UPVPN_EXTENSION_ID`, `UPVPN_CONFIG`, `UPVPN_BRAVE_ROOT`.

`strategy` puede ser `round-robin` (por defecto) o `random`. Un objetivo que falla
`maxFails` veces se omite durante `failTimeoutSeconds`; una petición exitosa lo
reactiva.

## 🌐 Proveedores

| nombre | extensión | enlace | proxy | auth |
|---|---|---|---|---|
| `urbanvpn` | Urban VPN Proxy | [urban-vpn.com](https://www.urban-vpn.com/) | `http` en el servidor elegido | Basic, token como usuario, `1` como contraseña |
| `tunnelbearvpn` | TunnelBear VPN | [tunnelbear.com](https://www.tunnelbear.com/) | `https` (TLS) en el puerto 8080 | Basic, `vpn_token` en ambos campos |
| `vpnbrowser` | VPN Browser | [vpn-browser.com](https://vpn-browser.com/) | `http` en el servidor actual (puerto 80) | Basic, token generado por API como usuario, `1` como contraseña |

Las extensiones se detectan automáticamente: upvpn escanea todos los perfiles de
Brave buscando el id de la extensión. En Linux usa
`~/.config/BraveSoftware/Brave-Browser`; si Brave está en Windows (por ejemplo,
con upvpn en WSL), define `UPVPN_BRAVE_ROOT` a la carpeta `User Data`. La
extensión del navegador debe estar en ejecución y conectada; upvpn solo lee su
almacenamiento, no la inicia ni la configura.

Cuando una extensión no se detecta (o está instalada pero no conectada), upvpn
registra un error nombrándola y enlazando la dirección de arriba, por ejemplo:

```
level=ERROR msg="upvpn: provider unavailable" err="tunnelbearvpn: extension not detected; install and connect it in Brave (https://www.tunnelbear.com/)"
```

## ⚠️ Límites

- Por defecto escucha solo en `127.0.0.1`. Cualquier proceso local puede usarlo
  sin auth; con `--bind 0.0.0.0` queda expuesto a la red, también sin auth.
- Usar el túnel fuera de la app puede violar los ToS del proveedor.
- Una petición por conexión de cliente; sin soporte SOCKS/HTTPS entrante.

## 🤝 Contribuir

Ver [CONTRIBUTING.md](CONTRIBUTING.md).

## 📄 Licencia

[MIT](LICENSE) © 2026 xeri
