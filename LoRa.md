## Transmission time calculation

Someone put together a [nice google sheet calculator](https://docs.google.com/spreadsheets/d/1voGAtQAjC1qBmaVuP1ApNKs1ekgUjavHuVQIXyYSvNc/edit#gid=0) for airtime / time-on-air / transmission time.

## Modulation scheme details

The LoRa modulation scheme is closed and patented. I'm really hoping to have DisasterRadio v2 hardware using low bandwidth SDR instead of these chips. I know @papazoga is keen on working that. However, since no affordable transmit-capable SDR systems exist, for now these chips are our best bet at getting to prototype and v1.

The good news is that LoRa has been reverse-engineered and implemented as a GNU Radio module: 

* [Talk from GRCon16](https://www.youtube.com/watch?v=-YNMRZC6v1s)
* [Slides from GRCon talk](https://drive.google.com/file/d/0B6ccrJyAZaq3VmItaThiVEtBeVU/view)
* [Talk from 33c3](https://media.ccc.de/v/33c3-7945-decoding_the_lora_phy)
* [Technical writeup in PoC||GTFO](https://www.alchemistowl.org/pocorgtfo/pocorgtfo14.pdf)
* [GNU Radio module mentioned in GRCon talk](https://github.com/BastilleResearch/gr-lora)
* [Different LoRa GNU Radio module](https://github.com/rpp0/gr-lora) (based one the other one but this one is actually maintained)

The other good news is that transmit-capable SDR is expensive mostly because all of the existing SDR systems are extremely precise high-bandwidth systems capable of transmitting on 2+ GHz. We should be able to make a cheap send/receive SDR for low-bandwidth sub-Ghz operation (though it might be somewhat challenging to keep the power consumption low enough) but it's going to be a bunch more work than using an existing off-the-shelf LoRa chip. 
