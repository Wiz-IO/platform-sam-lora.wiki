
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