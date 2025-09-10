# smart-agri-culture-system
A Smart Agriculture System uses sensors, IoT technology, and data analysis to optimize crop growth, reduce waste, and improve yields. Here's a description of the system
```#include <stdio.h>

// Define sensor values
int soilMoisture = 50; // percentage
int temperature = 25; // degrees Celsius
int humidity = 60; // percentage

// Define irrigation threshold
int irrigationThreshold = 40; // percentage

void monitorSensors() {
    printf("Soil Moisture: %d%%\n", soilMoisture);
    printf("Temperature: %d°C\n", temperature);
    printf("Humidity: %d%%\n", humidity);
}

void automateIrrigation() {
    if (soilMoisture < irrigationThreshold) {
        printf("Irrigation started.\n");
    } else {
        printf("Irrigation stopped.\n");
    }
}

int main() {
    monitorSensors();
    automateIrrigation();
    return 0;
}```
