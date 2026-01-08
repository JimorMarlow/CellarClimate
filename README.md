
# Cellar Climate

## Features

- Контроллер влажности и температуры в подвале.
- Отправка текущих значений в главную метеостанцию (ESP NOW, MMQT?), извещение на телеграм бот
- Управление вытяжкой подвала и осушителя.
- Контроль количества воды, которую собрал осушитель, отключение осушителя, нотификация о необходимости вынести воду.

## Hardware

- "WEMOS D1 mini" или "ESP32-C3 super mini" 
- OLED SH1106 c энкодером на плате 3.3V https://sl.aliexpress.ru/p?key=337AVN9
- HTU21 IIC/I2C Digital Temperature Humidity Sensor Breakout Board Module 3V-5V NEW https://sl.aliexpress.ru/p?key=FV7AVCO
- Твердотельное реле SSR-40DA 220В для управления вентилятором вытяжки и розеткой осушителя воздуха (2 шт) https://ozon.ru/t/uCjg6X2
- Модуль весов до 10кг для измерительной платформы с ёмкостью для конденсированной воды Estardyn Load Cell 10KG HX711 AD Module Weight Sensor Electronic Scale Aluminum Alloy Weighing Pressure Sensor https://sl.aliexpress.ru/p?key=Gl7AVVb
####Подключение:
Красный к E+
От черного до E-
От зеленого до А+
От белого до А-

- Розетка 2К 16 А 250 В INSPIRIA Legrand белый (2 шт) https://ozon.ru/t/wWBtF5U
- или два узких разъема "brazillian socket" https://sl.aliexpress.ru/p?key=YReAV9e для подключение вентилятора и осушителя (проверить совместимость с "EU 2-Pin" plug)
- Модуль питания AC-DC, вход AC 220В, выход DC 5В, 3Вт HLK-PM01 https://ozon.ru/t/9wvL0CS

## License

This repository is open-source and available under the MIT License.

## Contact

For any questions or issues, please open an issue on the respective project's GitHub page.
