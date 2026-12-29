# Simulación de tiro parabólico sobre un cañón

Un avión suelta un objeto sobre un cañón y el programa calcula dónde cae: en la meseta, en una de las paredes o en el fondo. Dibuja el terreno, la trayectoria y el punto de impacto.

![Trayectoria del objeto hasta chocar con la pared derecha del cañón](image.png)

## Cómo funciona

El objeto sale en horizontal con velocidad `v0`, así que su trayectoria es una parábola. El programa obtiene la velocidad máxima para caer en cada tramo del terreno, elige el tramo que corresponde y resuelve ahí el choque. En las paredes inclinadas eso es una ecuación cuadrática.

## Probarlo

```bash
pip install numpy matplotlib
python parabolico.py
```

Los datos se cambian al inicio de `parabolico.py`: altura del avión, velocidad, profundidad del cañón y ángulo de las paredes.
