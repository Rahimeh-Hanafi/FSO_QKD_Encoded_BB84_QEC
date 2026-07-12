This repository presents a simulation of an FSO-based Quantum Key Distribution system using Encoded BB84. The optical channel is modeled as (y = hx + n), where the FSO channel gain includes atmospheric attenuation, geometric loss, log-normal turbulence, transmitter/receiver gains, and receiver noise.

The project compares multiple quantum error correction strategies, including No QEC, Shor ([[9,1,3]]), CSS-Steane ([[7,1,3]]), and a Quantum LDPC-like logical error model. After receiver’s measurement, several classical error correction methods are also applied, including No EC, Hamming, CASCADE-like, and LDPC-like reconciliation.

The main evaluation metrics are QBER, BER, Fidelity, and Trace Distance.