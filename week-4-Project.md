**Time exercise 1:**  
Chinese kung fu keeps changing every second    
![WechatIMG46](https://github.com/user-attachments/assets/6431dbf9-b490-4af0-a669-69c1e8411445)  

**Time exercise 2：Mini calendar**
<img width="574" alt="截屏2024-10-03 15 12 52" src="https://github.com/user-attachments/assets/ea01154e-b095-49bd-b946-56fd55476962">

**Ideate and brainstorm 3 different ways of tracking time：**  
1/ Tracking time by burning a candle  
2/ Tracking time by the change in outdoor temperature throughout the day  
3/ Tracking time by the change in the computer's battery charge during standby  

**3 design sketches：**  
1/ Give a grade according to the score  
  START  
  score = GET exam score  
  
  IF score >= 90 THEN  
    PRINT "Grade: A"  
  ELSE IF score >= 80 THEN  
    PRINT "Grade: B"  
  ELSE IF score >= 70 THEN  
    PRINT "Grade: C"  
  ELSE IF score >= 60 THEN  
    PRINT "Grade: D"  
  ELSE  
    PRINT "Grade: F"  
  END IF  
END    
    
2/ Determine whether the current number of seconds is odd or even    
START  
  currentSecond = GET current second()  
    
  // Determine whether the current number of seconds is odd or even 
  IF currentSecond MOD 2 = 0 THEN  
    PRINT "Current second: " + currentSecond + " (Even)"  
  ELSE  
    PRINT "Current second: " + currentSecond + " (Odd)"  
  END IF  
END     
    
3/ Convert the temperature from Fahrenheit to Celsius  
  START
  // Gets the current temperature in Fahrenheit
  fahrenheitTemp = GET current fahrenheit temperature
  
  // Use map() to map the Fahrenheit temperature to the Celsius range  
  // The temperature 32°F corresponds to 0°C  
  // The temperature 212°F corresponds to 100°C  
  celsiusTemp = map(fahrenheitTemp, 32, 212, 0, 100)  
    
  // Print Celsius  
  PRINT "Celsius Temperature: " + celsiusTemp  
END  
  