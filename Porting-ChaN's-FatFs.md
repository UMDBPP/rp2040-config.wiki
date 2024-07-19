Wish I had seen this earlier, someone implemented a FAT filesystem in C89 and made it nice and easy to port. So I'm going to do that and have it write to FRAM.

I'm going to be leaving notes here as I go along.

http://elm-chan.org/fsw/ff/doc/appnote.html

![image](https://github.com/user-attachments/assets/5c925d52-96e8-42fe-a854-17f4e402374a)

wow it has been a minute since I took 216, all these required functions that I care about are defined in ff.h and diskio.h so I can just define them in my test file for now.

right now the implementation is very simple and completely ignores drive numbers and such since I just want something that works for this first pass. I should come back and generalize it out a bit further, in that case I could totally have this mount the RP2040's flash as a storage medium too, provided I can ensure some async things.

Ok I didn't make any notes but I have something that compiles with my example, commit @7741f02

```cpp
#include <stdio.h>
#include <string.h>

#include "hardware/gpio.h"
#include "hardware/spi.h"
#include "pico/stdlib.h"
#include "rp2040-config/MB85RS1MT.h"
#include "rp2040-config/config.h"
#include "rp2040-config/ff15/source/ff.h"

Config test_config;

int main() {
    stdio_init_all();

    sleep_ms(5000);

    printf("Config Lib Test Compiled %s %s\n", __DATE__, __TIME__);

    FATFS fs;
    FRESULT fr = f_mount(&fs, "", 1);

    if (FR_OK != fr) panic("f_mount error: (%d)\n", fr);
    FIL fil;
    const char* const filename = "filename.txt";
    fr = f_open(&fil, filename, FA_OPEN_APPEND | FA_WRITE);
    if (FR_OK != fr && FR_EXIST != fr)
        panic("f_open(%s) error:  (%d)\n", filename, fr);
    if (f_printf(&fil, "Hello, world!\n") < 0) {
        printf("f_printf failed\n");
    }
    fr = f_close(&fil);
    if (FR_OK != fr) {
        printf("f_close error: (%d)\n", fr);
    }
    f_unmount("");

    printf("Goodbye, world!");

    while (true) {
    }
}
```