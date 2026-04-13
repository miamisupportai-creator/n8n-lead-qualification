# Guia de Setup — Lead Qualification con IA

## Descripcion
Este workflow recibe leads via WhatsApp webhook, los evalua con scoring, actualiza el CRM con leads calificados, y responde al instante.

## Pasos
1. Importar `workflow.json` en n8n (Workflows > Import from file)
2. Configurar credenciales de Zoho CRM en Settings > Credentials
3. Reemplazar `${CLIENT_ID}` con el ID real del cliente
4. Activar el workflow (toggle ON)
5. Copiar la Webhook URL y configurar WasenderAPI

## Variables Configuradas
| Variable | Valor |
|----------|-------|
| CLIENT_ID | ${CLIENT_ID} |
| CLIENT_NAME | ${CLIENT_NAME} |
| CLIENT_EMAIL | ${CLIENT_EMAIL} |
| CLIENT_PHONE | ${CLIENT_PHONE} |
| BUDGET | ${BUDGET} |

## Webhook URL
`https://ai50m.app.n8n.cloud/webhook/qualify-${CLIENT_ID}`

## Logica de Scoring
| Puntos | Criterio |
|--------|----------|
| 40 pts | Budget >= $1,000 |
| 20 pts | Budget >= $500 |
| 20 pts | Tiene telefono |
| 20 pts | Tiene email |
| 20 pts | Mensaje detallado (>50 chars) |

Umbral de calificacion: **60 puntos**

## Soporte
contact@ai50m.com | ai50m.com
