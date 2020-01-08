**此文本适用于版本v0.x.x(即v1.0.0之前的旧版本固件)**

zDC1支持接入home assistant(一下简称为ha).

## zDC1设置

zDC1通过MQTT服务器接入ha.通过[MQTT配置](https://github.com/a2633063/zDC1_public/wiki/开始使用#MQTT配置)使zDC1接入ha连接的MQTT服务器.即可



## home assistant配置

注意: 不建议为了此排插入坑hass,使用hass需要很多时间专门来学习相关内容.本人没有精力教授hass相关配置.仅提供配置文件.请自行学习相关配置方式

以下内容中,

`MAC`为设备的mac地址小写,如`123456789abc`

`XXXX`为唯一标识符,保证接入多个dc1时,每个dc1的XXXX不同即可.

>  注意:如果接入多个zDC1,请保证以下 `name`字段唯一性

```
switch:
  - platform: mqtt
    name: 'zDC1_plug0_XXXX'
    state_topic: 'homeassistant/switch/MAC/plug_0/state'
    command_topic: 'device/zdc1/set'
    payload_on: '{"mac":"MAC","plug_0":{"on":1}}'
    payload_off: '{"mac":"MAC","plug_0":{"on":0}}'
  - platform: mqtt
    name: 'zDC1_plug1_XXXX'
    state_topic: 'homeassistant/switch/MAC/plug_1/state'
    command_topic: 'device/zdc1/set'
    payload_on: '{"mac":"MAC","plug_1":{"on":1}}'
    payload_off: '{"mac":"MAC","plug_1":{"on":0}}'
  - platform: mqtt
    name: 'zDC1_plug2_XXXX'
    state_topic: 'homeassistant/switch/MAC/plug_2/state'
    command_topic: 'device/zdc1/set'
    payload_on: '{"mac":"MAC","plug_2":{"on":1}}'
    payload_off: '{"mac":"MAC","plug_2":{"on":0}}'
  - platform: mqtt
    name: 'zDC1_plug3_XXXX'
    state_topic: 'homeassistant/switch/MAC/plug_3/state'
    command_topic: 'device/zdc1/set'
    payload_on: '{"mac":"MAC","plug_3":{"on":1}}'
    payload_off: '{"mac":"MAC","plug_3":{"on":0}}'

sensor:
  - platform: mqtt
    name: 'dc1_power_XXXX'
    state_topic: 'homeassistant/sensor/MAC/power/state'
    unit_of_measurement: 'W'
    icon: 'mdi:gauge'
    value_template: '{{ value_json.power }}'
  - platform: mqtt
    name: 'dc1_current_XXXX'
    state_topic: 'homeassistant/sensor/MAC/power/state'
    unit_of_measurement: 'A'
    icon: 'mdi:gauge'
    value_template: '{{ value_json.current}}'
  - platform: mqtt
    name: 'dc1_voltage_XXXX'
    state_topic: 'homeassistant/sensor/MAC/power/state'
    unit_of_measurement: 'V'
    icon: 'mdi:gauge'
    value_template: '{{ value_json.voltage}}'


homeassistant:
  customize:
    switch.zDC1_plug0_XXXX:
      friendly_name: DC1总开关
    switch.zDC1_plug1_XXXX:
      friendly_name: DC1插槽1
    switch.zDC1_plug2_XXXX:
      friendly_name: DC1插槽2
    switch.zDC1_plug3_XXXX:
      friendly_name: DC1插槽3
    sensor.dc1_power_XXXX:
      friendly_name: DC1功率
    sensor.dc1_current_XXXX:
      friendly_name: DC1电流
    sensor.dc1_voltage_XXXX:
      friendly_name: DC1电压

group:
  dc1_XXXX:
    name: DC1插座
    control: hidden
    view: no
    entities:
      - sensor.dc1_power_XXXX
      - sensor.dc1_voltage_XXXX
      - sensor.dc1_current_XXXX
      - switch.zDC1_plug0_XXXX
      - switch.zDC1_plug1_XXXX
      - switch.zDC1_plug2_XXXX
      - switch.zDC1_plug3_XXXX

```

