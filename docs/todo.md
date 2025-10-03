## Ошибка сборки [env:esp32-c3-devkitm-1]

[+] Разобраться с ошибкой сборки, вроде бы не хвататет модуля intelhex, установил. Ситуация не изменилась
pip install intelhex
Решение: нужно было установить модуль в питон, который использовался PlatformIO для сборки:
cd C:\Users\<user_name>\.platformio\penv\Scripts\
pip3 install intelhex
