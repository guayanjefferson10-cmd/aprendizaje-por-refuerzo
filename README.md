# Aprendizaje por refuerzo en tres entornos

Tarea complementaria de Aprendizaje por Refuerzo · Base de Conocimiento · Ingeniería de Software, ESPOCH
Autor: Bryan Jefferson Guayan Pandashina · Docente: Ing. Isaac David Torres Paredes

| Parte | Contenido | Resultado |
|---|---|---|
| A | Diagnóstico de un agente Q-Learning roto en CartPole (4 errores) | De 9 a 202 pasos en evaluación |
| B | Q-Learning en MountainCar-v0 | Llega a la meta en el 100 % de la evaluación; el azar, en el 0 % |
| C | Entorno propio: reposición de efectivo en un cajero automático | −1 063 USD en 28 días; el óptimo calculado es −1 058 |

## Cómo ejecutarlo

**Google Colab:** abrir `aprendizaje_por_refuerzo.ipynb` y elegir *Entorno de ejecución → Ejecutar todo*. Tarda unos minutos.

**En la computadora** (Python 3.11 o superior):

```bash
python3 -m venv .venv
source .venv/bin/activate        # En Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook aprendizaje_por_refuerzo.ipynb
```

## Contenido

| Ruta | Descripción |
|---|---|
| `aprendizaje_por_refuerzo.ipynb` | Las tres partes, separadas y comentadas |
| `data/*.csv` | Tablas de resultados |
| `figuras/` | Curvas de aprendizaje, Q-table y política aprendida |

Los costos y la demanda del cajero son simulados, no datos de una institución real.
