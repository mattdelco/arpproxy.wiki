This page spells out the steps to set up remote Wake-on-LAN (WOL) for a Synology NAS.  It's note quite step-by-step, but reasonably close.

1) Configure your Synology NAS to use a static IP address and enable Wake-on-LAN.
   - For the static IP you can configure this on the NAS itself, or configure your
     router to assign a specific IP address to the Synology NAS. In the Deco app
     (on your phone) this is under "More" (in the bottom-right corner), then "Address
     Reservation". You can click on the plus sign (+) in the top-right corner, the
     "Select from Client", then select the Synology NAS.  Make a note of the IP
     address (e.g., "192.168.100.10") and the MAC address (e.g., "AA-BB-CC-DD-EE-FF")
     because you'll need this information for later steps.
   - To enable Wake-on-LAN you'll configure this on the Synology NAS itself via its
     web interface.  If you've enabled this properly then the (typically green) light
     on the NIC (i.e., lights near where the Ethernet cable is plugged into the NAS)
     will still be on (and occasionally blink) after the NAS is turned off.
2) Set up port forwarding on your router.
   - For the Deco app this again under "More", "NAT Forwarding", then "Port Forwarding".
     Click on the "+" in the top-right. For "Service Type" specify "Custom", and specify
     whatever you want for "Service Name" (e.g., the name of the NAS, or "WoL"). For
     "Internal IP" the most straightforward option is "Use Client IP Address" and then
     under "IP Address" select the NAS (this fits in better with using the router to
     assign a fixed IP address, as described in step #1).  Otherwise, you can specify
     "Use Custom IP Address" and enter the IP address and MAC address that you made a
     note of in step #1. For "Internal Port" you can specify any number, but it's slightly
     more secure to use a port the Synology doesn't listen on. Examples would be a high
     number, or just pick 9.  For "External Port" you should pick something at random,
     probably a high number in the 1-65535 range.  Make a note of what you picked for the
     "External Port" because you'll need this later.
   - If you've already set up a Port Forwarding rule for your NAS (e.g., for Plex) then
     you could modify the existing rule from "TCP" to "TCP & UDP".
3) Set up Dynamic DNS.  You can use the Synology for this but it's probably better to have
   your router handle it (the Synology can't update the IP address when it's off). In the Deco
   app this is under "More", "Advanced", then DDNS. The straightforward case is to use "TP-Link"
   as the provider, then specify some kind of unique name (e.g., "wol-for-lastname-947.tplinkdns.com").
   Keep a note of this name as you'll need it later.
4) Set up a Raspberry Pi.  I'll be short on details on this one, but you'll need to set
   up the Raspberry Pi to allow ssh (i.e., remote access) and should have a C compiler
   installed.
5) SSH to the Raspberry Pi and install ARPproxy.  The basic steps after SSHing in to the
   Rasberry Pi.
   - Create a new directory for the source code (e.g., "`mkdir arpproxy`").
   - Download the source code for ARPproxy (e.g., "`wget https://github.com/mattdelco/arpproxy/archive/refs/tags/1.0.tar.gz`").
   - Extract the source code for ARPproxy (e.g., "`tar -xzvf 1.0.tar.gz`").
   - Change to the directory where the source code was extracted (e.g., "`cd arpproxy-1.0`")
   - Modify the file "`arpproxy.c`" with the IP address of your Synology NAS. You can use whatever text
     editor you're familiar with. If you're not familiar with emacs or vi then I suggest running
     "`pico arpproxy.c`", scroll down to the section that has
       
       > `// List of machines to proxy ARP`<br>
       > `// NOTE: MODIFY THE FOLLOWING TO MATCH THE IP ADDRESS OF`<br>
       > `// YOUR SYNOLOGY NAS.`<br>
       > `IpTarget targets[] = {`<br>
       > `  {{192, 168, 100, 10} /* 192.168.100.10 */},`<br>
       > `};`<br>

     and modify the line "`{{192, 168, 100, 5} /* 192.168.100.5 */},`"
     to match the IP address of your NAS.  You can add more lines like this if you want to be
     able to wake multiple devices.  If using pico you'd then press Ctrl-X to exit (and save the changes).
   - Compile ARPproxy, (e.g., "`make arpproxy`").  Ideally all that will be displayed is
     "`gcc -O2 -ggdb -Werror -Wall arpproxy.c recvstate.c parsenl.c -o arpproxy`".  If other errors appear then
     it's either because you need to install gcc, or because a typo was introduced when arpproxy.c was modified.
   - Install ARPproxy (e.g., "`make install`").  To verify whether things are working you can run "`tail -F /tmp/arpproxy.txt`" and should
     see something like:

       > `Starting at time 1753381482`<br>
       > `Using interface: wlan0 (time is 1753381482)`<br>
       > `Updated router from 0.0.0.0 to 192.168.100.1 at 1753381482`<br>

     You can press Ctrl-C to exit but I'd suggest waiting so you can see monitor what's logged when you try a test wake in the later steps.
6) Set up an app for sending a WoL packet.  An example for an iPhone is "Mocha WOL". For this you'd tap on "Add another server", then "New...".
   - For "IP Address" use the name set up in step #3 (e.g., "XXX.tplinkdns.com").
   - For "MAC Address" you'll specify the MAC you recorded in step #1 (e.g., "AA-BB-CC-DD-EE-FF").
   - For "WOL Port" you'll use the "External Port" set in step #2.
   - Don't set "WOL Broadcast" or "WOL send ping".
7) Send a test wake.  To make the test worthwhile you'll need to be on a different network (e.g., temporarily turn off wifi on your phone
   so it uses the cellular network. For the "Mocha WOL" you'd go back to the first menu and choose "Wake Up", then the entry you created in 
   step #6, then tap the "Wake Up" text at the bottom.  Ideally you only need to tap once but two or three attempts might be needed.  You
   should see some kind of information logged in /tmp/arpproxy.txt on the Raspberry Pi, e.g.:

       Request for 192.168.100.10 only seen 1 time(s) in 10 seconds so far (time is 1753641264)
       Request for 192.168.100.10 only seen 2 time(s) in 10 seconds so far (time is 1753641265)
       Request for 192.168.100.10 seen 3 time(s) in 10 seconds so sending reply (time is 1753641266)
       Successfully sent arp reply for 192.168.100.10 to 192.168.100.1 at 1753641266

To uninstall ARPproxy you can follow most of the steps for install and then run "make uninstall".