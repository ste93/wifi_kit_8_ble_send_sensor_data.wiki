This module is specific for the communication management, in particular for the Bluetooth Low Energy.
It uses the ArduinoSerial library and an SH-HC-08 Bluetooth module.
In particular this module establishes a serial communication with the BLE module over pins 13 for RX and 15 for TX and sends the data over it. Due to the software of SH-HC-08 we cannot declare BLE Services and Characteristics, so we use the default service (ffe0) and the default characteristic (ffe1).

it has 2 functions:
* [setupBluetooth()](https://github.com/ste93/wifi_kit_8_ble_send_sensor_data/wiki/setupBluetooth())
* sendDataOverBLE()