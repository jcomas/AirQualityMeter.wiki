<details>
<summary><b>¿Qué tipo de sensor debería escoger para medir CO2 en interiores con personas?</b></summary>
<p style="text-align: justify">Para este caso, tendrías que seleccionar un sensor del tipo NDIR.</p>
</details>

<details>
<summary><b>¿Qué sensor me recomendarías para un proyecto en Arduino o utilizando ESPHome?</b></summary>
<p style="text-align: justify">Para estos entornos, los sensores que mejor están soportados son: SenseAir S8 LP (004-0-0053), SenseAir Sunrise (006-0-0002), Sensirion SCD30 y Winsen MH-Z19.</p>
</details>

<details>
<summary><b>¿Y para un proyecto de bajo consumo como puede ser un dispositivo con baterías?</b></summary>
<p style="text-align: justify">En estos casos hay pocas opciones: SenseAir Sunrise y Cubic CM1106SL-NS, no obstante, puedes poner una batería de más capacidad si no quieres utilizar estos sensores de bajo consumo.</p>
</details>

<details>
<summary><b>¿Me podría servir un sensor del tipo MOX cómo AMS CCS811?</b></summary>
<p style="text-align: justify">No, porqué un sensor MOX no reacciona correctamente a los cambios de CO2 que se producen en un ambiente, debes utilizar un sensor del tipo NDIR.</p>
</details>

<details>
<summary><b>¿Qué rango debería tener un medidor de CO2?</b></summary>
<p style="text-align: justify">Lo más habitual es medir en el rango de 400 a 2000 ppm, por debajo no hace falta porqué al aire libre sin contaminación está alrededor de 400 ppm y cómo debemos preocuparnos a partir de 1000 ppm no hace falta medir mucho más. Si los niveles fueran muy altos el sensor igualmente va a medir el máximo que llega.</p>
</details>

<details>
<summary><b>¿Qué quiere decir eCO2? ¿Me sirve para medir el CO2 en interiores con personas?</b></summary>
<p style="text-align: justify">eCO2 es una equivalencia del CO2, no es una medida real sino calculada, utilizada en sensores del tipo MOX. Por tanto, no sirve para medir el CO2 en interiores con personas.</p>
</details>

<details>
<summary><b>¿A partir de qué nivel de CO2 debería tomar alguna precaución?</b></summary>
<p style="text-align: justify">A partir de 700-800 ppm ya podrías avisar (si hay personas muy sensibles a partir de 600 ppm) y no se debería de superar los 1.000 ppm. La gravedad depende del nivel de exposición de CO2 y el tiempo que una persona esté expuesta. Como el nivel de CO2 cambia rápidamente, es aconsejable realizar medidas cada 1 o 2 minutos, si haces más medidas en menos tiempo que 1 minuto consumirás mucha más energía. Para sistemas con baterías es recomendable cada 1 o 2 minutos, no antes.</p>
</details>

<details>
<summary><b>¿Enchufo el sensor y no me da una medida en pocos segundos, qué ocurre?</b></summary>
<p style="text-align: justify">Los sensores NDIR pueden tener un tiempo de respuesta de hasta casi 120 segundos, la primera vez puede tardar esto debido al calentamiento de la lámpara que lleva dentro, pero las siguientes veces será más rápido. Los sensores más nuevos ya no necesitan tanto tiempo.</p>
</details>
