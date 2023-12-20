[in action](https://github.com/aavogt/thread_die_turner/assets/93006/d146b990-b51f-4bb3-a517-963df12518c0)

A gear motor turns a thread die. When I push the threaded stud lightly against the die, it rotates slowly. This allows the threads to engage. Then I push harder, which brings the motor up to full speed and it reverses after a fixed time specified in `main/main.c`.


![image](https://github.com/aavogt/thread_die_turner/assets/93006/cd32f88c-bf4c-49c6-881e-b3c90d99291b)
 
# BOM

  - LuatOS esp32c3
  - HX711 and 20kg load cell. 5kg works, but `bands.dead` in `main.c` should be increased.
  - XL4015 buck converter board adjusted to 5V -- YP8/AMS1117 fails closed at 24V while the 78M05 on the L298N board works with 24V for a time but eventually fails. LM805 would be cheaper.
    - 2 pole dip switch or some other way to disconnect the dev board if you use USB power 
  - L298N board
  - 32GP31ZY 24V 1544RPM gear motor
  - 24V 5A power supply
    - matching DC Female connector
  - M10 thread die and a 3D printed [die holder](http://aavogt.github.io/die_holder/) or [a die holder in a gearbox](http://aavogt.github.io/gear)
  - inductive proximity sensor (NPN NO up to 24V, M8)
  - EC11 relative encoder
  - 10k, 68k, 240k resistors
  - PC817


