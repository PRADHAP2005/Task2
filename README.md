# Task 2 – Motor Control with PWM & Obstacle Detection

## Objective

To control the speed of a DC motor using Pulse Width Modulation (PWM) and automatically stop the motor when an obstacle is detected using an HC-SR04 ultrasonic sensor.

## Components Used

- Arduino UNO
- HC-SR04 Ultrasonic Sensor
- L293D Motor Driver IC
- DC Motor
- Breadboard
- Jumper Wires

## Software Used

- Arduino IDE
- Tinkercad Circuits

## Circuit Connections

### HC-SR04 Ultrasonic Sensor

| HC-SR04 Pin | Arduino UNO |
|------------|------------|
| VCC | 5V |
| GND | GND |
| TRIG | D9 |
| ECHO | D10 |

### L293D Motor Driver

| L293D Pin | Arduino UNO |
|-----------|------------|
| Pin 1 (Enable) | D5 (PWM) |
| Pin 2 (Input 1) | D6 |
| Pin 7 (Input 2) | D7 |
| Pin 16 (VCC1) | 5V |
| Pin 8 (VCC2) | 5V |
| Pins 4,5,12,13 | GND |

### DC Motor

| Motor Terminal | L293D |
|---------------|--------|
| Terminal 1 | Pin 3 |
| Terminal 2 | Pin 6 |


## Working Principle

The HC-SR04 ultrasonic sensor continuously measures the distance between the sensor and nearby objects.

The Arduino calculates the distance using the echo pulse duration. The L293D motor driver controls the DC motor based on the measured distance.

- If the distance is greater than 20 cm, the motor runs.
- If the distance is less than 20 cm, the motor stops automatically.

PWM is used to control the motor speed through the enable pin of the L293D driver.

## Arduino Code

```cpp
#define TRIG 9
#define ECHO 10

#define ENA 5
#define IN1 6
#define IN2 7

void setup() {

  Serial.begin(9600);

  pinMode(TRIG, OUTPUT);
  pinMode(ECHO, INPUT);

  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);

  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);
}

void loop() {

  digitalWrite(TRIG, LOW);
  delayMicroseconds(2);

  digitalWrite(TRIG, HIGH);
  delayMicroseconds(10);

  digitalWrite(TRIG, LOW);

  long duration = pulseIn(ECHO, HIGH);

  float distance = duration * 0.034 / 2;

  Serial.print("Distance: ");
  Serial.println(distance);

  if(distance < 20)
  {
    analogWrite(ENA, 0);
  }
  else
  {
    analogWrite(ENA, 180);
  }

  delay(200);
}


## Output

### Case 1: No Obstacle

Distance = 50 cm

Motor Status = Running

### Case 2: Obstacle Detected

Distance = 10 cm

Motor Status = Stopped

## Observation Table

| Distance (cm) | Motor Status |
|--------------|--------------|
| 50 | Running |
| 40 | Running |
| 30 | Running |
| 20 | Running |
| 15 | Stopped |
| 10 | Stopped |

## Results

- Ultrasonic sensor successfully measured distance.
- PWM speed control was implemented.
- Motor stopped automatically when an obstacle was detected.
- Serial monitor displayed real-time distance values.

## Conclusion

This project successfully demonstrated DC motor control using PWM and obstacle detection using an HC-SR04 ultrasonic sensor. The motor operated normally under safe conditions and automatically stopped whenever an object was detected within the specified threshold distance. The project improved understanding of motor drivers, PWM control, sensor interfacing, and embedded system design.


Pradhap R

Embedded Systems Internship – Task 2
