# Dev boards

| Device       | CE/ FCC         | Power consumption | Support      | Note | cost         | 
| ------------- |:-------------:| -----:| ------------- |:-------------:| :-------------:|
| TTGOv2    | No |[105mA](https://github.com/sudomesh/disaster-radio/issues/45#issuecomment-583372192) (Bluetooth) | Supported| Available pre-flashed  |  [~$17](https://www.aliexpress.com/item/4000396836096.html) | 
| TTGO Tbeam V07 | No     |    ~150mA? |Supported | compile with `pio run -e ttgo-lora32-tbeam` | ~$24 |
| TTGO Tbeam V10 | No     |    ~150mA? |Experimental | May require enabling GPS chip, see [#33 (comment)](https://github.com/sudomesh/disaster-radio/issues/33#issuecomment-590397787)|[~$24](https://www.aliexpress.com/item/33046118166.html)|
| Disaster Radio v5     | No              |   ~100mA      | Todo|Open Source board [in development](https://github.com/sudomesh/disaster-radio/wiki/Board-v5-Plans) | ~$20?     |
| Lopy4      | Yes                |   [~70mA ](https://forum.pycom.io/topic/3709/wake-up-via-lora) (Bluetooth)   | Todo| should be good for infrastructure   | [~$50](https://pycom.io/product/lopy4/)     |
| Sparkfun 1 channel gateway | No     |  [~70mA](https://www.sparkfun.com/products/15006) (Bluetooth) |Experimental | [Edit this](https://github.com/beegee-tokyo/disaster-radio/blob/master/platformio.ini#L16)| [~$35](https://www.sparkfun.com/products/15006)     |
| M5 stack & Ra-01H  | Yes     |   ~140mA |Todo | Only the Ra-01H module [will work](https://github.com/cyberman54/ESP32-Paxcounter/blob/080e7f1c90137dfd42159dabc0763b084775d9b0/src/hal/m5core.h), take care to buy this version, at the correct frequency for your country | [~$35](https://uk.banggood.com/M5Stack-ESP32-MPU9250-9Axies-Motion-Sensor-Core-Extensible-IoT-Development-Board-Kit-p-1240222.html) + [~$18](https://uk.banggood.com/M5Stack-Wireless-LoRa-Module-868MHz-Communicate-Module-Ra-01H-with-Prototyping-Area-SPI-Communication-Protoco-p-1600755.html)      |
| Heltec V2 | No     |    ~100mA |Experimental | Poor performance, short range, <br> compile with `pio run -e heltec-v2` | [~$9](https://www.aliexpress.com/item/1000006969786.html)   |
| TTGO V1 | No     |    ~100mA |Experimental | Poor performance, short range, <br> compile with `pio run -e ttgo-lora32-v1`| [~$9](https://www.aliexpress.com/item/4000452434220.html)   |



# Complete solar nodes 

A user has drafted a list of parts for a solar-powered system [here](https://s.click.aliexpress.com/e/_dU9PdHD) to be used with [this controller](https://www.tindie.com/products/xorbit/lifepo4weredsolar1/), a 20w panel and 4 x 1600mA batteries are probably good for latitude ~50, for higher latitude consider a larger panel. This system is in the early stages of testing, proceed at your own risk. There is a bit of documentation on how to put the solar system together [here](https://hackaday.io/project/170069-disaster-radio-lora-mesh)

Work is also being done on a [custom controller](https://github.com/sudomesh/disaster-radio/wiki/Solar-MPPT-battery-charge-controller)

# Research for custom boards

All are initial estimations, probably missing a component or two and haven't scoured for bulk prices on everything:
* [ESP8266](https://www.aliexpress.com/item/10-sets-D1-Mini-Mini-nodemcu-4-m-bytes-moon-esp8266-WiFi-Internet-of-things-based/32770758142.html) - $2.50
* LoRa Transceiver - [HackRF RFM95W](https://www.digikey.com/products/en/rf-if-and-rfid/rf-transceiver-modules/872?k=RFM95) - $7 OR [Dorji DRF1276G](https://www.tindie.com/products/DORJI_COM/868mhz-915mhz-sx1276-module-drf1276g/) - $6
* [Custom PCB - ~180x120, 4 layer, 100ct](https://www.seeedstudio.com/fusion_pcb.html) - $6.50
* [900MHz Omni-directional Antenna 5dBi](https://www.ebay.com/itm/GSM-900MHZ-Omnidirectional-Wireless-Module-Antenna-SMA-Head-5DBI-19cm/281782888586) - $3
* [Solar Panel - 6V, 3W, 120mAH](https://www.ebay.com/i/121104191012?chn=ps&dispItem=1) - [another option](https://www.tvc-mall.com/details/3w-6v-diy-monocrystalline-silicon-solar-panel-145mm-x-145mm-sku85020025a.html) - $5-6
* [LiOn Battery](http://www.dx.com/p/ultrafire-18650-3-7v-3600mah-batteries-pair-50486) - 3.7V 3600mAh - $4
OR
* LTO battery? - NEED TO RESEARCH COSTS
* Battery charging circuit: [CN3791](https://www.aliexpress.com/item/Free-Shipping-10pcs-lot-CN3791-single-lithium-battery-charge-management-patch-SSOP10-new-original/32554882437.html) + passive components - $1.50
* [3.3V buck converter](https://www.adafruit.com/product/2745) - $5
* Enclosure - ~$5

Total: ~$40