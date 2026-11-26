# Cómo levantar la app localmente (Docker)

Esta es la forma recomendada de correr la app en tu equipo: todo vive
en contenedores Docker, así que no necesitas instalar Node ni
dependencias a mano.

## 1. Asegúrate que Docker Desktop esté corriendo

Si no ves el ícono de la ballena en la bandeja del sistema, ábrelo:

- Busca "Docker Desktop" en el menú de inicio, **o**
- Desde PowerShell:
  ```powershell
  Start-Process "C:\Program Files\Docker\Docker\Docker Desktop.exe"
  ```

Espera uno o dos minutos a que el ícono deje de animarse (indica que
el motor ya está listo). Puedes confirmarlo corriendo:

```
docker ps
```

Si responde sin error (aunque la lista salga vacía), el motor está
arriba y puedes seguir al siguiente paso.

## 2. Levanta los contenedores

Desde la raíz del proyecto:

```
docker compose up --build -d
```

- `--build` reconstruye las imágenes si cambiaste código, Dockerfile
  o dependencias. Si no cambiaste nada de eso, puedes omitirlo y
  arrancará más rápido.
- `-d` deja los contenedores corriendo en segundo plano (detached).

## 3. Verifica que esté arriba

```
docker compose ps
docker compose logs backend --tail 30
docker compose logs frontend --tail 30
```

Deberías ver `Backend escuchando en puerto 4000` y `VITE ... ready`.

## 4. Abre la app

- Frontend: http://localhost:5173
- Backend API: http://localhost:4000/api
- Formulario público de solicitudes: http://localhost:5173/solicitar

## 5. Para detenerla

```
docker compose down
```

Los datos (base SQLite) se guardan en `backend/data/inventory.db` y
persisten entre reinicios, aunque hagas `docker compose down`.
