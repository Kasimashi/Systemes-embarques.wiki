# Serial Peripheral Interface (SPI)

Serial Peripheral Interface (SPI) est une interface de communication synchrone série très couramment utilisé pour échanger des données entre un microprocesseur et un périphérique externe. Cette interface utilise 4 fils.
Par exemple, une caméra utilise souvent un bus SPI pour contrôler la lentille ou bien pour sauvegarder les photos dans la MMC ou dans une carte SD.

SPI est simple, et nécéssite peu de puissance, et supporte de haut débits.
Son désavantage réside dans le fait qu'il n'y peut y avoir qu'un seul maitre, et que les esclaves ne peuvent démarrer la communication ou contrôle la vitesse de transfert des données. Le maitre initie et contrôle toutes les communications. 

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/a7bee7f0-5d00-47ba-b432-0d7676f75bd2)

Un bus SPI possède 4 files : 
- Master In Slave Output (MISO)
- Master Out Slave Input (MOSI)
- A Serial CLKock line (SCLK)
- Slave Select (SS)

