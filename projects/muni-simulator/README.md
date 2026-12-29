# Muni Train Simulator (Terminal)

A C++ terminal simulation of a small train line inspired by SF Muni Metro.
Trains move through track blocks, and each block has a signal (red / yellow / green).
A train can't enter a block that is already occupied.

Later this logic will run on an ESP32 with LEDs as signals and sensors detecting a real model train.

## Plan
- [ ] Print a line of blocks in the terminal
- [ ] Move one train forward each "tick"
- [ ] Add signals that change based on where the train is
- [ ] Add a second train that has to wait
- [ ] Add stations where trains stop for a few ticks

## Notes
<!-- Write down decisions and problems as you go -->
