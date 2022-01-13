## CPU

### Instructure in Hack

>from nand2tetris

![HackInstruction](https://github.com/Akoko95/co110a/blob/master/photo/w8/HackInstruction.jpg)

```js
instruction[ 0..2 ]    → jump
instruction[ 3..5 ]    → M.D.A
instruction[ 6..11 ]   → no.f.ny.zy.nx.zx
instruction[ 15 ] == 0 → A instruction
                  == 1 → C instruction
```

### CPU Abstraction

>from nand2tetris

![HackInstruction](https://github.com/Akoko95/co110a/blob/master/photo/w8/CPU_A.jpg)

### CPU Implementation

>from nand2tetris

![HackInstruction](https://github.com/Akoko95/co110a/blob/master/photo/w8/CPU_I.jpg)

### Chip
```js
CHIP CPU {

    IN  inM[16],         // M value input  (M = contents of RAM[A])
        instruction[16], // Instruction for execution
        reset;           // Signals whether to re-start the current
                         // program (reset==1) or continue executing
                         // the current program (reset==0).

    OUT outM[16],        // M value output
        writeM,          // Write to M? 
        addressM[15],    // Address in data memory (of M)
        pc[15];          // address of next instruction

    PARTS:
    // Put your code here:
    // get type of instruction
    Not(in=instruction[15], out=Ainstruction);
    Not(in=Ainstruction, out=Cinstruction);
    
    And(a=Cinstruction, b=instruction[5], out=ALUtoA);              // C-inst and dest to A-reg?
    Mux16(a=instruction, b=ALUout, sel=ALUtoA, out=Aregin);
    
    Or(a=Ainstruction, b=ALUtoA, out=loadA);                        // load A if A-inst or C-inst&dest to A-reg
    ARegister(in=Aregin, load=loadA, out=Aout);
    
    Mux16(a=Aout, b=inM, sel=instruction[12], out=AMout);           // select A or M based on a-bit

    And(a=Cinstruction, b=instruction[4], out=loadD);
    DRegister(in=ALUout, load=loadD, out=Dout);                     // load the D register from ALU
    
    ALU(x=Dout, y=AMout, zx=instruction[11], nx=instruction[10], 
        zy=instruction[9], ny=instruction[8], f=instruction[7],
        no=instruction[6], out=ALUout, zr=ZRout, ng=NGout);         // calculate
        
    // Set outputs for writing memory
    Or16(a=false, b=Aout, out[0..14]=addressM);
    Or16(a=false, b=ALUout, out=outM);
    And(a=Cinstruction, b=instruction[3], out=writeM);
    
    // calc PCload & PCinc - whether to load PC with A reg
    And(a=ZRout, b=instruction[1], out=jeq);                        // is zero and jump if zero
    And(a=NGout, b=instruction[2], out=jlt);                        // is neg and jump if neg
    Or(a=ZRout, b=NGout, out=zeroOrNeg);
    Not(in=zeroOrNeg, out=positive);                                // is positive (not zero and not neg)
    And(a=positive, b=instruction[0], out=jgt);                     // is pos and jump if pos
    Or(a=jeq, b=jlt, out=jle);
    Or(a=jle, b=jgt, out=jumpToA);                                  // load PC if cond met and jump if cond
    And(a=Cinstruction, b=jumpToA, out=PCload);                     // Only jump if C instruction
    Not(in=PCload, out=PCinc);                                      // only inc if not load
    PC(in=Aout, inc=PCinc, load=PCload, reset=reset, out[0..14]=pc);
}
```