# 5to-Azul-Camila-Lovera
Pensamiento Computacional
Clase de 24/09/26
Actividad:
	1.	Encuentra el patrón que sigue el precio. ¿Cuánto aumenta por cada arepa adicional?
El patrón disminuye de 2 en 2 empezando por aumentar en 8 a 6 a 4 a 2.

2.	Escribe una fórmula matemática que relacione la cantidad de arepas (n) con el precio total (P).
P(n)=-n^2+11n

	3.	Usa la fórmula para predecir el precio de 10 arepas.
P(10)=-(10)^2+11(10)
P(10)=-100+110
P(10)=10

	4.	Abstrae: si el precio de la primera arepa es “a” y el descuento por volumen sigue la misma lógica, escribe una fórmula general para cualquier cantidad n.
P(n)=-n^2n+(a+1)n


	5.	Reflexiona: ¿Por qué el precio no aumenta siempre lo mismo? ¿Qué pasaría si el patrón cambiara?

 ¿Por qué el precio no aumenta siempre lo mismo?
Porque el dueño de la arepera aplica una estrategia de descuento por volumen. En lugar de sumar siempre una cantidad fija (lo que sería una función lineal), los incrementos disminuyen a medida que el cliente adquiere más unidades, funcionando como un incentivo comercial para comprar al mayor.  
 ¿Qué pasaría si el patrón cambiara?
 Si el patrón fuera constante (lineal), el precio crecería en proporción directa sin ofrecer ninguna ventaja o rebaja por cantidad, perjudicando al cliente que compra varias arepas.  
 Si el patrón cambiara a un incremento acelerado (exponencial o con aumentos cada vez mayores), comprar más arepas saldría desproporcionadamente costoso, lo que ahuyentaría a los compradores en lugar de motivarlos.
Clase de 15 de octubre de 2026
Actividad:
Paso 1: Identifica un problemaPiensa en una situación cotidiana que pueda resolverse mediante un sistema electrónico sencillo.EjemplosRecordatorio de tareas.Indicador de puerta abierta o cerrada.Sistema de votación.Alarma básica.Indicador de disponibilidad de un espacio.Semáforo peatonal.Sistema de encendido o apagado de una señal.
Paso 2: Diseña tu propuestaDescribe brevemente:¿Cuál es el problema?¿Quién se beneficiaría de la solución?¿Cómo ayudará tu prototipo a resolver la situación?
Paso 3: Construye el circuito en TinkercadDebes crear un circuito funcional que incluya al menos:Arduino.Un dispositivo de entrada (pulsador, botón o switch).Una salida (LED o monitor serial).Verifica que todas las conexiones funcionen correctamente.Paso 4: Programa la soluciónDesarrolla la lógica necesaria para que tu sistema responda al problema identificado.Tu programa debe:Leer una entrada.Procesar una condición.Generar una respuesta.Realiza pruebas hasta verificar que el sistema funcione correctamente.
Problema: las personas pierden tiempo tocando la puerta o esperando sin saber si un espacio esta libre.
Beneficiados:estudiantes,personal de una escuela u oficina
Solucion:un pulsador alterna el estado del espacio. LED verde = libre, LED rojo = ocupado. El monitor serial tambien muestra el estado
https://www.tinkercad.com/things/i5mhZMExPLc/editel?returnTo=%2Fdashboard
