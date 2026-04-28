## TEA5767 and RDA5807

<img width="480" height="320" alt="Tea5767_480x480" src="https://github.com/user-attachments/assets/2ae92fde-126d-42bd-8bd9-c7d6532b1747" />

<img width="500" height="362" alt="RDA5807H_PINOUT" src="https://github.com/user-attachments/assets/3a0d7df7-36c9-409b-b253-2cbab937f8bb" />


I2C address:   _address = **0x60**;

// TEA5767 and RDA5807 Example  

#include <Wire.h>  
#include <TEA5767Radio.h>  

TEA5767Radio radio = TEA5767Radio();  

void setup()  
{ 
  Wire.begin();  
  radio.setFrequency(93.0); // pick your own frequency  
}  

void loop()  
{  
}  
