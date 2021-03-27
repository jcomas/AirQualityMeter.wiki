<details>
<summary><b>¿Qué tipo de sensor debería escoger para medir CO2 en interiores con personas?</b></summary>
Para este caso, tendrías que seleccionar un sensor del tipo NDIR.
</details>

<details>
<summary><b>¿Qué sensor me recomendarías para un proyecto en Arduino o utilizando ESPEasy/ESPHome?</b></summary>
Para estos entornos, los sensores que mejor están soportados son: SenseAir S8 LP (004-0-0053) y Winsen MH-Z19.
</details>

<details>
<summary><b>¿Y para un proyecto de bajo consumo como puede ser un dispositivo con baterías?</b></summary>
En estos casos hay pocas opciones: SenseAir Sunrise y Cubic CM1106SL-NS, no obstante, puedes poner una batería de más capacidad si no quieres utilizar estos sensores de bajo consumo.
</details>

<details>
<summary><b>¿Me podría servir un sensor del tipo MOX cómo AMS CCS811?</b></summary>
No, porqué un sensor MOX no reacciona correctamente a los cambios de CO2 que se producen en un ambiente, debes utilizar un sensor del tipo NDIR.
</details>

<details>
<summary><b>¿Qué rango debería tener un medidor de CO2?</b></summary>
Lo más habitual es medir en el rango de 400 a 2000 ppm, por debajo no hace falta porqué al aire libre sin contaminación está alrededor de 400 ppm y cómo debemos preocuparnos a partir de 1000 ppm no hace falta medir mucho más. Si los niveles fueran muy altos el sensor igualmente va a medir el máximo que llega.
</details>

<details>
<summary><b>¿Qué quiere decir eCO2? ¿Me sirve para medir el CO2 en interiores con personas?</b></summary>
eCO2 es una equivalencia del CO2, no es una medida real sino calculada, utilizada en sensores del tipo MOX. Por tanto, no sirve para medir el CO2 en interiores con personas.
</details>

<details>
<summary><b>¿A partir de qué nivel de CO2 debería tomar alguna precaución?</b></summary>
A partir de 700-800 ppm ya podrías avisar (si hay personas muy sensibles a partir de 600 ppm) y no se debería de superar los 1.000 ppm. La gravedad depende del nivel de exposición de CO2 y el tiempo que una persona esté expuesta. Como el nivel de CO2 cambia rápidamente, es aconsejable realizar medidas cada 1 o 2 minutos, si haces más medidas en menos tiempo que 1 minuto consumirás mucha más energía. Para sistemas con baterías es recomendable cada 1 o 2 minutos, no antes.
</details>

<details>
<summary><b>¿Enchufo el sensor y no me da una medida en pocos segundos, qué ocurre?</b></summary>
Los sensores NDIR pueden tener un tiempo de respuesta de hasta casi 120 segundos, la primera vez puede tardar esto debido al calentamiento de la lámpara que lleva dentro, pero las siguientes veces será más rápido. Los sensores más nuevos ya no necesitan tanto tiempo.
</details>

<details>
<summary><b>Tengo la calibración automática activada (algoritmo ABC) y no me funciona. ¿Qué ocurre?</b></summary>
Para que funcione la calibración automática necesitas que la habitación dónde se encuentra el sensor esté desocupada de vez en cuando en un mismo día.
[[Aquí|https://senseair.com/knowledge/sensor-technology/technology/senseair-abc-algorithm/]] encontrarás una buena explicación de su funcionamiento.
</details>

<details>
<summary><b>¿Cómo hago para hacer una calibración manual?</b></summary>
Debes llevar el sensor al aire libre, lejos de vehículos y de cualquier contaminación y tú no puedes estar cerca de él, déjalo como mínimo 20 minutos. Si tienes varios sensores y quieres que todos marquen medidas parecidas déjalos más tiempo a fuera, por ejemplo, 48 horas.
La calibración se debe hacer a la altitud del nivel del mar y si eso no es posible, entonces debes entrar la presión atmosférica a la cual te encuentras.
</details>

<details>
<summary><b>¿Cómo manipular y colocar el sensor de medición de CO2?</b></summary>
Primero debes manejarlo con cuidado ya que es sensible a la corriente electrostática. No toques ninguna parte del sensor ni hagas fuerza sobre él, cógelo por los laterales sin tocar ninguna parte metálica ni conductora.
<br><br>
Cuando sueldes el sensor a la base de tu placa debes dejar cierto espacio, aproximadamente 1,5 mm. Coloca el sensor alejado de fuentes de calor como pueden ser la batería del equipo, una pantalla u otros chips que desprendan calor.
</details>

<details>
<summary><b>¿Qué le afecta al sensor de CO2?</b></summary>
Los sensores de CO2 no deberían estar expuestos a una humedad alta ni a oxidaciones como la producida por el agua u otros gases oxidantes o ácidos. Si la calibración automática ABC está activada y el sensor empieza a dar valores por debajo de 400ppm, ésta se debe desactivar momentáneamente y volverla a activar cuando recupere los 400ppm o más.
</details>
