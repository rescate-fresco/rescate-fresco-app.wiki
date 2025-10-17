# JMeter

Prueba 1: 150 peticiones POST de login en un intervalo de 10 segundos.

Resultado: todas las peticiones código de respuesta 200 / OK.

Gráfico resultante:

<img width="548" height="292" alt="Response Time Graph Login" src="https://github.com/user-attachments/assets/f8eb101a-a2d3-499b-987e-0869c9baef46" />

Conclusiones: las peticiones se acumulan y esperan en cola debido a que los recursos está saturados. 

Prueba 2: 500 peticiones GET de lotes en un intervalo de 30 segundos.

Resultado: todas las peticiones código de respuesta 200 / OK.

Gráfico resultante:

<img width="548" height="292" alt="Response Time Graph Lotes" src="https://github.com/user-attachments/assets/9a588eaf-19aa-4442-8e1a-f72396a83cb2" />

conclusión: se mantiene estable durante todo toda la duración de la prueba
