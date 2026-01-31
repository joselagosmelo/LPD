# LPD

## Flujo n8n: formulario ARSOP

Este repositorio contiene un flujo de n8n que:

- Recibe un formulario web para requerimientos ARSOP.
- Notifica el requerimiento a jose.lagos@cybertrust.cl.
- Responde automaticamente al solicitante si no hay consulta adicional, indicando
  que su solicitud sera respondida dentro de los proximos 14 dias habiles.

### Campos esperados del formulario

El webhook espera un POST con JSON (o form-data) con estos campos:

- `nombre`
- `email`
- `requerimiento`
- `consulta_adicional` (opcional)

Si `consulta_adicional` esta vacio, el flujo envia la respuesta automatica.

### Configuracion

1. Importa el archivo `arsop_form_workflow.json` en n8n.
2. Configura las credenciales SMTP con el nombre **SMTP**.
3. Activa el workflow y publica el webhook.
