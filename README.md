## TEA5767 and RDA5807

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
