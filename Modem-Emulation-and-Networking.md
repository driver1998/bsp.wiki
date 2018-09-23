
You'll need the following stuff.
- a Linux system with Internet connection
- tcpser for modem emulation, you can use my fork of it (Support up to 921600bps)
- pppd PPP daemon
- telnetd and xinetd for Telnet services
- an USB to TTL adapter
- Raspberry Pi running WoA

MiniUART is now useable on WoA, you can get the drivers (pi_miniuart.sys) in this repo.

**Test the connection between RPi and your Linux box first!**
You can use tools like putty on each end. (ARM64 putty build is available on XDA)

The following instructions is based on [the PiModem Project](http://podsix.org/articles/pimodem/).
