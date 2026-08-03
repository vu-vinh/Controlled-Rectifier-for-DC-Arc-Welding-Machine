# Controlled-Rectifier-for-DC-Arc-Welding-Machine
This is my midterm project in Power Electronics course (EE3410)
# About
Arc welding is a general term for welding methods that use an electric arc as the heat source. Arc welding has a higher and more concentrated heat energy than gas welding methods. In gas welding, heat is distributed over a wide surface, causing the workpiece to heat and deform. The concentrated heat source is a characteristic of arc welding methods. Due to this concentration, the weld pool is deeper, meaning the weld has deeper penetration, making it suitable for welding thick workpieces. Arc welding methods are studied based on common characteristics such as: heat source, filler metal, and shielding process. The heat source is still an electric arc, but if the electrode is a metal that also acts as the filler metal, it is called a metal arc. If the electrode is non-consumable (e.g., carbon, tungsten), it is called a carbon or tungsten arc, respectively. The shielding process can be performed using flux, also known as a fluxing agent, or with inert gases (argon, helium) or activated gases (CO2, or a mixture of Ar, CO2, and O2). Common arc welding groups include coated electrode arc welding (SMAW), metal arc welding in a protective gas environment (GMAW), tungsten arc welding in an inert gas environment (GTAW), submerged arc welding (SAW), flux-cored wire arc welding (FCAW), and plasma arc welding (PAW).

The welding power source must ensure a stable arc current in both ignition and arc mode. The arc can be generated under low voltage, around 45 to 100 V. The voltage across the arc is much lower, around 18 V for short arcs to 36 V for long arcs. Welding power sources can be generated from the following devices:
- Welding transformers, AC output.

- Semiconductor transformers and rectifiers, DC output.

- DC or AC generators.

- High-frequency semiconductor converters, output can be AC ​​or DC or both.
  
Regardless of the type, the welding power source will always have one of two characteristics:
- Constant current source, or source with a sloped characteristic;

- Constant voltage source, or source with a flat characteristic.

  <img width="398" height="122" alt="image" src="https://github.com/user-attachments/assets/c5a58753-4bef-4ef8-830c-697d2458d580" />
  
  transformation structure diagram

# Structure of Circuit
<img width="1486" height="608" alt="image" src="https://github.com/user-attachments/assets/fb0bc9c7-78d4-4135-824b-b17cc4a608e2" />

List of block:
- Three-Phase source
- V-I measurement
- Three-Phase Transformer (Two Windings)
- Universal Bridge
- Current Measurement
- Voltage Measurement
- Low-Pass Filter (Discrete or Continuous)
- PLL(3ph)
- Pulse Generator (Thyristor, 6-Pulse)


