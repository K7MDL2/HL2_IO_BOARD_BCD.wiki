Thetis configuration for HL2 using Thetis v2.10.3.13 HL2 beta 1

This is how I setup Thetis for use with my transverters.  This setup is compatible with my firwmare which switches to Alt-RX for split IF on VHF transverter bands. (6M -1296 today).  The IO board buffers PTT and has 4 IO lines that match the Elecraft K3 BCD band patterns.

________________________________________________________________ 

Make sure you are running the Thetis for HL2 version. 

<img width="575" height="40" alt="image" src="https://github.com/user-attachments/assets/9bbe71c2-8c76-462d-ac4b-cc0295239c89" />

The Rx ANT can be used to switch between Alt RX and main ANT.

<img width="216" height="104" alt="image" src="https://github.com/user-attachments/assets/00f1f2e9-a102-48db-8dec-65d275450c88" />

In the latest beta the first page is reworked.   The HL2 IO board box is in the lower left corner now.  Radio Model set to HERMES LITE.

<img width="498" height="355" alt="image" src="https://github.com/user-attachments/assets/790958e3-b1e7-4847-a17f-940ba84b700e" />

On OC control tab set the N2ADR button to populate the filters correctly

<img width="468" height="343" alt="image" src="https://github.com/user-attachments/assets/c317cc08-921c-4cdc-bdd4-e7809b27eb36" />

On the VHF tab set your Bit 6 and 7 pins 
 
<img width="473" height="341" alt="image" src="https://github.com/user-attachments/assets/2a88283e-3b6d-48ef-9254-4d07ef00f9e1" />

Adjust power per band to your needs on the PA Setting Tab. 
 
<img width="473" height="346" alt="image" src="https://github.com/user-attachments/assets/d4b34904-65ca-4b93-a018-420cfc627245" />

In General->Options->Options1 tab there are HL2 settings. One is the Auto Att RX1 behavior in lower Right.  Upper right I customize my title bar since I run multiple HL2s, sometimes at the same time.
 
<img width="477" height="348" alt="image" src="https://github.com/user-attachments/assets/94f5e6ad-5bce-42de-888f-0c9fccf66f73" />

General->Ant/Filters is where you can tailor your Alt RX behavior.  

<img width="478" height="348" alt="image" src="https://github.com/user-attachments/assets/e30348f7-95d7-47a3-9bc0-f7b402826862" />

Here I enabled RX1 for 10M band it switched to the Alt RX input on receive.
 
<img width="198" height="109" alt="image" src="https://github.com/user-attachments/assets/ad0f14a1-f829-4f15-bc67-54de8ff5d0cf" />

Here I used the main screen RX Ant/Tx ANT button to switch back to the “Tx Ant” on 10M band, you can see there are now signals.  My antenna is on the ANT input for 10M, nothing is on Alt RX right now.   In “RX Ant” I will see nothing on screen since there is no antenna now.
 
<img width="268" height="216" alt="image" src="https://github.com/user-attachments/assets/3208800b-f0ff-4853-afa8-7c13f168e677" />

In the XVTR page (from main screen menu line) I set up my transverters as below.  Alt RX is selected.  If this is not set the relays will fight it out. :-)
 
<img width="513" height="276" alt="image" src="https://github.com/user-attachments/assets/46ca554b-a3cd-455e-9017-81847cdd2da9" />

Now on a VHF Xvtr band, the RX Ant button is disabled.
 
<img width="203" height="64" alt="image" src="https://github.com/user-attachments/assets/f3d86dc5-a372-42b6-92d2-6ceace707009" />

HL2 Options tab.  I have external 10Mhz reference enabled using my shack 10Mhz distribution source. Be careful to not overdrive the HL2 clock input.  When you power Thetis on, you should see some the green “LED”s on to match your band.  Here is for 10M.

<img width="477" height="347" alt="image" src="https://github.com/user-attachments/assets/ad8c8645-b4e0-45d8-9759-2c06fcff2a24" />

When I switch to the 144Mhz Xvtr band, the IO pins kick in.   It is updated when I clicked the on control.  I found it may not be reading the pin states very well.

<img width="173" height="100" alt="image" src="https://github.com/user-attachments/assets/d45f292c-1820-4c3d-809a-9c5e2e7148b0" />

I use the N2ADR IO Board control app which runs separate of the SDR apps.  The HL2 has 2 IP ports if can take control from.  Here I set Register 11 which controls the Alt Rx relay.  On HF bands it is 0, using the main antenna port.
 
<img width="328" height="168" alt="image" src="https://github.com/user-attachments/assets/36a36b3d-47fe-4ec4-a27d-010298e76253" />

When I switch to 144MHz band, Alt RX is set and you see 0x02 for register 11.  The Output pin pattern matches that of Thetis above.

<img width="327" height="167" alt="image" src="https://github.com/user-attachments/assets/b1305913-e7cf-4207-8851-42dd86dc70bf" />

I switch to 222Mhz band and output pins changed.
 
<img width="333" height="171" alt="image" src="https://github.com/user-attachments/assets/cde16407-6d39-4870-93da-06c2c591fa14" />

Then for 432Mhz and so on.
 
<img width="335" height="171" alt="image" src="https://github.com/user-attachments/assets/aa8359d3-91cd-477e-a4e8-bdf073d66ec9" />

You can see the pin pattern for each band as you like in the main.c file and recompile.  In my code I am only looking for 6M and higher, I ignore HF since I am using this to control transverters.

Hope this helps.

Mike, K7MDL
