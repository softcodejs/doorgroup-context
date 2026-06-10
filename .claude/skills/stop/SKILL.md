---
name: stop
description: |
  Detiene el frontend Angular (doorgroup-ui) y la API .NET (doorgroup-api) que hayan sido
  iniciados con /run. Mata los procesos por puerto (4200 para el front, puerto detectado de
  environment.ts para la API). Triggers: "/stop", "detener proyectos", "parar el sistema",
  "stop projects", "apagar servidores".
allowed-tools: Bash, Read, PowerShell
---

# stop — Detener doorgroup-ui y doorgroup-api

Detiene los servidores del frontend y la API que estén corriendo localmente.

## Rutas de los proyectos

- **Environment frontend**: `C:/Users/jsevi/DoorGroup/repositories/doorgroup-ui/src/app/environments/environment.ts`

## Paso 1 — Detectar el puerto de la API

Lee `environment.ts` para obtener el puerto de la API (igual que en `/run`):

```bash
grep -v '^\s*//' C:/Users/jsevi/DoorGroup/repositories/doorgroup-ui/src/app/environments/environment.ts | grep baseAPIURL
```

Extrae el puerto de la URL localhost. Si la URL no es localhost o no hay puerto explícito, usa los puertos por defecto: `7005` (https) y `5081` (http).

**Puertos a liberar:**
- **Frontend**: `4200`
- **API HTTPS**: puerto extraído (típicamente `7005`)
- **API HTTP**: `5081` (secundario del perfil https)

## Paso 2 — Detener el frontend (puerto 4200)

Busca y mata el proceso que esté usando el puerto 4200:

```powershell
$conn = Get-NetTCPConnection -LocalPort 4200 -ErrorAction SilentlyContinue
if ($conn) {
    $pid = $conn.OwningProcess | Select-Object -First 1
    Stop-Process -Id $pid -Force -ErrorAction SilentlyContinue
    Write-Output "Frontend (puerto 4200) detenido. PID: $pid"
} else {
    Write-Output "Frontend no estaba corriendo en puerto 4200."
}
```

## Paso 3 — Detener la API (puertos de la API)

Busca y mata los procesos que usen los puertos de la API. Repite para cada puerto detectado (ej. `7005` y `5081`):

```powershell
foreach ($port in @(<PUERTO_API_HTTPS>, <PUERTO_API_HTTP>)) {
    $conn = Get-NetTCPConnection -LocalPort $port -ErrorAction SilentlyContinue
    if ($conn) {
        $pid = $conn.OwningProcess | Select-Object -First 1
        Stop-Process -Id $pid -Force -ErrorAction SilentlyContinue
        Write-Output "API (puerto $port) detenida. PID: $pid"
    } else {
        Write-Output "API no estaba corriendo en puerto $port."
    }
}
```

## Paso 4 — Confirmar al usuario

Muestra un resumen de lo que se detuvo:

```
Servicios detenidos:
  Front → puerto 4200  [detenido / no estaba activo]
  API   → puerto <API_HTTPS>  [detenido / no estaba activo]
  API   → puerto <API_HTTP>   [detenido / no estaba activo]
```

## Notas

- Los pasos 2 y 3 pueden ejecutarse en **paralelo**.
- `Stop-Process` con `-Force` no pide confirmación; es seguro para procesos de desarrollo locales.
- Si ningún proceso estaba corriendo en esos puertos, infórmalo sin error.
- Usa `/run` para volver a iniciar los servicios.
