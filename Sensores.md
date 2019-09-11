Para llevar a cabo la programación con Arduino IDE y cada uno de los sensores es necesario agregar las librerías de la tabla siguiente, para leer los datos de CO y NO2 (MICS4514) y los niveles de ruidos (Micrófono) son directamente entradas analógicas las cuales se mencionan en la tabla.   

## Pines de los sensores
|Metricas|Sensor|Pin Arduino|Nombre en hoja de datos|Librería|Ejemplo scketch| 
|-|:-:|:-:|:-:|:-:|:-:|
|Rayos UV|**VMEL6075**|I2C|SDA/SCL|SparkFun_VEML6075_Arduino_Library|https://github.com/ElectronicCats/CatWAN_Citizen/blob/master/Firmware/read_VEML6075/read_VEML6075.ino|
|Presión atmósferica/ temperatura / humedad|**BME280**|I2C|SDA/SCL|SparkFunBME280|https://github.com/ElectronicCats/CatWAN_Citizen/blob/master/Firmware/BME280_read/BME280_read.ino|
|CO2, eCO2|**CCS811**|I2C|SDA/SCL|Adafruit_CCS811|https://github.com/ElectronicCats/CatWAN_Citizen/blob/master/Firmware/CCS811_read/CCS811_read.ino|
|Humo de cigarro|**MAX30105**|I2C|SDA/SCL|||
|CO/NO2|**MICS4514**|A1(IN)=NO2 A2(IN)=CO  D9(OUT)=PRE HEATING|NO2=ADC_OX  CO=ADC_NO2 PRE_HEATING|N/A (Datos lectura análogica)|https://github.com/ElectronicCats/CatWAN_Citizen/blob/master/Firmware/read_mics4514/read_mics4514.ino|
|Nivel de sonido|**Micrófono**| A0=DECIBEL|ENVOL|N/A (Datos lectura análogica)|https://github.com/ElectronicCats/CatWAN_Citizen/blob/master/Firmware/read_sound/read_sound.ino|
