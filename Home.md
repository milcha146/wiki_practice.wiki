***
# **Audio Mixer**
***

## Team:
- Alfred Hiie
- Sergey Spivakov
- Harsha Chaitanya Manam

***

## Table of contents:
* [Introduction] (#introduction)
* [Functional Description] (#functional description)
 * [Loop-back Through Linux] (#loop-back through linux)
 * [Network Stream] (#network stream)
 * [Threads, Filters, Volume Control and Mixer] (#Threads, Filters, Volume Control and Mixer)
* [IP Blocks] (#ip blocks)
 * [Audio to AXI Interface] (#audio to axi interface)
 * [AXI to Audio Interface] (#axi to audio interface)
 * [Filter IIR] (#filter iir)
 * [Volume Pregain] (#volume pregain)
 * [Mixer] (#mixer)
* [Software Drivers] (#software drivers)
 * [Loop-back driver] (#loop-back driver)
 * [UDP Receiver] (#udp receiver)
 * [POSIX Message Queues] (#posix message queues)
 * [Threaded driver] (#threaded driver)
* [Conclusion] (#conclusion)
* [References] (#references)

---

## Introduction
This project aims to create an Audio Mixer device by using Xilinx Zynq platform. The main functionality of this project is to mix two different streams in to single stream with user controllable filters and volume gain. In this project we are controlling the ADAU 1761 Audio codec with the help of provided custom audio interface IP. We use separate IPs for filter control and the volume gain. We Created software drivers to control the filter and volume gain IPs as well as the audio streams.

---

## Functional Description
This project consists Two streams of audio input. One is loop-back and another is from UDP receiver. Software drivers are mad to receive data from both streams and write back to audio IP through AXI interface. to achieve this we need threaded model to receive data from both streams in parallel. On the hardware side we need a mixer to mix the two streams into single stream with left and right channels. additionally we have filter IP and volume control IP to control the volume and filter type of the audio streams.
### Loop-back Through Linux
Initially we created simple single stream loop-back driver. we copy the audio input from line_in_l and line_in_r from audio IP through Audio_to_AXI interface and write it back to audio IP head_phone_l and head_phone_r through AXI_to_Audo Interface. Here we didn't use any filters and volume control IPs. 

### Network Stream
Next we modified the loop-back driver to read the audio data from UDP broadcast stream and write it back to the Audio IP head_phone_l and head_phone_r channels. here the network stream is giving single channel data(mono), we need to write the same channel to both left and write channels of head_phone.

### Threads, Filters, Volume Control and Mixer
Finally we created two threads. two read audio data from both audio line_in and UDP broadcast stream and to write back to audio head_phone. here we placed mixer IP to mix the audio data from two streams into single stream of left and write channels. mixer IP send the mixed stream to the audio IP's head_phone out. We added two filter control and two volume control IP blocks two both streams(one for each stream). We created one more thread to control the filter and volume control IP blocks through AXI interface.

---

## IP Blocks

###Audio to AXI Interface
* Audio Interface IP blocks:
  Audio interface IP block is interfacing the ADAU 1761 Audio Codec. This IP has several I/O ports including line_in_l/r, head_phone_l/r, new_sample. line_in_l/r ports are input ports to the audio codec and head_phone_l/r ports are output ports from the audio codec. new sample is the interrupt trigger line for the new audio sample. 
* Mixer IP
Apart from this audio interface ip block, we have mixer IP block to mix the two streams of left and right channel data into single left and right channel data. This IP has four inputs and two outputs. This IP reads left and right channels of audio data from two different streams and mix those streams into single stream of left and right channels. We also have filter and volume control IPs 
* AXI interface to give access to Linux

---

## Software Drivers
This is Software Drivers

---

## Conclusion
This is conclusion

---

## References
This is references
***
