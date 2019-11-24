The **Advanced Software Framework (ASF)** provides a rich set of proven drivers and code modules developed by experts to reduce design time. It simplifies the usage of microcontrollers by providing an abstraction to the hardware through drivers and high-value middlewares. ASF is a free and open-source code library designed to be used for evaluation, prototyping, design and production phases.

[LINK Doc](https://www.microchip.com/mplab/avr-support/advanced-software-framework)

[LINK Boards](https://asf.microchip.com/docs/latest/)

_Note: This platform support only ASF for SAMR34/35_

## INI
[PIO Docs - Section](https://docs.platformio.org/en/latest/projectconf/section_env.html)

```ini
[env:samr34xpro]
platform = sam-lora
board = samr34xpro
framework = baremetal

;monitor_port = COMx     
;monitor_speed = 115200  

;ENABLE ASF, default empty, only CMSIS
board_build.asf = enable

;OTHER -D flags for ASF
;build_flags =
;   -DAC_CALLBACK_MODE=true
;   -DADC_CALLBACK_MODE=true
;   -DDAC_CALLBACK_MODE=true
;   -DUSART_CALLBACK_MODE=true
;   -DSPI_CALLBACK_MODE=true
;   -DI2C_MASTER_CALLBACK_MODE=true
;   -DTCC_ASYNC=true
;   -DTRNG_CALLBACK_MODE=true
;   -DWDT_CALLBACK_MODE=true
```

## Examples
* [Blink](https://github.com/Wiz-IO/framework-sam-lora/tree/master/examples/asf_blink)