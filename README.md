# timer_delay
AIM

To write and execute an assembly language program for the 8051 microcontroller to generate a 500 µs delay using Timer 0 in Mode 2 (8-bit auto-reload mode) and to toggle Port 1.3 continuously.

Appratus Required

      1.Personal Computer
      2.Keil µVision Software



ALGORITHM

1.Start the program.

2.Initialize Timer 0 in Mode 2 (8-bit auto-reload) by loading TMOD register with 02H.

3.Load the initial and reload value in TH0 (for desired 500 µs delay).

4.Start Timer 0 by setting TR0 = 1.

5.Wait for Timer 0 overflow flag (TF0) to become 1.

6.Clear TF0 flag after overflow occurs.

7.Toggle Port 1.3 using the CPL P1.3 instruction.

8.Repeat steps 5–7 to continuously generate a square wave.

9.Stop the program.


PROGRAM
```
ORG 0000H          
MAIN:  MOV TMOD, #02H      
       MOV TH0, #0DCH      
       MOV TL0, #0DCH      
       SETB TR0            
NEXT:  JNB TF0, $          
       CLR TF0            
       CPL P1.3           
       SJMP NEXT           
END
```

OUTPUT WAVEFORM

<img width="1920" height="1200" alt="Screenshot (226)" src="https://github.com/user-attachments/assets/9de2369f-d526-4d62-9584-9bd221bdf82d" />


RESULT

The program ran successfully, and Port 1.3 toggled to produce a square wave with a delay of about 500 µs. The output waveform was correctly shown in the Logic Analyzer.




