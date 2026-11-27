# Perceptrón Multicapa para Predicción de Campañas Bancarias

**Universidad César Vallejo - Ingeniería de Sistemas**
**Curso:** Sistemas Inteligentes
**Estudiante:** César Alexander Rojas Sinche

## Objetivo
Entrenar un Perceptrón Multicapa (MLP) que prediga si un cliente aceptará un depósito a plazo después de una campaña telefónica.
Se usa el dataset Bank Marketing de UCI (id 222).

## Cómo ejecutar
1. Abrir `MLP_Bank_Marketing.ipynb` en Google Colab o Jupyter.
2. Si se usa Jupyter local: `pip install -r requirements.txt`
3. Ejecutar todas las celdas en orden.

## Preguntas de análisis

**1. ¿Qué diferencia existe entre un perceptrón simple y un multicapa?**
El perceptrón simple no tiene capas ocultas y solo puede separar datos con una frontera lineal. El multicapa tiene una o más capas ocultas, usa funciones de activación no lineales y se entrena con backpropagation, por eso puede aprender relaciones más complejas.

**2. ¿Qué función cumplen las capas ocultas?**
Combinan las variables de entrada y crean representaciones intermedias que ayudan a encontrar patrones, por ejemplo la relación entre la edad, el saldo y los datos de la campaña.

**3. ¿Por qué fue necesario convertir las variables categóricas a numéricas?**
Porque la red neuronal solo hace operaciones matemáticas y no puede trabajar con texto. Con One-Hot Encoding cada categoría pasa a ser una columna de 0 y 1, sin crear un orden falso entre ellas.

**4. ¿Por qué se estandarizan las variables numéricas?**
Porque tienen escalas muy distintas (por ejemplo, el saldo frente a la edad). Al estandarizarlas quedan con media 0 y desviación 1, ninguna domina solo por su tamaño y el entrenamiento converge mejor.

**5. ¿Qué significa `hidden_layer_sizes=(16, 8)`?**
Que la red tiene dos capas ocultas: la primera con 16 neuronas y la segunda con 8.

**6. ¿Qué métrica considero más importante?**
El F1-score de la clase `yes`, porque hay muchos más clientes que dicen `no`. Un modelo puede tener un accuracy alto y aun así detectar pocos clientes interesados. El F1 equilibra precision (no llamar de más) y recall (no perder clientes que aceptarían). Si el banco prioriza no perder ventas, el recall pesa más.

**7. ¿Qué riesgos existen si el banco usa este modelo en decisiones reales?**
- La variable `duration` (duración de la llamada) solo se conoce cuando la llamada termina. Usarla infla los resultados y no sirve para decidir a quién llamar, así que en producción se debe quitar y volver a evaluar.
- Puede haber sesgos por edad, trabajo, estado civil o educación, y dejar fuera a algunos grupos.
- Los datos son antiguos y el comportamiento de los clientes cambia, por lo que se debe monitorear y reentrenar.
- Se usan datos personales, que deben protegerse.
- El MLP es difícil de explicar, así que no debería decidir sin supervisión humana.

**8. ¿Por qué un modelo más grande no siempre es mejor?**
Porque tiene más parámetros, consume más recursos, es más difícil de explicar y puede sobreajustarse: aprende detalles del entrenamiento y no mejora con datos nuevos.
