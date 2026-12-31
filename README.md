# MAC Sniffer

## What is this project about?

[![MAC Sniffer](http://img.youtube.com/vi/tu_N1xqSLxA/0.jpg)](http://www.youtube.com/watch?v=tu_N1xqSLxA "MAC Sniffer")


In the above video you will learn what is a MAC Sniffer, why I built it and how you can build your own.

If you are looking for a TL;DR version: It is a simple stand-alone tool used to read network equipment MAC address and display it on screen as text and a QR code. And it can also work with devices that don't even have an OS installed.

If you find this video/project useful, I would really love to hear from you.
<br/><br/>

## Can I buy one?

No. But you can easily build your own. :)
<br/><br/>

## Can I build my own?

Yes! It is super simple and uses only off-the-shelf parts.

You will need

- [Wiznet W5500-EVB-Pico](https://docs.wiznet.io/Product/iEthernet/W5500/w5500-evb-pico) development board
- 1.69" 240x280 ST7789V2 Display Module ([Seeed Studio](https://www.seeedstudio.com/1-69inch-240-280-Resolution-IPS-LCD-Display-Module-p-5755.html),  [Waveshare](https://www.waveshare.com/1.69inch-lcd-module.htm))
<br/><br/>

### 1. Prepare the development board (Install Circuit Python)

1. Place the development board into bootloader mode (hold `BOOTSEL` button and then connect USB cable.
2. Pico2040 will report as a new USB drive
3. Copy `adafruit-circuitpython-wiznet_w5500_evb_pico-en_US-9.1.4.uf2` file from the firmware folder to the Pico2040
4. The board will reload and new `CIRCUITPY` drive will appear


### 2. Setup Python code

1. Copy all files from `pico_content` folder to root of your `CIRCUITPY` drive
2. Power cycle the board


### 3. Wire the display

Follow the below table to connect your display to the Pico2040

| Display       | Pico2040      |
| ------------- | ------------- |
| VCC           | 3V3           |
| GND           | GND           |
| DIN           | GP19          |
| CLK           | GP18          |
| CS            | GP22          |
| DC            | GP26          |
| RST           | GP27          |
| BL            | GP28          |


<br><br>

## Useful links

Blog page: https://sasakaranovic.com/projects/mac-sniffer/

YouTube video: http://www.youtube.com/watch?v=tu_N1xqSLxA


<br/>

## Join the community

[![Sasa Karanovic Forum](https://raw.githubusercontent.com/SasaKaranovic/common/master/assets/footer_forum.png) Join us on Forum](https://sklnk.com/forum)

[![Sasa Karanovic Discord Server](https://raw.githubusercontent.com/SasaKaranovic/common/master/assets/footer_discord.png) Join us on Discord](https://sklnk.com/discord)

<br/>

## Where you can find more

[![Sasa Karanovic Website](https://raw.githubusercontent.com/SasaKaranovic/common/master/assets/footer_homepage.png) Home Page](https://sasakaranovic.com)

[![Web Shop](https://raw.githubusercontent.com/SasaKaranovic/common/master/assets/footer_shop.png) Web Shop](https://shop.sasakaranovic.com)

[![Project Documentation](https://raw.githubusercontent.com/SasaKaranovic/common/master/assets/footer_docs.png) Documentation](https://docs.sasakaranovic.com)

[![Sasa Karanovic on YouTube](https://raw.githubusercontent.com/SasaKaranovic/common/master/assets/footer_youtube.png) YouTube](https://youtube.com/@SasaKaranovic)

[![Sasa Karanovic on GitHub](https://raw.githubusercontent.com/SasaKaranovic/common/master/assets/footer_github.png) GitHub](https://sklnk.com/github)

[![Sasa Karanovic on Instagram](https://raw.githubusercontent.com/SasaKaranovic/common/master/assets/footer_instagram.png) Instagram](https://sklnk.com/instagram)

[![Sasa Karanovic on X](https://raw.githubusercontent.com/SasaKaranovic/common/master/assets/footer_twitter.png) X](https://sklnk.com/twitter)

[![Support through GitHub Sponsorship](https://raw.githubusercontent.com/SasaKaranovic/common/master/assets/footer_github.png) Support @ GitHub](https://sklnk.com/sponsor-github)
