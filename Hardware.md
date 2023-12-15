[in action](https://github.com/aavogt/thread_die_turner/assets/93006/d146b990-b51f-4bb3-a517-963df12518c0)

A gear motor turns a thread die. When I push the threaded stud lightly against the die, it rotates slowly. This allows the threads to engage. Then I push harder, which brings the motor up to full speed and it reverses after a fixed time specified in `main/main.c`.

# Materials

  - LuatOS esp32c3
  - HX711 and 5kg load cell
  - XL4015 buck converter board adjusted to 5V -- YP8/AMS1117 fails closed at 24V while the 78M05 on the L298N board works with 24V for a time but eventually fails
    - 2 pole dip switch or some other way to disconnect the dev board if you use USB power
  - L298N board
  - 32GP31ZY 24V 1544RPM gear motor; 5840-31ZY has more torque but the bearing is looser
  - 24V >2A power supply
    - matching DC Female connector
  - M10 thread die and a 3D printed [die holder](http://aavogt.github.io/die_holder/)
  - inductive proximity sensor (NPN NO)
  - EC11 relative encoder

Start with a LuatOS esp32c3 dev board. Connect the HX711 SCK and DT to GPIO10 and 6 respectively. Connect GPIO 0 and 19 through optocouplers to the IN1 and IN2 of the L298N board. The dev board can be powered from the DC if the DIP switches are ON.




