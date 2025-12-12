## Conclusiones

* La estación desarrollada demostró que es posible integrar sensores avanzados como el SPS30 y el BME688 con un ESP32, obteniendo datos en tiempo real de material particulado, variables ambientales y compuestos volátiles, lo cual permite una caracterización básica pero confiable de la calidad del aire.

* El uso de una pantalla TFT facilitó la visualización inmediata de los valores medidos, mejorando la interacción del usuario y permitiendo validación rápida de los datos sin necesidad de plataformas externas.

* Microcontrolador ESP32, gracias a su conectividad WiFi y capacidad de procesamiento, permitió una plataforma flexible, de bajo costo y fácilmente escalable para aplicaciones educativas, ciudadanas o de investigación preliminar.

* Aun así, se evidenciaron limitaciones relacionadas con la estabilidad de medición en entornos variables debido a la falta de mediciones contínuas.

## Recomendaciones para trabajos futuros

### Implementar calibración avanzada:
Integrar algoritmos de calibración cruzada o comparar los datos con estaciones de referencia para mejorar la precisión del SPS30 y del BME688 en diferentes condiciones climáticas.

### Optimizar el consumo energético:
Evaluar modos de bajo consumo del ESP32 y el uso de energías alternativas (panel solar) para desarrollar versiones autónomas y aptas para monitoreo continuo en exteriores.

### Ampliar el sistema con más sensores:
Considerar la inclusión de sensores de NO₂, O₃ o CO, así como módulos de viento y radiación solar para obtener un análisis más completo de la dinámica atmosférica.

### Aplicar procesamiento avanzado de datos:
Explorar modelos basados en machine learning para el BME688 y algoritmos de detección de anomalías que identifiquen eventos de contaminación o fallas de medición.

### Diseñar un gabinete robusto:
Crear una carcasa resistente a la intemperie con flujo de aire controlado para proteger los sensores sin alterar sus mediciones.