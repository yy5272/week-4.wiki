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
    
2/ Every 1 second, the background color switches between black and white  
START    
  startTime = GET current millis()      
  isBlack = TRUE  // original background is black  
  
  WHILE (TRUE)  // Infinite loop, continuous check time    
    currentTime = GET current millis()   
   
    // Calculate the elapsed time  
    elapsedTime = currentTime - startTime 
  
    // Switch the background color every 1 second  
    IF elapsedTime >= 1000 THEN
      IF isBlack == TRUE THEN   
        SET background color to WHITE  // change background color to white  
        isBlack = FALSE  // marked in white 
      ELSE  
        SET background color to BLACK  // change background color to black   
        isBlack = TRUE  // marked in black    
      END IF  
   
      startTime = currentTime  // Reset timer
    END IF  
  END WHILE  
END  
  