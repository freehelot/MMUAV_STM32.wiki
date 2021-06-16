# Board Support Package - Valve TFUC

A layer of software containing hardware specific drivers and other routies that allow embedded system to function in particular hardware environment. All *Valve* hardware specific implementation is contained here.
## Folder Architecture
`\bsp` folder will be used for board support package. Find BSP folder architecture below for mentioned files.
```
bsp
 ┣ inc
 ┃ ┗ bsp
 ┃ ┃ ┃ adc.h
 ┃ ┃ ┗ bsp_valve.h
 
 ┗ src
 ┃ ┃ adc.c
 ┃ ┗ bsp_valve.c
```

### Pin Description:
DAC is used to control **TFUC valves**, while ADC is used to read valve open status.


|   Module        | Description | Note |
|   ---           | ---         |---   | 
|   DAC Module    | DAC1        | CH2  |
|   DAC Pin       | PA5         |   -  |
|   ADC Module    | ADC1        | CH18 | 
|   ADC Pin       | PA4         |   -  |   

---
### **ADC**
- file: adc.c
- header: adc.h
- documentation:  

ADC BSP is used for initialization and bare bones use of ADC peripheral. 
ADC BSP includes following public functions:

```C
void bsp_adc_init(void)
uint32_t bsp_adc_raw_read(void)
uint32_t bsp_adc_ref(void)
uint32_t bsp_adc_max_val(void)
```

and following static function:

```C
static void adc_create_mutex(void)
static void adc_take_mutex(void)
static void adc_give_mutex(void)
static bool bsp_adc_init_all(void)
static bool bsp_adc_poll(void)
```
#### Public functions explanation
- `void bsp_adc_init(void)`
Initializes the ADC peripheral and mutex.
- `uint32_t bsp_adc_raw_read(void)`
Reads raw value from the ADC.
- `uint32_t bsp_adc_ref(void)`
Returns voltage reference value.
- `uint32_t bsp_adc_max_val(void)`
Returns ADC max digital value depending on precision.

#### Static functions explanation
- `static void adc_create_mutex(void)`
  `static void adc_take_mutex(void)`
  `static void adc_give_mutex(void)`
Mutex control functions, self explanatory with function name.
- `static bool bsp_adc_init_all(void)`
Initialization of GPIO, ADC modes and other ADC settings. Defines for settings are predefined at the start of source file for easier changes depending on desired behaviour. Returns true if all initialized successful.
- `static bool bsp_adc_poll(void)`
Function for ADC polling for data with RTOS implemented delays instead of HAL_Delay() for reduced CPU use.

##### Note:
ADC is connected to multiplexer to which several sensors are connected. To prevent loss of data or other problems while reading from different ADC sources, software mutex is implemented to lock reading and prevent any problems or multiple accesses to variables in use while reading.

---


### **VALVE**
- file: bsp_valve.c
- header: bsp_valve.h
- documentation:  




## Valve BSP Initialization

Valve BSP includes following public functions:
```C
bool bsp_valve_init(void)
bool bsp_valve_start(void)
bool bsp_valve_stop (void)
bool bsp_valve_set_value(uint32_t value)
uint32_t bsp_valve_get_value(valve_ch_t valve)
```
and following static function:

```C
static uint32_t bsp_valve_set_dor(uint32_t percent)
static bool bsp_valve_dac_init(void)
```
#### Public functions explanation
- `bool bsp_valve_init(void)`
Initialization of all peripherals for valve (DAC, ADC, BJT)
- `bool bsp_valve_start(void)`
Valve start which includes start od DAC peripheral, starting calibration of ADC turning the BJT off for the DAC to work correctly
- `bool bsp_valve_stop (void)`
Stops the valve which means stopping ADC and DAC peripheral in this case
- `bool bsp_valve_set_value(uint32_t value)`
Sets the value on DAC and the value entered is in percentage. Input value is from 0-100% * 10, so precision is 0.1% and the multiplication here is used to avoid floating numbers.
- `uint32_t bsp_valve_get_value(valve_ch_t valve)`
Gets value from ADC in percengate, input is valve channel or which valve we want to read values from. 

#### Static functions explanation
- `static uint32_t bsp_valve_set_dor(uint32_t percent)`


---


