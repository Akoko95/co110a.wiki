## Mult
```js
@2	        //go to final answer box
M=0	        //zero ans box

@0
D=M
@END
D;JEQ	    //if one product is zero

@1
D=M
@END
D;JEQ	    //if one product is zero

@0	        //not necessary
D=M	        //
@3	        //
M=D	        //only to keep the num being multipled


(LOOP)
@1	        //get 2nd num
D=M	        //D has 2nd num

@2	        //go to final answer box
M=D+M	    //RAM[2] now has 2nd num + its previous value

@3	        //get 1st num
M=M-1	    //1st num-1

D=M	        //IDK why D needs to = M?
@LOOP	    //where to jump to
D;JGT	    //jump		    (why cant this be M;JGT?)


(END)
@END
0;JMP	    //forever loop
```
![Mult]()

## Fill
```js
(RESTART)
@SCREEN
D=A
@0
M=D	        //put Screen start location in RAM0

(KBDCHECK)

@KBD
D=M
@BLACK
D;JGT	    //jump, if any KBD keys r pressed jump
@WHITE
D;JEQ	    //else, jump to whiten

@KBDCHECK
0;JMP

(BLACK)
@1
M=-1	    //what to fill Screen with (-1=11111111111111)
@CHANGE
0;JMP

(WHITE)
@1
M=0	        //what to fill Screen with
@CHANGE
0;JMP

(CHANGE)
@1	        //check what to fill Screen with
D=M	        //D contains Black or White

@0
A=M	        //get adress of Screen pixel to fill
M=D	        //fill it

@0
D=M+1	    //INC to next pixel
@KBD
D=A-D	    //KBD - Screen = A

@0
M=M+1	    //INC to next pixel
A=M

@CHANGE
D;JGT	    //if A = 0 exit as the whole Screen is Black

@RESTART
0;JMP
```
![Fill]()


> Jump
```js
D;JGT   if D >  0 jump
D;JGE   if D >= 0 jump
D;JLT   if D <  0 jump
D;JLE   if D <= 0 jump
D;JEQ   if D =  0 jump
D;JNE   if D != 0 jump
0;JMP   jump
```
