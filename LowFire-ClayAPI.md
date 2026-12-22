****# LowFire ClayAPI****

> **Generalmente pensamos a una API como un puente entre dos plugins; ClayAPI es como un barco entre dos plugins.**

Un puente es rígido: obliga a ambos lados a construirse con los mismos planos, el mismo ancho y en el mismo lugar. Si un plugin ya está terminado y funcionando, cambiarlo para que encaje en un puente suele ser un dolor de cabeza.

**LowFire ClayAPI** funciona como un **barco de mensajería y carga**: no te obliga a reescribir tus plugins existentes ni a atarlos a protocolos rígidos compartidos. Cada plugin define su propio muelle (**Enviador** y **Receptor**), sube su carga al barco y **ClayAPI** se encarga de entregarla al destinatario correcto, validar permisos (`ACL`), registrar fallos (`DeadLetter`) y mantener estado compartido cuando hace falta.

Diseñada como la columna vertebral del ecosistema **LowFire** (por ejemplo, para conectar `LFLuckyCoin`, `LFEconomyPlus`, `LFLootCrates`, `LFKetto` y `LFEventManager` en *The LuckyLand II*).

---

## Tabla de contenidos

1. [Qué es y cómo funciona](#qué-es-y-cómo-funciona)
2. [Beneficios frente a una API tradicional](#beneficios-frente-a-una-api-tradicional)
3. [Modos de comunicación: Mail, Package y DataBase](#modos-de-comunicación-mail-package-y-database)
4. [Flujo transaccional seguro (4 pasos)](#flujo-transaccional-seguro-4-pasos)
5. [Requisitos técnicos](#requisitos-técnicos)
6. [Instalación paso a paso (Servidor Paper 26.1.2)](#instalación-paso-a-paso-servidor-paper-2612)
7. [Configuración de carpetas, ACL y YAML](#configuración-de-carpetas-acl-y-yaml)
8. [Tutorial completo para desarrolladores (parche mínimo)](#tutorial-completo-para-desarrolladores-parche-mínimo)
9. [Comandos ingame y diagnóstico](#comandos-ingame-y-diagnóstico)
10. [Compilación con GitHub Actions](#compilación-con-github-actions)
11. [Solución de problemas comunes](#solución-de-problemas-comunes)

---

## Qué es y cómo funciona

En arquitecturas acopladas, un plugin `A` importa clases internas de `B`, llama métodos directos y asume que `B` siempre está listo y con la misma firma. Si `B` cambia o tarda, `A` rompe.

Con **LowFire ClayAPI**:
- **ClayAPI** es el broker central en memoria del servidor.
- Cada plugin solo expone un **muelle de entrada** (`ClayReceiver`) y un **muelle de salida** (`ClaySender`).
- Los mensajes viajan etiquetados con origen, destino, acción/tópico, permiso requerido y payload clave-valor.
- Antes de ejecutar una orden crítica, se comprueba la matriz de permisos (`acl.yml`). Si algo falla o el destino no está registrado, el envío queda trazado en `DeadLetter` en vez de tirar una excepción silenciosa.

---

## Beneficios frente a una API tradicional

- **Desacoplamiento real:** Podés integrar plugins ya finalizados con parches mínimos en los bordes, sin reescribir su núcleo.
- **Resiliencia ante cambios:** Si cambiás la implementación interna de `LFLuckyCoin`, el contrato del mensaje (`RESERVE_AND_CHARGE`) no obliga a tocar todo el servidor.
- **Seguridad por ruta:** Control explícito de qué plugin puede pedir qué (`READ`, `WRITE_STATE`, `ACTION`) desde `acl.yml`.
- **Trazabilidad y auditoría:** Podés observar el tráfico en vivo (`/clay audit on`) y revisar mensajes rechazados o caídos (`/clay deadletter`).
- **Configuración en caliente:** Carpetas `ClaySender/` y `ClayReceiver/` recargables con `/clay reload` sin reiniciar el servidor.
- **Menos *race conditions*:** Fomenta patrones transaccionales con `txId`, reserva/cobro atómico y reembolso explícito.

---

## Modos de comunicación: Mail, Package y DataBase

| Modo | Clase / Concepto | Cuándo usarlo | Confirmación / ACL / Errores |
| :--- | :--- | :--- | :--- |
| **Mail** | `ClayMail` | Órdenes críticas que mutan saldo, ítems, propiedades o fases de un evento. | **Sí.** Valida `ACL`, devuelve estado (`OK`, `DENIED`, `OFFLINE`) y guarda fallos en `DeadLetter`. |
| **Package** | `ClayPackage` | Avisos rápidos, telemetría, *previews*, *scoreboards* o sincronización visual. | **No.** *Fire-and-forget* de baja latencia. |
| **DataBase** | `ClayDB` | Lectura/escritura rápida clave-valor compartida (ej. `luckycoin:balance:RichardXD7`). | Acceso directo en memoria sin ida y vuelta de correo. |

> **Regla de oro:** Si puede generar duplicados, pérdida de plata o desincronización de ítems, va por **Mail**. Si es informativo, va por **Package**.

---

## Flujo transaccional seguro (4 pasos)

Ejemplo: un jugador compra un departamento en `LFEconomyPlus` pagando con `LFLuckyCoin`.

1. **Solicitud (`Mail` — `LFEconomyPlus` → `LFLuckyCoin`):** Envía `RESERVE_AND_CHARGE` con `txId`, `player`, `amount` y `reason`.
2. **Validación atómica:** `LFLuckyCoin` verifica saldo y descuenta en una sola operación (evita doble gasto).
3. **Respuesta (`Mail` — `LFLuckyCoin` → `LFEconomyPlus`):** Devuelve `OK` o `DENIED`.
4. **Commit o Refund:** Si es `OK`, `LFEconomyPlus` entrega el departamento. Si la entrega falla después, dispara un `Mail` de `REFUND` con el mismo `txId`.

---

## Requisitos técnicos

- **Servidor:** Paper **26.1.2+** (`api-version: '26.1'`)
- **Java (runtime y compilación):** **JDK 25** (bytecode `69.0`)
- **Build:** Maven + GitHub Actions (`.github/workflows/build.yml`)

---

## Instalación paso a paso (Servidor Paper 26.1.2)

1. **Verificá Java 25 en el host:** Asegurate de que el servidor arranque con Java 25 (`java -version`).
2. **Obtené el JAR:** Descargá `LowFireClayAPI-1.0.0.jar` desde los *Artifacts* de GitHub Actions o *Releases*.
3. **Copiá el plugin:** Colocá `LowFireClayAPI-1.0.0.jar` dentro de `plugins/`.
4. **Primer arranque:** Iniciá Paper una vez para generar la carpeta `plugins/LowFireClayAPI/`.
5. **Configurá permisos y rutas:** Editá `acl.yml` y agregá tus archivos `.yml` en `ClaySender/` y `ClayReceiver/`.
6. **Cargá cambios:** Ejecutá `/clay reload` (o reiniciá el servidor si acabás de añadir plugins dependientes).

---

## Configuración de carpetas, ACL y YAML

Estructura generada automáticamente:

```text
plugins/LowFireClayAPI/
 ├── config.yml
 ├── acl.yml
 ├── ClaySender/
 │    └── _example_sender.yml
 └── ClayReceiver/
      └── _example_receiver.yml
