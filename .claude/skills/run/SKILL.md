---
name: run
description: |
  Inicia el frontend Angular (doorgroup-ui) y la API .NET (doorgroup-api) simultáneamente,
  verificando primero que no haya errores de compilación en ambos proyectos.
  Cambia automáticamente environment.ts al URL local de desarrollo antes de arrancar.
  La API siempre arranca en el puerto 7005 (fijo); environment.ts debe apuntarle.
  Triggers: "/run", "iniciar proyectos", "levantar el sistema", "start projects".
allowed-tools: Bash, Read, Edit, PowerShell
---

# run — Iniciar doorgroup-ui y doorgroup-api

Prepara el entorno de desarrollo, verifica compilación y arranca ambos proyectos.

## Rutas de los proyectos

- **Frontend**: `C:/Users/jsevi/DoorGroup/repositories/doorgroup-ui`
- **API**: `C:/Users/jsevi/DoorGroup/repositories/doorgroup-api/DoorGroup_API`
- **Environment frontend**: `C:/Users/jsevi/DoorGroup/repositories/doorgroup-ui/src/app/environments/environment.ts`

## URL local de desarrollo

La URL canónica para desarrollo local es:

```
https://localhost:7005
```

Esto corresponde al perfil `https` del `launchSettings.json` de la API.

---

## Paso 1 — Asegurar que environment.ts apunta al URL local

Lee el archivo `environment.ts`:

```
C:/Users/jsevi/DoorGroup/repositories/doorgroup-ui/src/app/environments/environment.ts
```

Examina el valor activo (no comentado) de `baseAPIURL`:

- Si **ya es** `https://localhost:7005`: no toques el archivo, continúa al Paso 2.
- Si **es cualquier otra cosa** (producción u otro URL): reescribe la línea de `baseAPIURL` para que quede exactamente:
  ```
  baseAPIURL:'https://localhost:7005'
  ```
  Usa la herramienta `Edit` para hacer el reemplazo mínimo: reemplaza solo la línea del `baseAPIURL` activo.

Después de la edición (o si no fue necesaria), el URL de la API es `https://localhost:7005`.

> El archivo `environment.ts` está trackeado en git pero marcado con `skip-worktree`
> (`git update-index --skip-worktree src/app/environments/environment.ts`), por lo que este
> cambio local **nunca se sube al repositorio** — en el repo queda siempre la versión de prod.
> Si git alguna vez vuelve a mostrar el archivo como modificado, re-aplicar ese comando.

---

## Paso 2 — Asegurar node_modules del frontend

Antes de compilar, verifica si existe `node_modules` en el frontend:

```powershell
Test-Path "C:\Users\jsevi\DoorGroup\repositories\doorgroup-ui\node_modules"
```

- Si **no existe**: ejecuta `npm install` en `C:/Users/jsevi/DoorGroup/repositories/doorgroup-ui` antes de continuar.
- Si **existe**: continúa directamente.

---

## Paso 3 — Verificar compilación (en paralelo)

Ejecuta ambas verificaciones al mismo tiempo:

**Angular — verificación de tipos TypeScript:**
```bash
cd C:/Users/jsevi/DoorGroup/repositories/doorgroup-ui && node_modules/.bin/tsc --noEmit --project tsconfig.app.json
```

**API .NET — compilación:**
```bash
cd C:/Users/jsevi/DoorGroup/repositories/doorgroup-api && dotnet build DoorGroup_API.sln --verbosity minimal
```

**Reglas:**
- Si Angular tiene errores de tipos: muéstralos y **detén el proceso**. No inicies ningún servidor.
- Si la API tiene errores de compilación (líneas con `error`): muéstralos y **detén el proceso**. Los warnings son aceptables.
- Si ambos pasan: continúa al Paso 4.

---

## Paso 4 — Iniciar ambos proyectos en background

Inicia los dos procesos en background de forma simultánea:

**API** — siempre en el puerto fijo 7005:
```bash
cd C:/Users/jsevi/DoorGroup/repositories/doorgroup-api/DoorGroup_API && dotnet run --urls "https://localhost:7005"
```

**Frontend** — con `--host 0.0.0.0` para escuchar en IPv4 e IPv6:
```bash
cd C:/Users/jsevi/DoorGroup/repositories/doorgroup-ui && npm run start -- --host 0.0.0.0
```

---

## Paso 5 — Confirmar al usuario

```
✓ environment.ts  → https://localhost:7005
✓ Compilación Angular: OK
✓ Compilación API: OK

Iniciando servicios...
  API   → https://localhost:7005
  Front → http://localhost:4200

Usa /stop para detener ambos procesos.
```

---

## Notas

- El puerto 7005 es **fijo** de la API. El `environment.ts` del frontend debe apuntarle — no al revés.
- El Paso 3 (compilación Angular y .NET) se ejecuta en **paralelo** ya que son independientes.
- El Paso 4 (inicio de servidores) solo se ejecuta si **ambas** compilaciones pasan sin errores.
- `--host 0.0.0.0` es necesario en `ng serve` para que Angular escuche en IPv4 e IPv6. Sin esto, solo escucha en IPv6 (`::1`) y el browser no puede conectarse por `localhost`.
- `environment.ts` está marcado con `skip-worktree` en el repo `doorgroup-ui`: los cambios locales nunca se commitean y en el repo vive siempre la versión de prod.
