In Linux, a virtual MIDI port has to be created with:

`sudo modprobe snd_virmidi`

Godot should automatically listen to these ports, which can be connected with `aconnect [othersoftoutnumber:port] [virtualmidiinnumber:port]` (e.g. aconnect 129:7 24:0) or any JACK/ALSA connection GUI (like [raysession](https://github.com/Houston4444/RaySession))