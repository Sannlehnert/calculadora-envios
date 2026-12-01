# RutaBase · Calculadora de envíos

**A browser-based delivery quote calculator for independent sellers and small businesses.**

RutaBase estima cuánto cobrar por un envío con un desglose revisable. La persona ingresa distancia y tiempo y configura los costos de su operación para calcular una cotización consistente.

![Cotización RutaBase con dos puntos ficticios, distancia, tiempo y desglose](docs/assets/cotizacion.webp)

## Qué incluye

- Cotización con distancia de ida y vuelta para combustible, tiempo ingresado, margen, mínimo y redondeo hacia arriba.
- Parámetros editables de precio de combustible, consumo, valor hora y recargos por urgencia, lluvia, nocturnidad o zona.
- Historial local de hasta 50 cotizaciones y reutilización de una cotización anterior en el formulario.

## Arquitectura

```mermaid
flowchart LR
    Form["Pantalla Calculadora"] --> Rules["React Hook Form y Zod"]
    Rules --> Pricing["Función de cálculo"]
    Pricing --> Quote["Precio y desglose"]
    Quote --> History["Historial en localStorage"]
    Settings["Configuración local"] --> Pricing
```

| Ruta | Responsabilidad |
|---|---|
| `src/pantallas/`, `src/componentes/` | Inicio, calculadora, historial y configuración. |
| `src/validaciones/` | Esquemas de los formularios. |
| `src/utilidades/calcularPrecioEnvio.ts` | Lógica de cálculo independiente de la interfaz. |
| `src/servicios/almacenamiento.ts` | Parámetros y cotizaciones en el navegador. |

React, TypeScript, React Router, Vite, Tailwind CSS, React Hook Form, Zod y Lucide.

## Ejecutar y revisar

Usá Node.js 24 para reproducir el entorno de revisión.

```sh
npm ci
npm run dev -- --host 127.0.0.1
npm run build
```

`npm run lint` ejecuta ESLint. El build ejecuta TypeScript y Vite. La revisión anterior registró pendientes de lint. El proyecto carece de script de testing automatizado, variables obligatorias, API y migraciones.

## Alcance y privacidad

MVP de frontend. Distancia y tiempo se ingresan manualmente. Los resultados son estimaciones configurables. El historial puede conservar las direcciones ingresadas en el navegador. Usá datos ficticios para demos y capturas.

- [Demo estática de RutaBase](https://rutabase.netlify.app/)
