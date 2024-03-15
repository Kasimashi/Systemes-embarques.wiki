# Asservissement PID

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/4d03d05a-d3a1-4acd-b936-50319ecfb7b7)

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/6e2bec10-408e-45ea-8b2a-c14c18a9b67e)

## Code exemple

```
k_p = 1           # Tune this
k_i = 0           # Tune this
k_d = 0           # Tune this
interval = 0.001  # e.g. 1 ms

# Loop forever
error_prev = 0
integral = 0
while True:

    # Get value from sensor (feedback)
    val = read_from_sensor()

    # Calculate the PID terms
    error = setpoint – val
    integral = integral + (error * interval)
    derivative = (error – error_prev) / interval
    output = (k_p * error) + (k_i * integral) + (k_d * derivative)
    
    # Save value for next iteration
    error_prev = error

    # Wait for interval time
    sleep(interval)
```

## Reference

- https://sciencesindustrielles.com/Fiches/FICHE%20-%20Asservissement.pdf
- https://www.youtube.com/watch?v=tFVAaUcOm4I
- https://github.com/pms67/PID
- http://electronoobs.com/eng_arduino_tut100_code1.php (https://www.youtube.com/watch?v=JFTJ2SS4xyA)
- https://www.youtube.com/watch?v=Ioa6haiVveE