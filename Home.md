Este tutorial trata de explicar los pasos necesarios para tener nuestras plantas conectadas a internet y poder asi tratar los datos que nos proporcione de la forma que deseemos.
 
Material necesario:

    • NodeMCU: es el microcontrolador que va a tener los sensores conectados y va a mandar los datos al servidor MQTT. Se puede utilizar otro pero recomiendo este por relacion prestaciones/precio.
    • Sensor Soil mosture: Es el sensor encargado de medir la humedad del suelo, es un sensor analogico. Con el fin de que no se produzca electrolisis en y que el sistema no consuma mucho este sensor solo se conectara en el momento de lectura.
    • Transistor 2N2222: Sera el encargado de permitir la alimentacion del sensor Soil Mosture.
    • Resistencia 330 x 3.
    • Diodos LED x2.
    • 2xDht 22: Sensor que mide la humedad/temperatura ambiente.
    • Resistencia 10K.
    • BMP 280: Sensor de presión barométrica por bus i2c. Podemos conseguir 2 magnitudes, la temperatura del chip y la presion barométrica en Pa. Sabiendo la presion podemos obtener un valor aproximado de la altura si sabemos la presion a nivel del mar.
    • Raspberry pi Zero, pi 2 o pi 3: en caso de las dos primera añadirles un pincho WIFI.
