## Sensor pines
|Metricas|Sensor|Pin Arduino|Nombre en hoja de datos|Librería| 
|-|:-:|:-:|:-:|:-:|
|Rayos UV|**VMEL6075**|I2C|SDA/SCL|SparkFun_VEML6075_Arduino_Library|
|Presión atmósferica/ temperatura / humedad|**BME280**|I2C|SDA/SCL|SparkFunBME280|
|CO2, eCO2|**CCS811**|I2C|SDA/SCL|Adafruit_CCS811|
|Humo de cigarro|**MAX30105**|I2C|SDA/SCL||
|CO/NO2|**MICS4514**|A1(IN)=NO2 A2(IN)=CO  D9(OUT)=PRE HEATING|NO2=ADC_OX  CO=ADC_NO2 PRE_HEATING|N/A (Datos lectura análogica)|
|Nivel de sonido|**LM324**| A0=DECIBEL|ENVOL|N/A (Datos lectura análogica)|
