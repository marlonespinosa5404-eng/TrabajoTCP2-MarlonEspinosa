Trabajo TCP - IMC Remoto

Este programa demuestra el funcionamiento del protocolo TCP mediante la comunicación entre un cliente y un servidor para calcular el IMC (Índice de Masa Corporal).

1️⃣ El cliente solicita al usuario:
   - Sexo
   - Edad
   - Peso (kg)
   - Altura (m)

2️⃣ Luego, establece una conexión TCP con el servidor y envía esos datos.

3️⃣ El servidor recibe los datos, calcula el IMC según la fórmula:
      IMC = peso / (altura^2)

   Clasificación según Tua Saúde:
      <18.5: Bajo peso
      18.5–24.9: Normal
      25–29.9: Sobrepeso
      ≥30: Obesidad

4️⃣ El servidor envía el resultado al cliente, que lo muestra por pantalla.

5️⃣ Finalmente, se cierra la conexión TCP.

Requisitos:
- Python 3.x
- Ambas máquinas en la misma red
- Puerto 5000 habilitado

