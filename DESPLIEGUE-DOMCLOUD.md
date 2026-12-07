# Despliegue en DomCloud

Guía para publicar esta copia en **DomCloud** usando el repositorio de GitHub
`https://github.com/Willan79/virtualpay02`.

La aplicación sigue usando **Rapyd Sandbox**: es un despliegue de demostración/evaluación.

```text
GitHub (virtualpay02)
        │  git clone en el despliegue
        ▼
DomCloud ~/public_html
        │  Nginx + PHP-FPM 8.3
        ▼
https://TU-DOMINIO/webhook.php  ◄── webhooks de Rapyd Sandbox
```

## Qué incluye esta copia

- `database/schema.domcloud.sql`: esquema sin `CREATE DATABASE` ni `USE`, para importarlo en la base que ya crea DomCloud.
- `database/seed.domcloud.sql`: usuario de prueba y billetera, sin `USE`.
- `domcloud.yaml`: script que se pega en el panel de DomCloud.

## 1. Crear el sitio en DomCloud

1. Entra en https://my.domcloud.co y crea un sitio.
2. Elige el servidor y el dominio que te asigne DomCloud (`*.dom.my.id` en el plan gratuito o `*.domcloud.dev` si tu plan lo permite).
3. Anota el dominio final, por ejemplo `https://mi-sitio.dom.my.id`.

El plan gratuito puede requerir un código de invitación o una cuenta de GitHub con antigüedad suficiente, según las condiciones de DomCloud.

## 2. Configurar el despliegue desde GitHub

1. Abre el sitio en el panel y ve a **Setup → Deploy**.
2. Pulsa **Add a deployment task**.
3. Pega el contenido de `domcloud.yaml` (está en el repositorio).
4. Revisa que `source.url` apunte a `https://github.com/Willan79/virtualpay02.git`.
5. Ejecuta la tarea.

Esto hará lo siguiente:

- Clona el repositorio en `~/public_html`.
- Activa PHP 8.3, MariaDB y SSL.
- Sirve la aplicación desde `public_html/public` (la carpeta `public/` del proyecto).
- Regenera `.env` con los datos de la base y del dominio que DomCloud asigna al sitio.

> Importante: `source` reemplaza todo `~/public_html` en cada despliegue. Por eso el
> `.env` se regenera automáticamente y no debe editarse solo en el servidor: cualquier
> cambio manual se perderá en el siguiente despliegue. Para valores permanentes
> (las claves de Rapyd), usa `~/rapyd-secrets.env` como se explica abajo.

## 3. Claves de Rapyd fuera del repositorio

Por SSH o por Filestash (Manage → Editor), crea una sola vez el archivo
`~/rapyd-secrets.env` en tu home:

```text
RAPYD_ACCESS_KEY=tu_clave_sandbox
RAPYD_SECRET_KEY=tu_clave_secreta_sandbox
```

No subas ese archivo a GitHub. El script de despliegue añade su contenido al final
del `.env` en cada despliegue. Después de crearlo, vuelve a ejecutar la tarea de despliegue.

## 4. Importar la base de datos

1. En el panel del sitio, ve a **Database** y comprueba el nombre de la base creada (normalmente `usuario_db`).
2. Abre **Manage → phpMyAdmin**.
3. Importa, en este orden:
   - `database/schema.domcloud.sql`
   - `database/seed.domcloud.sql`

El usuario y la contraseña de MariaDB están en la pestaña **Manage** del sitio; el script de despliegue ya los toma automáticamente.

Si el hosting no permitiera importar desde phpMyAdmin, puede hacerse por SSH:

```bash
mysql -u USUARIO -p NOMBRE_BASE < ~/public_html/database/schema.domcloud.sql
mysql -u USUARIO -p NOMBRE_BASE < ~/public_html/database/seed.domcloud.sql
```

## 5. Registrar el webhook en Rapyd Sandbox

En el portal de Rapyd Sandbox → **Developers → Webhooks**, registra exactamente:

```text
https://TU-DOMINIO/webhook.php
```

Activa los eventos de pagos (`PAYMENT_COMPLETED`, `PAYMENT_FAILED`, etc.).
Debe coincidir con `RAPYD_WEBHOOK_URL`, que el despliegue genera automáticamente.

## 6. Verificar

1. Abre `https://TU-DOMINIO/`: debe aparecer el formulario de consulta.
2. Crea un depósito por SSH:

   ```bash
   cd ~/public_html
   php herramientas/crear-deposito.php --usuario=1 --monto=50000
   ```

3. Paga con un método de prueba del Sandbox.
4. Comprueba en phpMyAdmin que la transacción queda `approved`, que el saldo aumenta y que hay un solo movimiento de crédito.
5. Revisa los eventos en `storage/logs/app.log` o en **Check Logs**.

## 7. Problemas conocidos

- **Firewall de salida del plan gratuito**: DomCloud puede bloquear conexiones salientes a servicios no incluidos en su lista blanca. Si la aplicación no puede consultar `sandboxapi.rapyd.net`, el formulario y la confirmación del webhook fallarán con `503`. Comprueba **Check Firewall** y, si es el caso, valora desactivar el firewall (requiere plan de pago) o usar otro plan.
- **Aviso del dominio gratuito**: los dominios `*.dom.my.id` muestran una página de advertencia en el navegador. No afecta a los webhooks de servidor a servidor.
- **SSL**: la configuración `ssl always` fuerza HTTPS.
- **Logs**: `storage/logs/app.log` se pierde en cada despliegue porque `source` reemplaza los archivos.

## Nunca subas al repositorio

- `.env`
- `~/rapyd-secrets.env`
- Claves de Rapyd
- Contraseñas de la base de datos
- Logs
