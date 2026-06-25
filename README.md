

#include <LCD_I2C.h>
LCD_I2C lcd(0x27);

#include <Wire.h>
#include <Adafruit_BMP085.h>

#define door 12
#define RXD2 16  // RX pin for Serial2
#define TXD2 17  // TX pin for Serial2


#include <Adafruit_MPU6050.h>
#include <Adafruit_Sensor.h>
#include <Wire.h>

//#include <EveryTimer.h>
//#define PERIOD_MS 1000
//EveryTimer timer;
//bool active = true;

#include "HX711.h"
const int dout1 =13;
const int sck1 = 27;
int sec;
HX711 scale1;


float kg1,p1;
int flotv1;


int door_value;
float acce_z;
Adafruit_BMP085 bmp;
Adafruit_MPU6050 mpu;
int act=0,bmp1;
void setup() 
{
  Serial.begin(9600);
  Serial2.begin(9600, SERIAL_8N1, RXD2, TXD2);

  pinMode(door,INPUT_PULLUP);
  
if (!mpu.begin()) 
  {
    Serial.println("Failed to find MPU6050 chip");
 {
      delay(10);
    }
  }

  Serial.println("MPU6050 Found!");
  Serial.begin(9600);
  mpu.setAccelerometerRange(MPU6050_RANGE_8_G);
  Serial.print("Accelerometer range set to: ");
  switch (mpu.getAccelerometerRange()) {
  case MPU6050_RANGE_2_G:
    Serial.println("+-2G");
    break;
  case MPU6050_RANGE_4_G:
    Serial.println("+-4G");
    break;
  case MPU6050_RANGE_8_G:
    Serial.println("+-8G");
    break;
  case MPU6050_RANGE_16_G:
    Serial.println("+-16G");
    break;
  }
  mpu.setGyroRange(MPU6050_RANGE_500_DEG);
  Serial.print("Gyro range set to: ");
  switch (mpu.getGyroRange()) {
  case MPU6050_RANGE_250_DEG:
    Serial.println("+- 250 deg/s");
    break;
  case MPU6050_RANGE_500_DEG:
    Serial.println("+- 500 deg/s");
    break;
  case MPU6050_RANGE_1000_DEG:
    Serial.println("+- 1000 deg/s");
    break;
  case MPU6050_RANGE_2000_DEG:
    Serial.println("+- 2000 deg/s");
    break;
  }

  mpu.setFilterBandwidth(MPU6050_BAND_21_HZ);
  Serial.print("Filter bandwidth set to: ");
  switch (mpu.getFilterBandwidth()) {
  case MPU6050_BAND_260_HZ:
    Serial.println("260 Hz");
    break;
  case MPU6050_BAND_184_HZ:
    Serial.println("184 Hz");
    break;
  case MPU6050_BAND_94_HZ:
    Serial.println("94 Hz");
    break;
  case MPU6050_BAND_44_HZ:
    Serial.println("44 Hz");
    break;
  case MPU6050_BAND_21_HZ:
    Serial.println("21 Hz");
    break;
  case MPU6050_BAND_10_HZ:
    Serial.println("10 Hz");
    break;
  case MPU6050_BAND_5_HZ:
    Serial.println("5 Hz");
    break;
  }
  setupfirstloadcell();
 lcd.begin();
 lcd.backlight();
 lcd.setCursor(0,0);
 lcd.print("PARCEL TAMPER"); 
 lcd.setCursor(0, 1);
 lcd.print("DETECTION");
 delay(3500);
 lcd.clear();
  }

  


