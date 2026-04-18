# Rappi Operations Intelligence - Frontend

Interfaz web Next.js para explorar metricas operacionales de Rappi con un agente conversacional.

## Setup

Necesitas Node.js 20+:

```powershell
npm install
```

## Uso

Levantar frontend Next:

```powershell
npm run dev
```

O con Bun:

```powershell
bun run dev
```

O con Deno:

```powershell
deno task dev
```

Abrir:

```
http://localhost:3000
```

La app Next usa `RAPPI_API_BASE_URL` para apuntar al backend. Por defecto:

```
http://localhost:8000
```

## Preguntas de demo

- Cuales son las 5 zonas con mayor Lead Penetration esta semana?
- Compara Perfect Order entre zonas Wealthy y Non Wealthy en Mexico
- Muestra la evolucion de Gross Profit UE en Chapinero ultimas 8 semanas
- Cual es el promedio de Lead Penetration por pais?
- Que zonas tienen alto Lead Penetration pero bajo Perfect Order?
- Cuales zonas crecen mas en ordenes en las ultimas 5 semanas?

## Arquitectura

La app Next sigue una separacion por capas:

- `src/app`: rutas Next, layout y API routes proxy.
- `src/features/agent`: caso de uso principal del agente y cliente API.
- `src/components`: componentes visuales reutilizables.
- `src/lib`: configuracion, HTTP client y helpers de Ollama.
- `src/types`: contratos TypeScript compartidos.
