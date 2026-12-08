---
title: Component Selection
---

### Component Summary Table
![Summary Table](ComponentTable.png)


### Sensor
**Light Sensor**

1. PDV-P8103 through hole photoresistor

    ![](PDV-P8103.png)

    * $0.72/each
    * [PDV-P8103](https://www.digikey.com/en/products/detail/advanced-photonix/PDV-P8103/480610?s=N4IgTCBcDaIAoBEBqBaOAOAjABgMwgF0BfIA)

    | Pros                                      | Cons                                                             |
    | ----------------------------------------- | ---------------------------------------------------------------- |
    | Low unit cost                               | Moderate resistance range may provide less sensitivity in very dim conditions |
    | Documented rise and fall times for ease of calibration                      | Its sensitivity only lists typical, making it hard to estimate variance (min and max)                                        |
    | Resistance range of 16–33 kΩ at 10 lux is suitable for a voltage-divider circuit | Slow response makes it unsuitable for tracking rapid light changes |

1. BPW34S-ND through hole photodiode

    ![](BPW34S.png)


    * $2.11/each
    * [BPW34S](https://www.digikey.com/en/products/detail/vishay-semiconductor-opto-division/BPW34S/4071244)

    | Pros                                      | Cons                                                             |
    | ----------------------------------------- | ---------------------------------------------------------------- |
    | Fast response makes it suitable for detecting rapid changes in light                               | Its output is current, requiring a resistor or transimpedance amplifier to produce a useful analog voltage |
    | Wide viewing angle helps capture light from different directions                      | Near-infrared response means its output won't directly give plant-usable data without suitable filtering and calibration                                        |
    | Detects visible light as well as near-infrared radiation, making it versatile for optical sensing | Can be especially sensitive to placement |

1. QSD123 through hole phototransistor

    ![](QSD123.png)

    * $0.78/each
    * [QSD123](https://www.digikey.com/en/products/detail/onsemi/QSD123/187443)

    | Pros                                      | Cons                                                             |
    | ----------------------------------------- | ---------------------------------------------------------------- |
    | Transistor action amplifies the light-generated signal                              | It is optimized for near-infrared light, not the visible spectrum used to assess typical plant lighting |
    | Its typical rise and fall times are around 7 μs, much faster than an LDR                      | Doesn’t require amplifying circuit as per requirements                                        |
    | Its narrow reception angle can help measure light from a specific direction | Its output depends on the infrared spectrum, geometry, and circuit design so must be designed especially carefully |

**Choice:** PDV-P8103 through hole photoresistor

**Rationale:** The PDV-P8103 is the best choice for our plant monitor because it is inexpensive, has a practical resistance range, and has documented response-time specifications. These characteristics allow us to detect changes in light intensity and compare the readings with thresholds based on the plant’s lighting requirements. Additionally, its variable resistance can be easily converted into an analog voltage using a simple voltage divider, allowing the sensor to interface directly with a microcontroller’s analog input. It is also the simplest to implement while following course guidelines. 

## Amplification
**Op Amp**

1. TLV272IP through hole Op Amp

    ![](TLV272IP.png)

    * $1.56/each
    * [TLV272IP](https://www.digikey.com/en/products/detail/texas-instruments/TLV272IP/454247)

    | Pros                                      | Cons                                                             |
    | ----------------------------------------- | ---------------------------------------------------------------- |
    | High 3 MHz bandwidth                               | Higher power consumption than MCP6004 |
    | Wide 2.7–16 V supply range                      | Input is not rail-to-rail                                        |
    | Multiple channels in one IC | Less channels than MCP6004-I/P |

1. MCP6004-I/P through hole Op Amp

    ![](MCP6004-IP.png)

    * $0.60/each
    * [MCP6004-I/P](https://www.digikey.com/en/products/detail/microchip-technology/MCP6004-I-P/523060)

    | Pros                                      | Cons                                                             |
    | ----------------------------------------- | ---------------------------------------------------------------- |
    | Four channels in one IC                               | Lower bandwidth (1 MHz) than TLV272IP and TL974IN |
    | Low power consumption (100 µA/channel)                      | Limited to a 6 V maximum supply                                  |
    | Rail-to-rail input and output; operates from 1.8–6 V | Slower slew rate (0.6 V/µs) than the other two |

1. TL974IN through hole Op Amp

    ![](TL974IN.png)

    * $1.66/each
    * [TL974IN](https://www.digikey.com/en/products/detail/texas-instruments/TL974IN/1675406)

    | Pros                                      | Cons                                                             |
    | ----------------------------------------- | ---------------------------------------------------------------- |
    | Highest bandwidth (12 MHz)                               | Higher power consumption (2 mA/channel) |
    | Four channels in one IC                      | Input is not rail-to-rail                                  |
    | Low noise and rail-to-rail output | Maximum supply is 12 V, lower than the TLV272IP's 16 V |

**Choice:** MCP6004-I/P through hole Op Amp

**Rationale:** The MCP6004-I/P is the best choice because it provides four operational amplifiers in one package while consuming relatively little power. This is particularly important for our design because it allows us to amplify multiple sensor signals without needing several separate ICs. Its rail-to-rail input and output and compatibility with common 3.3 V and 5 V supplies also make it easier to interface with our embedded system. While it has a lower bandwidth than the TLV272IP and TL974IN, its 1 MHz bandwidth should be sufficient for our low-frequency sensor signals. Additionally, while all three options are compelling, the MCP6004-I/P is the cheapest and therefore more budget-friendly.

## Power Regulation
**Voltage Regulators**

1. NJM7805FA through hole Linear Voltage Regulator

    ![](NJM7805FA.png)

    * $1.85/each
    * [NJM7805FA](https://www.digikey.com/en/products/detail/nisshinbo-micro-devices-inc/NJM7805FA/805763)

    | Pros                                      | Cons                                                             |
    | ----------------------------------------- | ---------------------------------------------------------------- |
    | Fully insulated TO-220F package for electrical isolation                               | Maximum operating temperature is 85°C |
    | Specified ripple rejection of 78 dB at 120 Hz allows for better stability                      | Insulated package interferes with heatsink capabilities                                        |
    | Over Temperature, Short Circuit protection | More expensive than L7805ABV-DG |

1. L7805ABV-DG through hole Linear Voltage Regulator

    ![](L7805ABV-DG.png)

    * $1.53/each
    * [L7805ABV-DG](https://www.digikey.com/en/products/detail/stmicroelectronics/L7805ABV-DG/3945936)

    | Pros                                      | Cons                                                             |
    | ----------------------------------------- | ---------------------------------------------------------------- |
    | Low cost compared with the MIC29151                             | Requires approximately 7 V or more input to maintain 5 V output under typical full-load conditions |
    | Supports input voltages up to 35 V                      | Greater voltage drop creates more heat when the input voltage is much higher than 5 V                                  |
    | Built-in thermal shutdown, current limiting, and safe-operating-area protection | No enable pin for controlling the regulator through logic |

1. MIC29151-5.0WT through hole Linear Voltage Regulator

    ![](MIC29151-5.0WT.png)

    * $4.96/each
    * [MIC29151-5.0WT](https://www.digikey.com/en/products/detail/microchip-technology/MIC29151-5-0WT/771578)

    | Pros                                      | Cons                                                             |
    | ----------------------------------------- | ---------------------------------------------------------------- |
    | Low dropout voltage (600 mV maximum at 1.5 A) allows operation with an input closer to 5 V                               | More expensive than traditional 7805 regulators |
    | Built-in reverse-polarity, overcurrent, and overtemperature protection improve circuit safety                      | Five-pin package requires more connections than a standard three-pin regulator                                  |
    | Enable pin allows the microcontroller or other logic to turn the regulator on and off | Maximum input voltage is 26 V, lower than the 35 V rating of the other two options |

**Choice:** L7805ABV-DG through hole Linear Voltage Regulator

**Rationale:** The L7805ABV-DG is the best choice because it provides a reliable 5 V output at a low cost and includes built-in thermal shutdown and current limiting. This is particularly important for our plant monitor because it needs a stable power supply for the microcontroller and sensor circuits without adding unnecessary cost or complexity. Although the NJM7805FA offers similar protection features, it is more expensive and does not provide a significant advantage for our design. The MIC29151-5.0WT has a lower dropout voltage and an enable pin, but these features are not essential if our wall adapter provides sufficient input voltage. Therefore, it offers the best balance of cost, simplicity, and performance for our project.

## Power
**Power Sources**

1. YS39-2402500-D1J AC to DC Wall Adapter

    ![](NGE30U12-P1J.png)

    * $15.20/each
    * [NGE30U12-P1J](https://www.jameco.com/z/NGE30U12-P1J-MEAN-WELL-Wall-Mount-Green-Adapter-12VDC-2-50A-30W-2-1mm-Plug-with-Foldable-NEMA-1-15P_2403287.html)

    | Pros                                      | Cons                                                             |
    | ----------------------------------------- | ---------------------------------------------------------------- |
    | Provides stable, regulated power for continuous monitoring                               | Requires a nearby AC outlet and limits portability |
    | Can supply up to 30 W          | Costs more initially than the battery holder                                        |
    | Includes overload, overvoltage, and short-circuit protection | Its 12 V output must be stepped down, adding a regulator and associated circuitry |

1. KXOB25-12X1F-TR Solar Cell

    ![](KXOB25-12X1F-TR.png)

    * $3.14/each
    * [KXOB25-12X1F-TR](https://www.digikey.com/en/products/detail/anysolar-ltd/KXOB25-12X1F-TR/10127240)

    | Pros                                      | Cons                                                             |
    | ----------------------------------------- | ---------------------------------------------------------------- |
    | Uses renewable energy                             | Maximum output is only 24.5 mW, requiring many cells |
    | Very small and lightweight                      |  Its 0.56 V operating voltage requires boost circuitry                                  |
    | Suitable for an outdoor monitor exposed to sunlight | Reliable overnight operation requires additional energy storage |

1. 36-2477-ND Battery Holder and E91VP AA Batteries

    ![](36-2477-ND.png)
    ![](E91VP.png)

    * $1.99/each - Battery Holder
    * [36-2477-ND](https://www.digikey.com/en/products/detail/keystone-electronics/2477/303822)

     * $0.42/each (at 620 pcs; consistent with retail) - AA Batteries
    * [E91VP](https://www.digikey.com/en/products/detail/energizer-battery-company/E91VP/14267522)

    | Pros                                      | Cons                                                             |
    | ----------------------------------------- | ---------------------------------------------------------------- |
    | Inexpensive holder at $1.99                               | Batteries must be purchased separately and eventually replaced |
    | Mounts directly to the PCB using through-hole pins                      | Cells provide only about 1.5V each, lower margin to 5V requirement                                  |
    | Batteries are replaceable, so the monitor can operate without a wall outlet | Battery voltage declines with discharge, and runtime depends on battery capacity and system current |

**Choice:** MEAN WELL NGE30U12-P1J wall adapter

**Rationale:** The MEAN WELL NGE30U12-P1J wall adapter is the best choice for our plant monitor because it provides a stable, regulated 12 V DC supply with sufficient current capacity to power the microcontroller, light sensor, and other system components. This is particularly important because the monitor needs consistent power to collect light measurements and compare them against thresholds based on the plant's lighting requirements. Unlike battery-powered alternatives, the wall adapter does not require periodic battery replacement or recharging, making it reliable for continuous indoor operation. It also requires much simpler circuitry compared to the solar cells to connect to the PCB, as well as less components.

## Motor Driver
**H-Bridge**

1. Adafruit 4489 Motor Driver

    ![](4489.png)

    * $1.50/each
    * [4489](https://www.digikey.com/en/products/detail/adafruit-industries-llc/4489/11594498)

    | Pros                                      | Cons                                                             |
    | ----------------------------------------- | ---------------------------------------------------------------- |
    | Through-hole package is easy to solder                               | Limited to 800 mA continuous current |
    | Small PCB footprint          | The 1.5 A peak rating only applies to short bursts                                        |
    | Built-in diodes protect against motor voltage spikes | Maximum supply voltage is 12 V |

1. SY21634FCC H-Bridge

    ![](SY21634FCC.png)

    * $1.29/each
    * [SY21634FCC](https://www.digikey.com/en/products/detail/silergy-technology/SY21634FCC/27621427)

    | Pros                                      | Cons                                                             |
    | ----------------------------------------- | ---------------------------------------------------------------- |
    | Supports up to 3.6 A of drive current                             | Requires a supply of at least 5 V |
    | Supports PWM motor speed control                      |  Surface-mount package is harder to solder                                  |
    | Includes overcurrent and overheating protection | Running at higher currents requires more attention to PCB heat dissipatione |

1. SY21611FHC H-Bridge

    ![](SY21611FHC.png)

    * $1.06/each
    * [SY21611FHC](https://www.digikey.com/en/products/detail/silergy-technology/SY21611FHC/27621360)


    | Pros                                      | Cons                                                             |
    | ----------------------------------------- | ---------------------------------------------------------------- |
    | Can drive two DC motors or one stepper motor                               | Limited to 800 mA RMS per bridge |
    | Operates from 2.5 V to 16 V                      | Surface-mount package is harder to hand-solder                                  |
    | Includes short-circuit and overheating protection | The second bridge would go unused in our design |

**Choice:** Adafruit 4489 Motor Driver

**Rationale:** The Adafruit 4489 is the best choice for our plant monitor because we only need one motor to open and close the shade. Its through-hole package made it easier to solder onto the final PCB. The SY21634FCC can drive a higher-current motor, and the SY21611FHC can drive a second motor, but these are unnecessary additions. As long as our shade motor stays within the Adafruit driver’s current limits during operation, startup, and a stall, the Adafruit part is the simplest fit.

### Motor
**DC Brush Motor**

1. NMB SE18K1ETYC 12V DC Motor

    ![](SE18K1ETYC.png)

    * $10.14/each
    * [SE18K1ETYC](https://www.digikey.com/en/products/detail/nmb-technologies-corporation/SE18K1ETYC/6021449?s=N4IgjCBcpmAMVQGMoDMCGAbAzgUwDQgD2UA2iACxwDsAnAMwAcIAuoQA4AuUIAypwCcAlgDsA5iAC%2BhMLQBM1RCBSQMOAsTIh6c%2BvVoI2ILj37DxUmbUa0lKtXkIlI5Q9JABaOXaiCArhrO5LaEAKysku7eLiAAtkScRAIRQA)

    | Pros                                      | Cons                                                             |
    | ----------------------------------------- | ---------------------------------------------------------------- |
    | Runs on the plant monitor’s 12 V supply                               | Costs $10.14, the most expensive of the three |
    | DProvides 5 mN·m of rated torque                      | Draws 1,110 mA at startup at 12 V                                      |
    | Uses a connector for the motor leads | eighs about 32 g, compared with 10 g for the smaller NMB motor |

1. NMB PPN7PA12C1 5V DC Motor

    ![PPN7PA12C1](PPN7PA12C1.png)


    * $4.50/each
    * [PPN7PA12C1](https://www.digikey.com/en/products/detail/nmb-technologies-corporation/PPN7PA12C1/2417079)

    | Pros                                      | Cons                                                             |
    | ----------------------------------------- | ---------------------------------------------------------------- |
    | Costs $4.50                               | Draws 957 mA at startup at 5 V |
    | Small and lightweight at about 10 g                      | Requires a 5 V motor supply                                        |
    | Has tabs for soldering the motor leads | Provides only 0.49 mN·m of rated torque |

1. Nichibo Taiwan DC-260ST-12300-NR DC 12V

    ![DC-260ST-12300-NR](DC-260ST-12300-NR.png)

    * $1.25/each
    * [DC-260ST-12300-NR](https://www.jameco.com/webapp/wcs/stores/servlet/ProductDisplay?storeId=10001&langId=-1&catalogId=10001&productId=2310191)

    | Pros                                      | Cons                                                             |
    | ----------------------------------------- | ---------------------------------------------------------------- |
    | Costs $1.25, the least expensive of the three                              | he direct-drive motor runs at about 5,900 rpm under rated load, so the shade mechanism may need a reduction to move at the desired speed |
    | Rated for 12 V, matching the plant monitor’s power supply                      | Jameco lists it as a closeout item, so replacements may be harder to source once stock runs out                                        |
    | 746mA stall current | Motor is larger and takes up more space |

**Choice:** PDV-P8103 through hole photoresistor

**Rationale:** The Jameco motor is our preferred candidate because it costs $1.25, runs on our existing 12 V supply, and has a 746mA stall current. Both NMB motors exceed the stall current from the power budget, so are immediately ruled out. Additionally, this motor was the only one I could find available and cost-effective that had a small-enough stall current to fit within the design.