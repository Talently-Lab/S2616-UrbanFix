# QA – UrbanFix MVP

Trabajo de QA del proyecto UrbanFix (marketplace de servicios del hogar con roles Cliente, Técnico y Administrador).
Responsable QA: Lorena Vanesa Delgado.

## Entorno probado (oficial para el cierre y la Demo Day)
- Frontend: https://urbanfix-2616-qa.vercel.app/
- Backend: https://s2616-urbanfix.onrender.com/ (Render, base PostgreSQL independiente)
- Nota: Render tarda ~30 s en responder la primera petición tras un período de inactividad.

## Contenido
| Carpeta | Qué contiene |
|---|---|
| `plan-de-pruebas/` | Plan de Pruebas MVP-V2-24-11-2026 (casos de Autenticación, Cliente, Técnico, Administrador y API, Reporte de Bugs, reglas de validación no definidas, UX-Figma y KPIs). |
| `reportes/` | Reportes de QA de las semanas 4 a 7 y Reporte Final (semana 8). |
| `evidencias/` | Documentos de evidencia por caso (capturas con el resultado obtenido). |
| `postman/` | Colección de 77 requests y plantilla de entorno, **sin tokens ni contraseñas**. |

## Resultado (29-11-2026)
- 178 casos en el plan, 125 ejecutados (70,2 %).
- 104 Aceptados, 14 A Revisar, 7 Fallidos, 29 Bloqueados, 24 No ejecutados.
- 11 bugs registrados: 3 cerrados y 8 abiertos (ninguno de severidad alta).
- 14 reglas de validación no definidas (RV-001 a RV-014), registradas como observaciones.
- Prueba de usabilidad con persona externa: Aceptada (UI-UX-003).
- Detalle y recomendaciones para la versión 2.0 en `reportes/Reporte_Final_QA_Semana_8.docx`.

## Cómo ejecutar la colección de Postman
1. Importar `UrbanFix_QA.postman_collection.json` y `UrbanFix_QA.postman_environment.json`.
2. Completar en el entorno `PASSWORD_QA`, `PASSWORD_TEC` y `PASSWORD_ADM` con las contraseñas de las cuentas QA (se piden al equipo; no se incluyen en el repositorio). `BASE_URL` ya viene cargada.
3. Ejecutar primero la carpeta `SETUP` (genera los tokens) y luego `SEED`, `REGISTRO`, `SOLICITUDES`, `TRANSICIONES` y `REGRESION`.
4. Si un request devuelve 401, el token venció: volver a ejecutar `SETUP`.

## Seguridad
Este directorio no incluye contraseñas, tokens ni datos personales reales. Las cuentas QA son de prueba.
