# S-IoT Web Flasher

<img src=".github/flasher.webp" alt="The flasher page: buttons to connect the board and start, the baud rate, and a terminal below" width="100%" />

**[Open it](https://siot-web-flasher.vercel.app)** · Install firmware on an ESP32 or ESP8266 and read its serial output from the browser. There is nothing to install on the computer: the page talks to the board through [Web Serial](https://developer.mozilla.org/en-US/docs/Web/API/Web_Serial_API).

I made it as a research project at [Engenharia do Futuro](https://engenhariadofuturo.com.br/), for the SIOT (Seu IoT) platform.

## Using it

You need Chrome, Edge or another Chromium browser on a computer. Firefox and Safari do not have Web Serial.

1. Plug the board in with a USB cable that carries data. If no port shows up, install the driver of its USB chip.
2. Open [the installer](https://siot-web-flasher.vercel.app/install), choose your `.bin` file and start.
3. When it finishes, connect again to follow the log.

To only read or write on the serial port, use the **Serial Monitor** tab of the first page. It understands ANSI colors.

## Running it

```bash
npm install
npm start
```

The first page can also offer firmware from a list. It comes without any: put your files in `public/firmwares/` and list them in `availableFirmwares`, in [`WebFlasherPage.tsx`](src/pages/WebFlasherPage.tsx).

On Windows, `check_coms.cmd` shows the serial ports as they come and go.

## How it was made

React and TypeScript with Material UI. [esptool-js](https://github.com/espressif/esptool-js), from Espressif, does the writing: [`flashService.ts`](src/services/flashService.ts) drives it, and [`flashReadService.ts`](src/services/flashReadService.ts) reads the port.

## License

[Apache 2.0](LICENSE)
