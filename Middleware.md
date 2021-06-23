Explanation of middleware goes here
TODO

```C
void tmc_get_status(void);
void tmc_set_config(uint8_t mode);
void tmc_init(void);



void mw_tmc2130_io_write(uint8_t cs, uint8_t cmd, uint32_t data);
void mw_tmc2130_io_write_all(uint8_t cmd, uint32_t data);
void mw_tmc2130_io_write_axis(uint8_t axis, uint8_t cmd, uint32_t data);

```

#### Function explanation
- `void mw_tmc2130_io_write(uint8_t cs, uint8_t cmd, uint32_t data);`
Function that writes to stepper driver via spi (command and data) to a desired driver (cs - chip select)

- `void mw_tmc2130_io_write_all(uint8_t cmd, uint32_t data);`
Function that writes to all stepper drivers via spi (command and data)

- `void mw_tmc2130_io_write_axis(uint8_t axis, uint8_t cmd, uint32_t data);`
Function that writes to desired stepper driver axis via spi (command and data)




- `void tmc_init(void)`
Initialize TMC2130 stepper drivers in their startup configuration by writing to registers according to datasheet
- `void tmc_io_write(uint8_t cmd, uint32_t data)`
Function that writes to stepper driver via spi (command and data)
- `void tmc_io_config(void)`
Sets microstepping and initial data tested working best on the platform.
- `void tmc_status(void)`
Currently not implemented, writes to stepper drivers to receive response via logic analyzer.
- `void tmc_io_step_millis(uint32_t millis)`
Function for doing step on stepper motors in millis 
- `void tmc_io_step_usec(uint32_t usec)`
Function for doing step on stepper motors in usec 
- `void tmc_enable(void)`
Enables tmc stepper drivers
- `void tmc_disable(void)`
Disables tmc stepper drivers
- `void tmc_power_on(void)`
Powers on the tmc stepper driver via BJT mosfet.
- `void tmc_power_off(void)`
Powers off the tmc stepper driver via BJT mosfet.




