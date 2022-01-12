## [回主頁](https://github.com/nakirifumiya/co110a/wiki)
---
## 第八周筆記
---
### CPU
```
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
    And16(a=true, b=instruction, out[15]=isC, out[12]=a, out[11]=c1, out[10]=c2,out[9]=c3, out[8]=c4, out[7]=c5, out[6]=c6, out[5]=d1, out[4]=d2, out[3]=d3, out[2]=j1, out[1]=j2, out[0]=j3);

    Not(in=isC, out=isA);
    And(a=isC, b=d1, out=AluToA);
    Or(a=isA, b=AluToA, out=Aload);

    Mux16(a=instruction, b=ALUback, sel=isC, out=sc1);
    ARegister(in=sc1, load=Aload, out=Aout, out[0..14]=addressM);
    Mux16(a=Aout, b=inM, sel=a, out=sc2);

    And(a=isC, b=d2, out=Dload);
    DRegister(in=ALUback, load=Dload, out=Dout);

    ALU(x=Dout, y=sc2, zx=c1, nx=c2, zy=c3, ny=c4, f=c5, no=c6, out=ALUback, out=outM, zr=zr, ng=ng);

    And(a=isC, b=d3, out= writeM);

    Or(a=ng, b=zr, out=ngzr);
    Not(in=ngzr, out=bg);
    And(a=ng, b=j1, out=pass1);
    And(a=zr, b=j2, out=pass2);
    And(a=bg, b=j3, out=pass3);
    Or(a=pass1, b=pass2, out=pass4);
    Or(a=pass4, b=pass3, out=pass);
    And(a=isC, b=pass, out=PCload);
    PC(in=Aout, load=PCload, inc=true, reset=reset, out[0..14]=pc);
}   
```
---