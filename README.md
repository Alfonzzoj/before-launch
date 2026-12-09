# Antes del Lanzamiento

Estándar de verificación previa al lanzamiento para sitios y aplicaciones web.

Las reglas están en [`RULES.md`](./RULES.md), organizadas en dos categorías de revisión.

## Áreas de revisión

| Área | Secciones | Reglas |
|---|---|---|
| Técnica | 1 Funcionalidad · 2 Rendimiento · 3 Seguridad · 4 Monitoreo · 5 Despliegue | 43 |
| Producto | 6 SEO · 7 Legal · 8 Accesibilidad · 9 Responsive · 10 Contenido | 52 |

## Severidad

| Nivel | Criterio |
|---|---|
| `BLOCKER` | Obligatoria; cualquier fallo bloquea el lanzamiento |
| `MAJOR` | Debe corregirse antes del lanzamiento |
| `MINOR` | Corregir en las 48 horas posteriores al lanzamiento |

## Proceso

1. Revisar cada regla de `RULES.md` sobre la versión de producción.
2. Marcar una regla como aprobada solo con evidencia verificable.
3. Marcar las reglas que no apliquen como `N/A` con un motivo breve.
4. Reportar reglas aprobadas, reglas fallidas con su severidad y el veredicto: `LAUNCH APPROVED` o `NO LAUNCH`.
