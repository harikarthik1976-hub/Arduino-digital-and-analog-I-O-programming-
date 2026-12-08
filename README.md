
# Arduino Digital and Analog I/O Programming

Name : HARI KARTHIK S

Reg No : 212224080017

## Aim 

To read a digital control an LED, read an analog joystick and 
generate a variable LED brightness signal. 


## Learning Objectives 

• Use pinMode (), digitalRead () and digitalWrite (). 
• Read an ADC channel using analogRead (). 
• Use PWM through analogWrite () on a board/pin that supports it. 


## Required Components / Software

• Arduino Uno/Nano 
• LED + 220 ohm resistor 
• Push button 
• 10 kOhm potentiometer 
• Breadboard and jumpers 
• USB cable 


## Theory

Digital I/O uses discrete HIGH/LOW states. Analog input is converted by the ADC 
into a digital count. PWM can approximate an analog output by changing duty 
cycle. Arduino provides built-in examples for Blink, button input and analog read, 
making this experiment suitable as the first embedded programming exercise. 


## Procedure 

1) Connect the LED, push button and potentiometer. 
2) Upload the program below. 
3) pen Serial Monitor at 115200 baud. 
4) Press the button and obse rve the LED. 
5) Rotate the potentiometer and observe the ADC value and PWM brightness. 
6) Record minimum, midpoint and maximum readings.

   
## Program / Logic 


int led = 8;
int sw = 2;

void setup()
{
  pinMode(led, OUTPUT);
  pinMode(sw, INPUT_PULLUP);
}

void loop()
{
  int state = digitalRead(sw);

  if (state == LOW)
  {
    digitalWrite(led, HIGH);
  }
  else
  {
    digitalWrite(led, LOW);
  }
}

int joyX = A0;
int joyY = A1;
int joySW = 2;

void setup() {
  Serial.begin(9600);

  pinMode(joySW, INPUT_PULLUP);
}

void loop() {
  int xValue = analogRead(joyX);
  int yValue = analogRead(joyY);
  int buttonValue = digitalRead(joySW);

  Serial.print("X Axis: ");
  Serial.print(xValue);

  Serial.print(" | Y Axis: ");
  Serial.print(yValue);

  Serial.print(" | Button: ");
  Serial.println(buttonValue);

  delay(200);
}

 

## Expected Output 

Button pressed -> indicator LED ON. 
Potentiometer rotated -> ADC value changes -> PWM LED brightness changes. 

## Output
<img width="1920" height="1080" alt="Screenshot (138)" src="https://github.com/user-attachments/assets/89345816-c20b-406d-8b84-8581b37f1301" />
<img width="1920" height="1080" alt="Screenshot (132)" src="https://github.com/user-attachments/assets/03823484-28dc-4e61-9317-38219dc978f1" />


## Result

The student successfully demonstrates digital input/output, ADC reading and 
PWM control. 


## Viva Questions

• Why is INPUT_PULLUP useful? 
• Why is a resistor used with an LED? 
• What is ADC resolution? 
• What does PWM control? 
• Why does the button read LOW when pressed in this wiring? 


## Troubleshooting

• Button unstable: use software debounce. 
• LED not glowing: check polarity and resistor. 
• No analog reading: verify wiper connection to A0 and common ground. 
• PWM does not work: move the LED to a PWM-capable pin for the 
selected board. 


## Extension Activity 

Modify the program so the LED brightness changes only when the button is 
pressed.
