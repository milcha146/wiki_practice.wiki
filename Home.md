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
* [Functional Description] (#functional-description)
 * [Loop-back Through Linux] (#loop-back-through-linux)
 * [Network Stream] (#network-stream)
 * [Threads, Filters, Volume Control and Mixer] (#Threads-Filters-Volume-Control-and-Mixer)
* [IP Blocks] (#ip-blocks)
 * [Audio to AXI Interface] (#audio-to-axi-interface)
 * [AXI to Audio Interface] (#axi-to-audio-interface)
 * [Filter IIR] (#filter-iir)
 * [Volume Pregain] (#volume-pregain)
 * [Mixer] (#mixer)
 * [Audio Interface IP] (#Audio-Interface-IP)
* [Software Drivers] (#software-drivers)
 * [Loop-back driver] (#loop-back-driver)
 * [UDP Receiver] (#udp-receiver)
 * [POSIX Message Queues] (#posix-message-queues)
 * [Threaded driver] (#threaded-driver)
* [Application Functionality Usage] (#application-functionality-usage)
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
As we already mentioned that In this project we used several IP blocks to achieve the complete functionality. most of the IP blocks are preexisted and we created two IP blocks to created access interface to Linux.

###Audio to AXI Interface
This IP block was created to read the audio IP data from AXI registers through linux(or bare metal). The audio IP line_in_l and line_in_r was connect to the axi registers on this IP. The read on the AXI registers will fetch the audio data from the audio IP.

### AXI to Audio Interface
This Ip block was created to write the audio data to the audio IP from AXI registers through Linux(or bare metal). The audio IP head_phone_l head_phone_r signals are connected to the AXI registers. The write call on the AXI registers will write the audio data into audio IP block.

### Filter IIR
The filter IP is filter the audio stream according to the given filter parameters and the coefficients. This IP has 20 AXI slave registers in total. registers 0 to 14 holds the coefficient data, register 15[0] is responsible for reset and register 16[0] is for start and stop filter process. Registers 17[0], 18[0] and 19[0] are for controlling type of the filter. based on the bit set of these three registers the filter will choose the filter type as band pass, high pass or low pass.

### Volume Pregain
The volume controller IP is used to increase the gain of the audio sample. This IP has 4 register AXI interface to control the gain. we are using first two registers to control the gain of the left and right channels respectively.

### Mixer
Apart from this audio interface ip block, we have mixer IP block to mix the two streams of left and right channel data into single left and right channel data. This IP has four inputs and two outputs. This IP reads left and right channels of audio data from two different streams and mix those streams into single stream of left and right channels.

### Audio Interface IP
Audio interface IP block is interfacing the ADAU 1761 Audio Codec. This IP has several I/O ports including line_in_l/r, head_phone_l/r, new_sample. line_in_l/r ports are input ports to the audio codec and head_phone_l/r ports are output ports from the audio codec. new sample is the interrupt trigger line for the new audio sample. 

---

## Software Drivers
All the Ip blocks are controlled by single generic UIO drivers. volume control IP has a limitation that it doesn't have the interrupt line which is needed for the UIO driver. so we added a dummy interrupt number in device tree to make it work. It doesn't effect the other system functionality. 

### Loop-back driver
Loop-back driver is responsible to read the line_in audio data and write it back to the head_phone out. This loop-back driver works with out mixer as we are using single stream here.

### UDP Receiver
UDP receiver is simple UDP client program to read the audio data from UDP broadcast server. It continuously reads the UDP stream(mono) and write back the stream to audio IP's head phone out through AXI interface.  

### POSIX Message Queues
As the audio data coming from the UDP stream is fast enough to miss the packets while writing the data to the AXI registers. we used 256 * 4 bytes length POSIX FIFO. So the UDP client always writes the UDP packets into FIFO on the other side we are reading the data from the FIFO and write it back to the Audio IP's head_phone out.

### Threaded driver
Later we added mixer, filter and volume control IP blocks. here we need to read two streams in parallel and write those two streams to the mixer IP. Here we need two threads to read data from two streams. we used POSIX Pthreads two two LWPs(Light weight process or threads). these two threads are in the same process context. so no need of explicit resource sharing. Two threads will run in parallel to process the audio streams.


## Application Functionality Usage
The following step are needed to run the application:
* Prepare the SD card with the necessary files.
* Boot the board and connect the serial console.
* Mount 
The main application have 4 threads running in parallel. One thread is for loop back, two threads are for network stream reader and writer and fourth thread is for user interface control. when the application starts it shows simple ui of status of the filter types and the volume gain value of both streams and both channels. the user can control the app using the specific commands. for example if you want to control the volume of left channel of loop back the  the command is as follows
```
vll <gain value>
```
For detailed command list, just type help in the console. It will show the list of commands and the description

---
## Conclusion
This Project gives us deep knowledge of SOC blocks and the custom IPs with device tree bindings and the AXI bus architectures. Initially we faced troubles with Vivado. Later we started using the lab's vivado which is working properly. We also noticed that it is better to have automated build system instead of compiling every module individually. UIO drivers are used mostly to test the gadget drivers and it is not the best choice for platform drivers. For example in loop-back driver we are reading the data from user space and writing the data again from user space. This mechanism adds system call overhead to the driver. If we write kernel level platform driver we can simple loop back from kernel level register mappings with out system call overhead.

---

## References
* Lab Tutorials and additional meterials
* [http://www.fpgadeveloper.com/2014/08/creating-a-custom-ip-block-in-vivado.html](http://www.fpgadeveloper.com/2014/08/creating-a-custom-ip-block-in-vivado.html)
* [http://zedboard.org/content/creating-custom-peripheral](http://zedboard.org/content/creating-custom-peripheral)
* [http://architechboards.org/trainings/training-courses](http://architechboards.org/trainings/training-courses)
* [https://lwn.net/Kernel/](https://lwn.net/Kernel/)
* [https://www.kernel.org/doc/htmldocs/uio-howto/](https://www.kernel.org/doc/htmldocs/uio-howto/)
* [https://lwn.net/Articles/232575/](https://lwn.net/Articles/232575/)

***
