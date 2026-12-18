# Tarea 3 — Aprendizaje por Refuerzo

**Autor:** Jaime David Morales Quingatuña  
**Carrera:** Ingeniería en Software — 7mo Semestre (ESPOCH)  
**Asignatura:** Base de Conocimiento  

## Descripción
Este repositorio contiene la solución práctica de Q-Learning dividida en tres partes dentro del cuaderno `Aprendizaje_Refuerzo_2.ipynb`:

* **Parte A — Diagnóstico del agente roto (`CartPole-v1`):** identificación y corrección de los 4 errores conceptuales (factor de descuento `GAMMA`, decaimiento de `EPSILON`, política *greedy* pura y actualización sobrescrita de la función `Q`), gráfica comparativa con media móvil de 100 episodios y evaluación en 20 episodios sin exploración.
* **Parte B — Nuevo entorno (`MountainCar-v0`):** exploración inicial, discretización del espacio de estados (`20 x 20` *bins* para posición y velocidad), ajuste de hiperparámetros (`ALPHA = 0.15`, `GAMMA = 0.99`, `EPS_DECAY = 0.9995`), entrenamiento por 6,000 episodios y curva de aprendizaje.
* **Parte C — Entorno propio simulado (`GestionInventarioEnv`):** entorno MDP implementado en Python puro (sin Gymnasium) para gestión diaria de inventario con 21 estados (`0`–`20` unidades) y 3 acciones discretas (`[0, 5, 10]` unidades), entrenado durante 3,000 episodios con demostración paso a paso.

## Resultados principales

| Parte | Entorno | Métrica | Resultado |
|---|---|---|---|
| **A** | `CartPole-v1` (eval. 20 ep.) | Agente roto (Prom / Máx / Mín) | `9.35` / `10.0` / `8.0` |
| **A** | `CartPole-v1` (eval. 20 ep.) | Agente corregido (Prom / Máx / Mín) | `44.05` / `113.0` / `19.0` |
| **B** | `MountainCar-v0` (5 ep. aleatorios) | Promedio aleatorio | `-200.00` |
| **B** | `MountainCar-v0` (6,000 ep.) | Q-table / Éxitos / Prom. últimos 100 | `(20, 20, 3)` (`1,200` entradas) / `1705/6000` / `-155.17` |
| **C** | `GestionInventarioEnv` (3,000 ep.) | Prom. primeros 100 / últimos 100 | `336.28` / `687.91` |
| **C** | `GestionInventarioEnv` (demo 30 días) | Recompensa total acumulada | `673` |

## Estructura del repositorio
```text
.
├── Aprendizaje_Refuerzo_2.ipynb   # Notebook completo (Partes A, B y C)
├── README.md
└── requirements.txt
