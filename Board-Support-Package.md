A layer of software containing hardware specific drivers and other routines that allow embedded system to function in particular hardware environment. All project hardware specific implementation is contained here.
## Folder Architecture
`\bsp` folder will be used for board support package. Find BSP folder architecture below for mentioned files.
```
bsp
 ├── inc
 ┃   ┃
 ┃   ├── bsp.h
 ┃   ├── bsp_gpio.h
 ┃   ├── bsp_spi.h
 ┃   ├── bsp_sys.h
 ┃   ├── bsp_tim.h
 ┃   └── bsp_usart.h
 ┃  
 ├── src
 ┃   ┃ 
 ┃   ├── bsp.c
 ┃   ├── bsp_gpio.c
 ┃   ├── bsp_spi.c
 ┃   ├── bsp_sys.c
 ┃   ├── bsp_tim.c
 ┃   └── bsp_usart.c
```
---
### **GPIO**
- file: bsp_gpio.c
- header: bsp_gpio.h
- documentation:  
GPIO initialization and enabling for every peripheral on board.

### Pin Description:

|   Module          | Description     | Note |
|   ---             | ---             | ---   | 
|   USART Module    | USART2          | ---   |
|   USART RX Pin    | PA2             | ---   |
|   USART TX Pin    | PA3             | ---   |
|                   |                 |       | 
|   SPI Module      | SPI1            | ---   | 
|   SPI SCK Pin     | PB3             | ---   |   
|   SPI MOSI Pin    | PA6             | ---   |   
|   SPI MISO Pin    | PA7             | ---   |   
|   SPI CS1  Pin    | PC4             | X axis| 
|   SPI CS2  Pin    | PC5             | X axis| 
|   SPI CS3  Pin    | PB0             | Y axis| 
|   SPI CS4  Pin    | PB1             | Y axis| 
|                   |                 |       | 
|   ADC Module      | ADC3            | ---   | 
|   ADC Pin         | PA1             | ---   |   
|                   |                 |       | 
|   DAC Module      | DAC1            | ---   | 
|   DAC Pin         | PA4             | ---   |  
|                   |                 |       | 
|   BJT Module      | ---             | ---   | 
|   BJT Pin         | PD13            | ---   | 
|                   |                 |       |
|   TMC2130 Module  | ---             | ---   | 
|   EN Pin          | PA10            | ---   | 
|   DIR_X Pin       | PA9             | ---   | 
|   DIR_Y Pin       | PC8             | ---   | 
|   STEP_X Pin      | PA8             | ---   | 
|   STEP_Y Pin      | PC9             | ---   | 
|                   |                 |       |
|   LED Module      | ---             | ---   |
|   LED1 Pin        | PD12            | ---   | 
|   LED2 Pin        | PD14            | ---   | 
|                   |                 |       |
|   Free Module     | ---             | ---   |
|   Free Pin        | PD15            | ---   | 

BSP GPIO includes following public functions:

```C
void bsp_gpio_init(void);
void bsp_usart2_gpio_init(void);
void bsp_spi_gpio_init(void);

void bsp_gpio_chipselect(uint8_t cs);
void bsp_gpio_chipselect_reset(void);
void bsp_gpio_chipselect_all(void);
```

and following private functions:

```C
static void bsp_stepper_gpio_init(void);
static void bsp_bjt_gpio_init(void);
static void bsp_led_gpio_init(void);
```
#### Public functions explanation
- `void bsp_gpio_init(void)`
Initializes all GPIO peripherals
- `void bsp_usart2_gpio_init(void)`
Initializes USART2 GPIOs
- `void bsp_spi_gpio_init(void)`
Initializes SPI1 GPIOs

- `void bsp_gpio_chipselect(uint8_t cs)`
Selects desired stepper driver  via CS pin.
- `void bsp_gpio_chipselect_reset(void)`
Resets all CS pins to zero
- `void bsp_gpio_chipselect_all(void)`
Selects all drivers by enabling all CS pins.

#### Private functions explanation
- `static void bsp_stepper_gpio_init(void)`
Initializes stepper GPIOs
- `static void bsp_bjt_gpio_init(void)`
Initializes BJT for stepper voltage switch
- `static void bsp_led_gpio_init(void)`
Initializes LEDs
---
### **SPI**
- file: bsp_spi.c
- header: bsp_spi.h
- documentation:  
SPI initialization for SPI1.

---
### **USART**
- file: bsp_usart.c
- header: bsp_usart.h
- documentation:  
USART initialization for USART2

---
### **SYS**
- file: bsp_sys.c
- header: bsp_sys.h
- documentation:  
Clock configuration and error handler implementation.

---
### **TIM**
- file: bsp_tim.c
- header: bsp_tim.h
- documentation:  
Timer 2 initialization and non-blocking functions for delays and/or waiting in microseconds.

---
### **BSP**
- file: bsp.c
- header: bsp.h
- documentation:  
Main file which calls other bsp files and initializes everything in correct order.