# Tareas-BD

## Practica 01: Análisis de una red de sensores de calidad del aire

### Actividad 1: Comprender el problema

**1. ¿Quién utilizará estos datos?**  
El ayuntamiento  
**2. ¿Qué decisiones se pueden tomar con ellos?**  
Reducir el trafico y actividad industrial    
**3. ¿Qué diferencia hay entre una alerta inmediata y un informe histórico?**  
La alerta sirve para reaccionar ante un peligro o algo parecido y el informe historico sirve para estudiar los datos mas a largo plazo.



### Actividad 2: Analizar cobertura y calidad

**1. Identifica dos problemas de calidad y explica sus consecuencias.**  
-Lecturas congeladas: el sensor repite el mismo dato durante horas, esto provocaria que si la contaminacion subiera el sistema no avisaria.  
-Valores extremos(PM10 negativo):registra 21 valores fuera de rango fisico, esto puede causar errores en los programas que lean estos datos.   
**2. Indica qué distrito necesita mayor atención y justifica tu respuesta.**    
El distrito D4  dado que es el que menos sensores tiene por habitante y concentra mucha poblacion, trafico y actividad industrial  
**3. Elige una anomalía y explica si la corregirías, la marcarías como dudosa o la excluirías.**      
Las unidades de temperatura en Farenheit la corregiria porque sabemos como pasar a grados Celsius con una simple formula  


### Actividad 3. Comparar arquitecturas

| Criterio | Batch | Streaming |
| :--- | :--- | :--- |
| Rapidez para generar alertas | lenta | muy rapida |
| Coste y complejidad | mas barato y facil de montar  | mas caro y dificil de mantener |
| Informes históricos | perfecto para informes | se puede pero no es lo mas rentable |
| Picos de datos | se ponen en cola para el siguiente lote | requiere sistemas mas potentes |

**Indica qué alternativa usarías para las alertas y cuál para los informes históricos**  
Usaria Streaming para las alertas porque tienen que ser rapidas y Batch para los informes historicos porque no hay prisa para procesarlos

### Actividad 4. Elaborar una recomendación   

**Redacta una recomendación para el ayuntamiento que incluya:**   

**El riesgo más urgente.**  
Que haya picos de contaminacion en zonas muy pobladas y el sistema no avise porque no hay suficientes sensores o fallen.  
**La actuación que propones.**  
Poner mas sensores en zonas industriales y quitar los datos falsos.  
**Dos razones basadas en el dossier.**  
-El D4 es el que tiene mas riesgo y poblacion pero es el que menos sensores tiene.  
-Hubo sensores que dejaron de transmitir en la prueba de 48 horas.  
**Un problema que seguiría pendiente.**  
El D6 no tiene sensores y si tuviera sabriamos cual es el nivel de contaminacion que deberia estar presente en todos los lugares.  
**Una medida de privacidad.**  
Acortar las coordenadas del GPS para saber el lugar exacto.


