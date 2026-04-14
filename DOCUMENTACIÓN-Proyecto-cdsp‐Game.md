
# Cyber Defense Simulation Protocol
Internet: Arquitectura y Protocolos · 2026-1  
Universidad EAFIT

**Integrantes:**
- Esteban Villa
- Sahian Salome
- Andrés Echeverri
- Juan José Restrepo

---

## Tabla de contenido

1. [[Descripción general](https://claude.ai/chat/6720ef4d-6c26-4234-9963-59485e6b96e6#descripci%C3%B3n-general)](#descripción-general)
2. [[Arquitectura del sistema](https://claude.ai/chat/6720ef4d-6c26-4234-9963-59485e6b96e6#arquitectura-del-sistema)](#arquitectura-del-sistema)
3. [[Protocolo CDSP](https://claude.ai/chat/6720ef4d-6c26-4234-9963-59485e6b96e6#protocolo-cdsp)](#protocolo-cdsp)
4. [[Componentes del sistema](https://claude.ai/chat/6720ef4d-6c26-4234-9963-59485e6b96e6#componentes-del-sistema)](#componentes-del-sistema)
5. [[Estructura del repositorio](https://claude.ai/chat/6720ef4d-6c26-4234-9963-59485e6b96e6#estructura-del-repositorio)](#estructura-del-repositorio)
6. [[Flujo del juego](https://claude.ai/chat/6720ef4d-6c26-4234-9963-59485e6b96e6#flujo-del-juego)](#flujo-del-juego)
7. [[Decisiones de diseño](https://claude.ai/chat/6720ef4d-6c26-4234-9963-59485e6b96e6#decisiones-de-dise%C3%B1o)](#decisiones-de-diseño)

---

## Descripción general

CDSP Game es un simulador interactivo multijugador de ciberseguridad desarrollado sobre Internet. El sistema permite que múltiples jugadores se conecten a un servidor central y participen en una simulación donde unos asumen el rol de **atacantes** y otros de **defensores** dentro de un plano que representa un centro de datos.

El proyecto integra múltiples protocolos y servicios cooperando entre sí, tal como ocurre en un servicio real de Internet:

- Un protocolo de aplicación propio (CDSP) implementado sobre TCP
- Un servicio de resolución de nombres (DNS propio sobre UDP)
- Un servicio de autenticación desacoplado del servidor de juego
- Clientes en dos lenguajes diferentes (Python y C)

---

## Arquitectura del sistema

El sistema está compuesto por cuatro componentes que interactúan entre sí:

```
┌─────────────────┐     TCP 9090      ┌──────────────────┐
│  Auth Server    │◄──────────────────│                  │
│  (Python)       │                   │  Servidor CDSP   │
└─────────────────┘                   │  (C)             │
                                      │  Puerto 8080     │
┌─────────────────┐     UDP 5354      │                  │
│  DNS Server     │◄──────────────────│                  │
│  (C)            │                   └──────────────────┘
└─────────────────┘                          ▲
                                             │ TCP 8080
                              ┌──────────────┴──────────────┐
                              │                             │
                    ┌─────────┴──────┐          ┌──────────┴──────┐
                    │ Cliente Python │          │   Cliente C     │
                    │ (GUI tkinter)  │          │   (consola)     │
                    └────────────────┘          └─────────────────┘
```

### Flujo de conexión

1. El **DNS server** arranca primero y espera registros
2. El **servidor CDSP** arranca y se registra en el DNS con `REGISTER server.cdsp 8080`
3. El **cliente Python** resuelve `server.cdsp` via UDP consultando al DNS, obtiene la IP y se conecta por TCP
4. El **auth server** atiende consultas del servidor CDSP cuando un jugador hace `AUTH`

---

## Protocolo CDSP

CDSP (Cyber Defense Simulation Protocol) es el protocolo de capa de aplicación diseñado e implementado para este proyecto. Opera sobre TCP usando la API de Sockets Berkeley.

### Justificación de TCP

Se eligió TCP (`SOCK_STREAM`) porque ninguna acción del juego puede perderse ni llegar desordenada. Un `ATTACK` o `MITIGATE` extraviado corrompería el estado compartido de la partida.

### Formato de mensajes

Cada mensaje es una línea de texto plano en UTF-8, terminada con `\n`:

```
VERBO [PARAM1 PARAM2 ...]\n
```

### Mensajes del cliente al servidor

| Verbo | Parámetros | Descripción |
|-------|-----------|-------------|
| `AUTH` | `username` | Autenticarse. El servidor consulta al auth server y devuelve el rol |
| `LIST_ROOMS` | — | Listar salas activas |
| `CREATE_ROOM` | — | Crear una nueva sala |
| `JOIN` | `room_id rol` | Unirse a una sala |
| `MOVE` | `dx dy` | Mover al jugador. `dx` y `dy` son enteros en `[-1, 1]` |
| `SCAN` | — | Solo atacantes. Detecta recursos en las 8 celdas adyacentes |
| `ATTACK` | `resource_id` | Solo atacantes. Lanza ataque sobre un recurso en la celda actual |
| `MITIGATE` | `resource_id` | Solo defensores. Mitiga un recurso bajo ataque en la celda actual |
| `STATUS` | — | Consultar posición y sala actual |
| `QUIT` | — | Desconexión limpia |

### Mensajes del servidor al cliente

| Verbo | Parámetros | Descripción |
|-------|-----------|-------------|
| `OK` | `verbo [datos]` | Confirmación de operación exitosa |
| `ERR` | `codigo "mensaje"` | Operación rechazada |
| `NOTIFY` | `tipo [datos]` | Evento push sin solicitud previa |
| `SCAN_RESULT` | `found\|none [resource_id]` | Resultado del escaneo |

### Tipos de NOTIFY

| Tipo | Destinatario | Trigger |
|------|-------------|---------|
| `FOUND` | Solo el atacante | El atacante llega a la celda de un recurso |
| `ATTACK` | Todos en la sala | El atacante ejecuta ATTACK exitosamente |
| `MITIGATED` | Todos en la sala | El defensor ejecuta MITIGATE exitosamente |
| `PLAYER_JOIN` | Todos en la sala | Un jugador se une con JOIN |

### Códigos de error

| Código | Significado |
|--------|------------|
| 400 | Mensaje malformado o verbo desconocido |
| 401 | No autenticado o no está en sala |
| 403 | Acción no permitida para el rol |
| 404 | Sala o recurso no encontrado |
| 410 | Jugador no está en la celda del recurso |
| 411 | Estado incorrecto del recurso para la acción |
| 500 | Error interno del servidor |

### Ejemplos de mensajes

```
# Autenticación
C → S: AUTH juan\n
S → C: OK AUTH "juan" ROLE=attacker\n

# Crear y listar salas
C → S: CREATE_ROOM\n
S → C: OK CREATE_ROOM room_001\n
C → S: LIST_ROOMS\n
S → C: OK LIST_ROOMS 1 room_001\n

# Unirse a sala
C → S: JOIN room_001 attacker\n
S → C: OK JOIN room_001 ROLE=attacker POS=0,0\n

# Movimiento
C → S: MOVE 1 0\n
S → C: OK MOVE POS=1,0\n

# Ataque y notificación
C → S: ATTACK srv_01\n
S → C: OK ATTACK srv_01\n
S → defensor: NOTIFY ATTACK srv_01\n

# Mitigación
C → S: MITIGATE srv_01\n
S → C: OK MITIGATE srv_01\n
S → atacante: NOTIFY MITIGATED srv_01\n
```

### Estados del jugador

```
CONECTADO → AUTENTICADO → EN LOBBY → EN SALA → EN JUEGO
```

---

## Componentes del sistema

### Servidor principal (`server/`)

Implementado en C usando exclusivamente la API de Sockets Berkeley. Acepta múltiples clientes concurrentes usando hilos POSIX (`pthread`), uno por cliente.

**Archivos:**

- `main.c` — punto de entrada, gestión de sockets, hilos y logging
- `protocol.c / protocol.h` — parseo de mensajes CDSP y construcción de respuestas
- `game.c / game.h` — estado del juego en memoria (salas, jugadores, recursos)
- `dns_server.c / dns_server.h` — servidor DNS sobre UDP

**Logging:** el servidor registra en consola y en archivo todas las peticiones y respuestas con el formato `[IP:puerto] Recibido/Enviado: mensaje`.

**Parámetros de ejecución:**
```bash
./server <puerto> <archivoDeLogs>
```

**Resolución de nombres:** el servidor usa `getaddrinfo()` en vez de IPs hardcodeadas, cumpliendo el Req. 3. Si la resolución falla, maneja la excepción sin terminar su ejecución.

**Recursos críticos en el plano:**

| ID | Posición |
|----|----------|
| `srv_01` | 5, 5 |
| `srv_02` | 15, 15 |

### Servicio de autenticación (`auth-server/`)

Implementado en Python. Servidor TCP simple que recibe un `username`, lo busca en `users.json` y devuelve el rol asignado. El servidor CDSP consulta este servicio cada vez que un cliente hace `AUTH`, garantizando que los usuarios no se almacenen localmente.

**Puerto:** 9090

**Usuarios disponibles:**

| Usuario | Rol |
|---------|-----|
| `juan` | `attacker` |
| `andres` | `defender` |

**Protocolo interno:**
```
Cliente → Auth: "juan\n"
Auth → Cliente: "OK attacker\n"
Auth → Cliente: "ERR usuario no encontrado\n"
```

### DNS Server (`server/dns_server.c`)

Servidor UDP que permite la resolución de nombres de dominio sin IPs hardcodeadas. Implementado en C.

**Puerto:** 5354

**Operaciones soportadas:**

| Comando | Descripción |
|---------|------------|
| `REGISTER hostname puerto` | Registra un servicio |
| `QUERY hostname` | Consulta la IP de un servicio |

**Ejemplo:**
```
# Registro (del servidor al DNS)
REGISTER server.cdsp 8080
→ OK REGISTER

# Consulta (del cliente al DNS)  
QUERY server.cdsp
→ ANSWER server.cdsp 127.0.0.1 8080
```

### Cliente Python (`client-python/`)

Implementado en Python con interfaz gráfica usando tkinter. Se compone de tres archivos:

- `client.py` — punto de entrada, carga variables de entorno
- `network.py` — conexión TCP al servidor y resolución DNS via UDP
- `gui.py` — interfaz gráfica con tablero, movimiento y acciones

**Características de la GUI:**
- Tablero de 20x20 celdas
- Movimiento con flechas direccionales
- Los defensores ven los recursos críticos marcados en verde desde que entran
- Los atacantes descubren recursos usando SCAN y movimiento
- Campo Resource ID con auto-selección al llegar a la celda de un recurso
- Log de mensajes en tiempo real

**Estados visuales de los recursos:**

| Color | Estado |
|-------|--------|
| Verde | Safe |
| Amarillo | Bajo ataque |
| Azul | Mitigado |

### Cliente C (`auth-cliente-c/`)

Implementado en C. Cliente de consola que se conecta al servidor CDSP y permite enviar comandos manualmente. Cubre el requisito de clientes en al menos dos lenguajes diferentes.

---

## Estructura del repositorio

```
cdsp-game/
├── server/
│   ├── main.c
│   ├── protocol.c / protocol.h
│   ├── game.c / game.h
│   ├── dns_server.c / dns_server.h
│   └── Makefile
├── client-python/
│   ├── client.py
│   ├── network.py
│   └── gui.py
├── auth-server/
│   ├── auth_server.py
│   └── users.json
├── auth-cliente-c/
│   └── client.c
├── .env.example
├── run.sh
└── README.md
```

### Ramas de Git

```
main          ← código estable, entrega final
dev           ← rama de integración
  └── server        ← servidor C (P1 y P2)
  └── client-python ← cliente Python (P3)
  └── auth-cliente-c ← auth server y cliente C (P4)
```

---

## Flujo del juego

### Estados del plano

El plano es una grilla de **20x20 celdas**. Cada jugador inicia en la posición `0,0`. Los recursos críticos están en posiciones fijas conocidas solo por los defensores.

### Secuencia de juego

```
1. Atacante y defensor se autentican (AUTH)
2. Atacante crea una sala (CREATE_ROOM)
3. Defensor lista salas y se une (LIST_ROOMS → JOIN)
4. Atacante explora el plano con MOVE y SCAN
5. Atacante llega a la celda del recurso → recibe NOTIFY FOUND
6. Atacante ejecuta ATTACK → todos reciben NOTIFY ATTACK
7. Defensor se mueve al recurso y ejecuta MITIGATE
8. Todos reciben NOTIFY MITIGATED
```

---

## Decisiones de diseño

**TCP sobre UDP para el protocolo CDSP:** se eligió TCP porque la pérdida de mensajes como `ATTACK` o `MITIGATE` corrompería el estado del juego. La confiabilidad es prioritaria sobre la velocidad.

**UDP para el DNS:** el DNS usa UDP porque es el protocolo estándar para resolución de nombres, y las consultas son cortas y no requieren conexión persistente.

**Auth server separado:** los usuarios no se almacenan en el servidor de juego. Cada `AUTH` abre una conexión TCP al auth server, consulta el rol y cierra la conexión 

**Roles hardcodeados en `users.json`:** Como se indicó en clase, los jugadores pueden ya estar creados en una base de datos y que la autenticación puede ser sin password. Se usó un JSON simple como base de datos.

**`getaddrinfo()` en vez de IPs hardcodeadas:** tanto el servidor CDSP (al conectarse al auth server) como el cliente Python (al conectarse al servidor) usan resolución de nombres en vez de IPs directas, cumpliendo el Req. 3.