void loop() 
{
loopfirstloadcell ();

  door_value=(digitalRead(door));
  Serial.print("DOOR = ");
  Serial.println(door_value);
if(door_value==1)
  {

    lcd.setCursor(0,1);
    lcd.print("GOT TORN!");
    Serial.print("GOT TORN ITEM TAKEN !");
    SendMessage2();
  }
else
{
    lcd.setCursor(0,1);
    lcd.print("WARPED SAFE !");
}

 //-----------------------------axcelometer-----------------------------------// 

sensors_event_t a, g, temp;
mpu.getEvent(&a, &g, &temp);

  acce_z=a.acceleration.z;
   Serial.print("accel====");
  Serial.println(acce_z);
  Serial.println("------------------------");

  if(acce_z<5.6)
  {
    lcd.clear();
    lcd.setCursor(0,1);
    lcd.print("ANGLE CHANGED !");
    Serial.print("ANGLE CHANGED GOT SUFFLED !");
    SendMessage1();
  }
  else
  {
     lcd.setCursor(0,1);
     lcd.print("                   ");
     lcd.print("SAFE !");
  }
//-----------------------------------------load cell------------------------------//

delay(700);
}
void setupfirstloadcell ()
{
  
   
  scale1.begin(dout1, sck1);
  scale1.read();
  scale1.read_average(20);
  scale1.get_value(5);
  (scale1.get_units(5), 1);
  scale1.set_scale(2280.f);
  scale1.tare();
  scale1.read();
  scale1.read_average(20); 
  scale1.get_value(5);
  (scale1.get_units(5), 1);

}
void loopfirstloadcell ()
{
 (scale1.get_units(), 1);
  p1 = scale1.get_units(10);
  Serial.print("p1:");
  Serial.println(p1);
  (p1, 1);
   
   kg1=(p1*9.2);
  if(kg1<=0){kg1=(kg1*(-1));}
 
   Serial.print("kg1:--  ; ");
   Serial.println(kg1);
   if(kg1<0.1){kg1=0;}
   scale1.power_down();              // put the ADC in sleep mode
   delay(1000);
   scale1.power_up();
   delay(100);
   if(kg1<=1)
   {
    kg1=0;
   }
  lcd.setCursor(0,0);
  lcd.print("K:");
  if(kg1<=9){lcd.print("00");lcd.print(kg1);}
  else if(kg1<=99){lcd.print("0");lcd.print(kg1);}
  else if(kg1<=999){lcd.print("");lcd.print(kg1);}
   
  if(kg1>=2)
  {
    act=1;
    
  }
  if(kg1>=250)
  {
    Serial.print("OVER LOAD !");
    SendMessage4();
  }
if(act==1&&kg1<=1)
{
  Serial.print("OTP SEND");
  SendMessage3();
  delay(500);
  act=0;
}
   
}
void SendMessage1()
{
Serial.println("message 1 send");
 Serial2.println("AT+CMGF=1");    //Sets the GSM Module in Text Mode

  delay(2000);  // Delay of 1000 milli seconds or 1 second

 Serial2.println("AT+CMGS=\"+917397686897\"\r"); // Replace x with mobile number

  delay(2000);

// Serial2.print("ANGLE ALERT ");// The SMS text you want to send
 
  Serial2.println("ANGLE CHANGED !");
  delay(100);

 Serial2.println((char)26);// ASCII code of CTRL+Z

  delay(2000);

}
 void SendMessage2()
{
Serial.println("message 2 send");
  Serial2.println("AT+CMGF=1");    //Sets the GSM Module in Text Mode

  delay(2000);  // Delay of 1000 milli seconds or 1 second

 Serial2.println("AT+CMGS=\"+917397686897\"\r"); // Replace x with mobile number

  delay(2000);

// Serial2.print("ALERT ! ");// The SMS text you want to send
 
 Serial2.println("GOT TORN ITEM TAKEN !");//EMERGENCY BUTTON PRESSED 
  delay(100);

 Serial2.println((char)26);// ASCII code of CTRL+Z

  delay(2000);

}
 void SendMessage3()
{
Serial.println("message 3 send");
  Serial2.println("AT+CMGF=1");    //Sets the GSM Module in Text Mode

  delay(2000);  // Delay of 1000 milli seconds or 1 second

 Serial2.println("AT+CMGS=\"+917397686897\"\r"); // Replace x with mobile number

  delay(2000);

 Serial2.print("OTP : ");// The SMS text you want to send
 Serial2.println("4207");//EMERGENCY BUTTON PRESSED 
  delay(100);

 Serial2.println((char)26);// ASCII code of CTRL+Z

  delay(2000);

}

  void SendMessage4()
{
Serial.println("message 3 send");
  Serial2.println("AT+CMGF=1");    //Sets the GSM Module in Text Mode

  delay(2000);  // Delay of 1000 milli seconds or 1 second

 Serial2.println("AT+CMGS=\"+917397686897\"\r"); // Replace x with mobile number

  delay(2000);


 Serial2.println("OVER LOAD");//EMERGENCY BUTTON PRESSED 
  delay(100);

 Serial2.println((char)26);// ASCII code of CTRL+Z

  delay(2000);

}

