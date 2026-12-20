# Pulso Económico AR

Pipeline de datos que todas las noches descarga automáticamente los principales
indicadores económicos de Argentina desde fuentes oficiales, los guarda en una
base de datos y los muestra en una web con gráficos de evolución.

> Proyecto personal de datos (ETL + SQL + visualización). Pensado como caso real
> de ingeniería de datos aplicada al dominio financiero.

---

## Qué hace

1. **Extrae** (Extract): un script en Python consulta APIs públicas oficiales.
2. **Guarda** (Load): cada dato se almacena con su fecha en una base de datos SQL.
3. **Muestra**: una web estática con un gráfico por indicador (evolución en el tiempo).
4. **Se actualiza solo**: corre todas las noches vía tarea programada (cron).

Es el patrón clásico de un *data pipeline* ETL — el tipo de trabajo más pedido en
áreas de datos de bancos y fintech.

---

## Indicadores (5)

| Indicador | Qué mide | Fuente |
|-----------|----------|--------|
| **Dólar** (oficial + blue) | Tipo de cambio del peso | API pública (ej. dolarapi.com / Bluelytics) |
| **Inflación mensual (IPC)** | Variación de precios al consumidor | INDEC / API BCRA |
| **Tasa de interés** | Rendimiento de referencia (plazo fijo / política monetaria) | BCRA |
| **Reservas del BCRA** | Reservas internacionales del Banco Central | BCRA |
| **Riesgo país (EMBI)** | Sobretasa que paga la deuda argentina | API pública |

> No hace falta ser economista: cada indicador se explica en una línea en la propia
> web. El objetivo del proyecto es técnico (traer, guardar y mostrar datos), y de
> paso se gana vocabulario del dominio financiero.

---

## Stack

- **Python** — scripts de extracción (requests a las APIs).
- **SQL** (SQLite para empezar; migrable a PostgreSQL) — persistencia histórica.
- **Gráficos** — una librería de charting (a definir: matplotlib para PNG, o
  Chart.js / similar en la web).
- **Web estática** — HTML + los gráficos; publicable en GitHub Pages.
- **Automatización** — cron (actualización diaria).

---

## Roadmap (3 fases, ~2-3 semanas)

### Fase 1 — un indicador de punta a punta (semana 1)
- [ ] Script Python que baja el **dólar** desde una API pública.
- [ ] Crear la base de datos SQL y la tabla de precios (fecha, indicador, valor).
- [ ] Guardar el dato descargado en la base.
- [ ] Verificar que se puede consultar el histórico con una query SQL.

### Fase 2 — los 5 indicadores + automatización (semana 2)
- [ ] Sumar IPC, tasa, reservas y riesgo país.
- [ ] Normalizar el esquema (una sola tabla parametrizada por indicador).
- [ ] Tarea cron que corre el pipeline todas las noches.
- [ ] Manejo de errores (API caída, dato faltante) sin romper el histórico.

### Fase 3 — visualización + publicación (semana 3)
- [ ] Generar un gráfico de evolución por indicador.
- [ ] Web estática que los muestre, con una línea explicativa por indicador.
- [ ] README completo (cómo correrlo, arquitectura, decisiones).
- [ ] Publicar en GitHub Pages.

> Cada fase es defendible por sí sola: si surge una entrevista en la semana 2, ya
> hay algo funcionando para mostrar.

---

## Por qué este proyecto (contexto)

Objetivo: conseguir un puesto **junior/trainee en un banco o fintech**. Lo que un
reclutador de ese rubro quiere ver y este proyecto demuestra:

- **SQL real** — no solo "lo usé", sino un esquema propio con consultas al histórico.
- **Un proyecto propio defendible de punta a punta** — ETL completo que se entiende
  y se puede explicar en entrevista.
- **Dominio financiero** — maneja los indicadores y el vocabulario (inflación,
  dólar, tasa, reservas, riesgo país) que se habla en banca.

Complementa el perfil existente: estudiante de Cs. de la Computación / Cs. de Datos
(UBA), experiencia en automatización de procesos y SQL Server, Python, inglés C2.

---

## Estructura prevista del repo

```
PulsoEconomicoAR/
├── README.md
├── scripts/          # extracción (Python)
├── db/               # base SQL + esquema
├── web/              # HTML + gráficos (GitHub Pages)
└── docs/             # notas y decisiones
```

## Estado

Fase 1 en curso. Arranque: diciembre 2026.
