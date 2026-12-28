# CAN Test

Created By: Utkarsh

Date Created: 18-11-2026

## Description 
This file explains the configurations requried to run Controller Area Network (CAN-bx) on the STM32-F4 family of microcontrollers. This file also contains the code to send basic CAN frames between two microcontrollers acting as CAN Nodes.

While the general code skeleton and APIs can run on any CAN-bx hardware on any STM32 microcontroller with HAL drivers, configurations may vary according to specific boards.

## Hardware Requirements
1. 2x STM32 microcontrollers with CAN-bx support.
2. 2x CAN-Trasceivers, preferebly SN65SVD230.
3. Jumper Wires.
4. Twisted-pair cables for CAN-H and CAN-L bus.
5. 2x 120 Ohm Terminating Resistors

**_Note: An SN65SVD230 transceiver comes with a terminating resistor so it is not necessary to connect them here, but this only works for two nodes._**

## Hardware Configurations
1. Establish a common GND and VCC using both the STM32 microcontrollers' Ground terminals and any one 3.3V pin.
2. CAN-Transceiver's GND -> Common GND, VCC -> Common VCC.
3. Pin PB8 on STM32 -> CAN-RX on CAN-Transceiver.
4. Pin PB9 on STM32 -> CAN-TX on CAN-Transceiver.
5. Steps 2-4 applicable for both  micrcontrollers.
6. Connect the CAN-H from both transceivers to a common line on the bread board.
7. Connect the CAN-L from both transceivers to a common line on the bread board.

**_The next steps are to be performed on both boards._**

## Software Configurations
### Clock Configuration
1. In the STMCubeIDE project file, open the IOC file and go to RCC tab in System Core.
2. Enable High-Speed Clock (HSE) with the 'Crystal/Ceramic Resonator' configuration.

![RCC Subsection of System Core in .ioc](/images/EnableHSE.png)

3. Go to the 'Clock Configuration' section of the IOC file.
4. Change Input Frequency for HSE to 8Mhz, and select HSE in the PLL Source Mux.
5. Select 'PLLCLK' in the 'System Clock Mux'.
6. Choose appropriate values for each PreScaler and Multiplier to ensure a 24-42 Mhz APB1 clock.
7. The CAN hardware is driven by the APB1 clock.
8. Below given values work for any STM32-F4 controller.

![Clock Configuration](/images/ClockConfig.png)

### CAN Bit-Timing Configuratons
1. In the STM32CubeIDE project file, open the IOC file and go the CAN1 tab in Connectivity.
2. Tick the 'Activated' checkbox.
3. Under the 'Configurations' section, set the Prescalar, BS1, BS2, SJW values to get the desired baud rate.

**Use the following formula to calculate desired Baud-Rate:**
$$
\text{Baud Rate} = \frac{f_\text{APB1}}{\text{Prescaler}   \times{\text{1} + BS1 + BS2}}
$$

![Sample for 800000 bits/sec](/images/Bit_Timing.png)

**Ensure that both the boards have the same baud rate.**  

### Auxiliary Configurations
- Enable GPIO Pin 12 (Green LED) or equivalent on your board to detect successful transmission and reception of frames. 

![GPIO Configuration](/images/GPIO12.png)


**Generate the code by simply pressing CTRL + S.**

## Code Flow

- Declare and define CAN_Send and CAN_Receive functions
- Initialise HAL, CAN and GPIOs.
- Start CAN communiation.

### Transmit
- Inside while loop, if CAN_Send() returns HAL_OK, blink the Green LED.
- 100 ms delay between trasmissions.

```C
while(1)
{
    if(CAN_Send(&hcan1, buff, len) == HAL_OK)
        HAL_GPIO_WritePin(GPIOD, GPIO_PIN_12, GPIO_PIN_SET);
    HAL_Delay(100);
    HAL_GPIO_WritePin(GPIOD, GPIO_PIN_12, GPIO_PIN_RESET);
}
```

### Receive
- Inside while loop, keep polling for a frame using CAN_Receive().
- Once recevied, blink the Green LED for the amount of time as sent through buff.

```C
while(1)
{
    if(CAN_Receive(&hcan1, buff) == HAL_OK)
    {
        HAL_GPIO_WritePin(GPIOD, GPIO_PIN_12, GPIO_PIN_SET);
        HAL_Delay(buff[0] | buff[1]); 
    }
}
```

- The reception logic involves using the received CAN Frame to decide delay time, thus simplifying verification of whether frame was sent successfully wihtout the use of a UART console or debugger.

**Note: HAL_Delay() is fine in order to test protocols or debug, but ideally a SysTick or timer-based delay is used so that CPU cycles can be used continously for polling rather than to look busy.**

[Click here for full code description and deep dive](/docs)

## Build and Flash

**Follow the same steps on both boards**

1. Click the hammer icon on the main toolbar to build the code.
2. Click on the play icon further rightward on the same toolbar to flash.
3. You can simply click on the play icon to do both once comfortable.

## Results

1. Both boards flash the Green LED upon successful transmission and reception.
2. On the transmitting board, the LED remains ON for 100 ms as directed in the HAL Delay.
3. On the receiving board, the LED remains ON for whatever the 2-byte millisecond value is provided by the incoming CAN Frame. 