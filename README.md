# Humidity-and-Temperature-Meter
This device can measure the humidity and temperature in any room at an accurate rate. I used an LCD Display with a DHT11 humidity and temperature reader. The display switches from Fahrenheit to Celsius. I definitely struggled with the LCD Display coding. Trying to understand the "tempstate" and switching from 0 to 1, honestly gave me some trouble to wrap my head around. For the being my first project I feel good about it, however in the future I would like to up the complexity in the code and hardware to really improve my skills. 

#include <LiquidCrystal.h>
#include <DHT.h>
#define Type DHT11
int rs=7;
int en=8;
int d4=9;
int d5=10;
int d6=11;
int d7=12;
int sensepin=2;
DHT HT(sensepin,Type);
float humidity;
float tempF;
float tempC;
int tempstate = 0;   // 0 = C, 1 = F
int time=2000;
LiquidCrystal lcd(rs,en,d4,d5,d6,d7);

void setup() {
  // put your setup code here, to run once:
  lcd.begin(16,2);
  HT.begin();
  delay(time);
}

void loop() {
  // put your main code here, to run repeatedly:
  humidity=HT.readHumidity();
  tempF=HT.readTemperature(true);
  tempC=HT.readTemperature();

  lcd.setCursor(0,0);
  lcd.print("Humidity: ");
  lcd.print(humidity);
  lcd.print("%  ");
  delay(time);

  lcd.setCursor(0,1);
  lcd.print("Temp: ");

  if (tempstate == 0){
  lcd.print(tempC);
  lcd.print(" C ");
  }
  if (tempstate == 1){
  lcd.print(tempF);
  lcd.print(" F");
  }

  delay(time);
  tempstate = tempstate + 1;

  if(tempstate > 1){
    tempstate = 0;
  }
}
