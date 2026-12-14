# 🖥️ Control Remoto

Sistema **cliente-servidor en Java** para monitorear y controlar equipos remotos por red: el servidor ve la pantalla de los clientes y les envía comandos.

## Funciones

- Servidor con **interfaz gráfica** y login de administrador (contraseñas con **BCrypt**).
- El cliente envía su pantalla en tiempo real; el servidor la recibe y puede **grabarla en video**.
- El servidor envía comandos que el cliente ejecuta.
- Registro de conexiones en base de datos (**H2** o **MySQL**).

## Arquitectura

Aplica patrones de diseño: **Factory / Abstract Factory** (conexiones y manejadores), **DAO**, **Observer**.

```
server/
├── manejadores/    # Conexión, recepción de pantalla, envío de comandos
├── database/       # Fábricas H2 / MySQL
├── dao/            # Acceso a datos
├── observadores/   # Observer de clientes
└── gui/            # Interfaz Swing
cliente/            # Aplicación cliente (captura y comandos)
```

## Tecnologías

Java · Maven · Swing · Sockets · JavaCV/FFmpeg · H2 · MySQL · jBCrypt

## Cómo ejecutarlo

```bash
git clone https://github.com/tiagoshan/control-remoto.git
# Servidor
cd control-remoto/server && mvn package   # luego ejecutar ServidorPrincipal
# Cliente
cd ../cliente/Client && mvn package       # luego ejecutar AplicacionCliente
```

Por defecto usa H2 embebida. Para MySQL, configura `database.properties`.

> ⚠️ Proyecto académico. Úsalo solo en equipos propios o con autorización.
