
## INI

```ini
[env:samr34xpro]
platform = sam-lora
board = samr34xpro
framework = baremetal

board_build.asf = enable

;-D AC_CALLBACK_MODE=true
;-D ADC_CALLBACK_MODE=true
;-D DAC_CALLBACK_MODE=true
;-D USART_CALLBACK_MODE=true
;-D SPI_CALLBACK_MODE=true
;-D I2C_MASTER_CALLBACK_MODE=true
;-D TCC_ASYNC=true
;-D TRNG_CALLBACK_MODE=true
;-D WDT_CALLBACK_MODE=true
```