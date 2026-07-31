# propuestas-comerciales-ia
 
Entrega Final — Ecosistema de Automatización IA Autónomo para Negocios
**Automatización de Propuestas Comerciales Personalizadas**
 
## Resumen del proyecto
 
Sistema que recibe solicitudes de cotización vía formulario, genera un borrador
de propuesta comercial con IA, y rutea automáticamente según el valor/complejidad
estimado: revisión humana obligatoria (Human-in-the-loop) para propuestas de alto
valor, envío automático para las estándar.
 
## Stack
 
- **Orquestador:** n8n
- **Base de datos:** Airtable (tablas "Propuestas" y "Errores", relacionadas)
- **Procesamiento IA:** Anthropic Claude (claude-sonnet-4-6)
- **Canales de salida:** Gmail + Slack
## Archivos de este repositorio
 
- `Entrega_Final_Arquitectura_IA.pdf` — documentación completa: diagrama de
  arquitectura, esquema de datos, matriz de costos, seguridad y resiliencia.
- `workflow_propuestas_comerciales.json` — blueprint del flujo, exportado
  directo desde n8n.
- `screenshots/` — evidencia de las 5 corridas de prueba.
## Mapeo de entregables según los criterios de evaluación
 
| Criterio (20% c/u) | Dónde está |
|---|---|
| **Mapa de arquitectura** | `Entrega_Final_Arquitectura_IA.pdf` — diagrama completo (triggers, routers, APIs, nodos de IA y destino de datos) |
| **Estructuras de datos documentadas** | `Entrega_Final_Arquitectura_IA.pdf` — esquema de tablas Airtable + esquemas JSON de entrada/salida explicados |
| **Optimización de costos** | `Entrega_Final_Arquitectura_IA.pdf` — matriz de decisión de modelos por tarea + costo real del proyecto |
| **Seguridad y resiliencia** | `Entrega_Final_Arquitectura_IA.pdf` — minimización de datos, rutas de error, Human-in-the-loop |
| **Dashboard de control** | Ver "Enlaces" abajo — Airtable Shared View |
 
## Enlaces
 
- **Video demo :** https://drive.google.com/file/d/1QG0-i8flzdsM1-XPb4q90I2oiJaHjoyl/view?usp=sharing
- **Airtable — Base completa (modo lectura):** https://airtable.com/appQ4wbcohXnIJH5m/shrruwkozoYxakoDi
- **Airtable — Dashboard Propuestas / Shared View (KPIs):** https://airtable.com/appQ4wbcohXnIJH5m/shridb50SKBI0uwYb
- **Airtable — Dashboard Errores / Shared View (KPIs):** https://airtable.com/appQ4wbcohXnIJH5m/shrSGMOvs356lbNzs



## Pruebas realizadas (5 corridas)
 
1. Alto valor → aprobado por HITL → enviado — `screenshots/execution1_canvas.png`, `screenshots/execution1_slack.png`, `screenshots/execution1_email.png`
2. Bajo valor → enviado automático — `screenshots/execution2_canvas.png`, `screenshots/execution2_email.png`
3. Alto valor → rechazado por HITL → requiere ajuste manual — `screenshots/execution3_canvas.png`, `screenshots/execution3_slack.png`
4. Datos incompletos → bloqueado en el formulario — `screenshots/execution4_formulario_incompleto.png`
5. Fallo simulado de IA → reintentos → log de error — `screenshots/execution5_prueba_error_IA.png`, `screenshots/tabla_errores_airtable.png`
## Evidencia adicional
 
- Formulario público: `screenshots/formulario_airtable.png`
- Tabla de registros: `screenshots/tabla_propuestas_airtable.png`
- Vista general del workflow: `screenshots/workflow_completo_n8n.png`
## Autor
 
Agustín Vannay
 
