
```bash
sudo apt install gcc-arm-none-eabi
```

### rpi5 armv7 32bit
-- -
```bash
sudo apt update
sudo apt install binutils gcc-arm-linux-gnueabihf
```

After that you can run the assembler like this
```bash
arm-linux-gnueabihf-as <file>.s -o <file>.o
```

Then you compile using this command
```bash
arm-linux-gnueabihf-gcc <file>.o -o <file> -nostdlib -static
```