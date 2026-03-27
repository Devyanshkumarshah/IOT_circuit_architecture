# iot_architecture

This project mainly contains Sensor Node and Gateway(allows the node's data to enter Network through Wi-fi)

**Sensor Node**
  Functio - to read data through sensor(temp, IMU) and pass the data to desired Gateway, when it gets **Emergency data** it provides a burst of power.
  Architecture - The sensor node includes: Microsupercapacitor Bank(MSB) and a Reconfigurable Charge Pump Circuit(RCPC) Controlled by (HPMU)
  Before a critical data transmission, the RCPC quickly charges the MSB to deliver a short, high-energy burst to the radio transceiver.
  this reduces transmission retries and total energy per bit.
  (Through this repo i will show the circuit diagram of HPMU through LT spice and the graph obtained)

**Network Gateway Apparatus**
  The gateway integrates a High-Priority Triage Engine(HPTE) implemented on an FPGA
  The HPTE is placed before the CPU, directly after signal demodulation, to process at hardware speed
  it classifies incomming packets based on priority tags and routes them through either
    High priority Bus for urgent data, or
    a Standard Bus for urgent traffic.
