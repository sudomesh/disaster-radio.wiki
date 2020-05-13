# Dev boards

| Device       | CE/ FCC         | Power consumption | Support      | Note | cost         | 
| ------------- |:-------------:| -----:| ------------- |:-------------:| :-------------:|
| TTGOv2    | No |[105mA](https://github.com/sudomesh/disaster-radio/issues/45#issuecomment-583372192) (Bluetooth) | Supported| Available pre-flashed  |  [~$17](https://www.aliexpress.com/item/4000396836096.html) | 
| TTGO Tbeam V07 | No     |    ~150mA? |Supported | compile with `pio run -e ttgo-lora32-tbeam` | ~$24 |
| TTGO Tbeam V10 | No     |    ~150mA? |Experimental | May require enabling GPS chip, see [#33 (comment)](https://github.com/sudomesh/disaster-radio/issues/33#issuecomment-590397787)|[~$24](https://www.aliexpress.com/item/33046118166.html)|
| Disaster Radio v5     | No              |   ~100mA      | Todo|Open Source board [in development](https://github.com/sudomesh/disaster-radio/wiki/Board-v5-Plans) | ~$20?     |
| Lopy4      | Yes                |   [~70mA ](https://forum.pycom.io/topic/3709/wake-up-via-lora) (Bluetooth)   | [Experimental](https://github.com/sudomesh/disaster-radio/issues/42#issuecomment-596119983) | should be good for infrastructure   | [~$50](https://pycom.io/product/lopy4/)     |
| Sparkfun 1 channel gateway | No     |  [~70mA](https://www.sparkfun.com/products/15006) (Bluetooth) |Experimental | [Edit this](https://github.com/beegee-tokyo/disaster-radio/blob/master/platformio.ini#L16)| [~$35](https://www.sparkfun.com/products/15006)     |
| M5 stack & Ra-01H  | Yes     |   ~140mA |Todo | Only the Ra-01H module [will work](https://github.com/cyberman54/ESP32-Paxcounter/blob/080e7f1c90137dfd42159dabc0763b084775d9b0/src/hal/m5core.h), take care to buy this version, at the correct frequency for your country | [~$35](https://uk.banggood.com/M5Stack-ESP32-MPU9250-9Axies-Motion-Sensor-Core-Extensible-IoT-Development-Board-Kit-p-1240222.html) + [~$18](https://uk.banggood.com/M5Stack-Wireless-LoRa-Module-868MHz-Communicate-Module-Ra-01H-with-Prototyping-Area-SPI-Communication-Protoco-p-1600755.html)      |
| Heltec V2 | No     |    ~100mA |Experimental | Poor performance, short range, <br> compile with `pio run -e heltec-v2` | [~$9](https://www.aliexpress.com/item/1000006969786.html)   |
| TTGO V1 | No     |    ~100mA |Experimental | Poor performance, short range, <br> compile with `pio run -e ttgo-lora32-v1`| [~$9](https://www.aliexpress.com/item/4000452434220.html)   |
| Lostik | No     |    ~100mA |Experimental | [Info here](https://github.com/sudomesh/disaster-radio/issues/70)| [~$44](https://ronoth.com/products/lostik)   |



# Complete solar nodes 

Below is a draft list of parts for a solar-powered system, also [here as Aliexpress list](https://s.click.aliexpress.com/e/_dU9PdHD) to be used with [this controller](https://www.tindie.com/products/xorbit/lifepo4weredsolar1/), the only tool required for assembly is a screwdriver. 

* Solar systems are very context-dependent. This system is designed with these assumptions: The device is using BLE rather than Wifi, it is clocked at 80Mhz and there is at least 1 kWh/m2/day of irradiance during midwinter. 
* Where there is at least 1 kWh/m2/day in winter; A 20w panel and 4 x 1800mA batteries are probably adequate. If you get more than [1 kWh/m2/day in winter](http://www.solarelectricityhandbook.com/solar-irradiance.html) you could try a smaller panel or battery bank. If you get less than this, then you need a larger panel and battery bank.

| Part      | Spec         | Source     | Note | cost         | 
| ------------- |:-------------:|  ------------- |:-------------:| :-------------:|
| 1 x Solar panel    | 10w - 40w, glass lasts longer| Aliexpress/ Ebay   | Ensure that your panel comes with a built-in [Schottky diode](https://en.wikipedia.org/wiki/Schottky_diode#Reverse_current_and_discharge_protection), or [add one](https://www.aliexpress.com/af/schottky-diode.html?trafficChannel=af&d=y&CatId=0&SearchText=schottky+diode&ltype=affiliate&SortType=price_asc&groupsort=1&page=1) to the circuit yourself|  [~$40](https://s.click.aliexpress.com/e/_dYGUkju) |
| 1x LifePO4 charge controller     | LifePO4 are considerably safer than other Lithium batteries | Tindie   | Xorbit will solder screw terminals to the solar controller on request for a couple of dollars. The specified batteries can handle 3A charge current. Ask for the Thermistor to be included with the charge controller. If it falls below freezing in your climate add [heating pads](https://www.aliexpress.com/item/4000603792416.html) to the batteries | [~$20](https://www.tindie.com/products/xorbit/lifepo4weredsolar1/)      | 
| 1x Twin core cable     |   0.5mm or thicker     | Aliexpress/ local    | to connect the panel to the charge controller | [~$1](https://www.aliexpress.com/item/33053500652.html)  | 
| 4x 18650 LifePO4     | 1800MAh       | Aliexpress    | Should include under/overvoltage protection to stop any battery charge state from diverging too far from the others | [~$25](https://www.aliexpress.com/item/32693860069.html)      | 
| 1 x Antenna    | 868Mhz or 915Mhz, Male SMA, Physically thinner than 0.8cm.     | Aliexpress    | Testing needed | [~$3.5](https://www.aliexpress.com/item/32806560829.html)    | 
| 1x Waterproof box    | IP68   | Aliexpress    | The one specified includes pre-drilled cable glands | [~$5](https://www.aliexpress.com/item/4000442364567.html)    | 
| 2x Battery holder    | Parallel 18650 holder   | Aliexpress    | The one specified includes pre-soldered cables | [~$2.5](https://www.aliexpress.com/item/32900464090.html)    | 
| 1 x Adhesive silicone    | *  | Aliexpress    | To hold components in place | [~$3.5](https://www.aliexpress.com/item/32937386378.html)    | 
| -     | -       | -    | **Total** |    **~$100**      | 


* There is a bit of documentation on how to put the solar system together [here](https://hackaday.io/project/170069-disaster-radio-lora-mesh)
* Work is also being done on a [custom controller](https://github.com/sudomesh/disaster-radio/wiki/Solar-MPPT-battery-charge-controller)





