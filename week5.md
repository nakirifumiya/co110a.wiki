## [回主頁](https://github.com/nakirifumiya/co110a/wiki)
---
## 第五周筆記
---
### Bit
```
CHIP Bit {
    IN in, load;
    OUT out;

    PARTS:
    // Put your code here:
    Mux(a = self, b = in, sel = load, out = temp);
    DFF(in = temp, out = self, out = out );
}
```
![bit](https://user-images.githubusercontent.com/80063674/149127365-644b0d50-569c-497c-9df3-daa6ae4867cf.png)
---
### Register
```
CHIP Register {
    IN in[16], load;
    OUT out[16];

    PARTS:
    // Put your code here:
    Bit(in = in[0], load = load, out = out[0]);
    Bit(in = in[1], load = load, out = out[1]);
    Bit(in = in[2], load = load, out = out[2]);
    Bit(in = in[3], load = load, out = out[3]);
    Bit(in = in[4], load = load, out = out[4]);
    Bit(in = in[5], load = load, out = out[5]);
    Bit(in = in[6], load = load, out = out[6]);
    Bit(in = in[7], load = load, out = out[7]);
    Bit(in = in[8], load = load, out = out[8]);
    Bit(in = in[9], load = load, out = out[9]);
    Bit(in = in[10], load = load, out = out[10]);
    Bit(in = in[11], load = load, out = out[11]);         
    Bit(in = in[12], load = load, out = out[12]);         
    Bit(in = in[13], load = load, out = out[13]);         
    Bit(in = in[14], load = load, out = out[14]);         
    Bit(in = in[15], load = load, out = out[15]);                  
}
```
---
### RAM8
```
CHIP RAM8 {
    IN in[16], load, address[3];
    OUT out[16];

    PARTS:
    // Put your code here:
    DMux8Way(in = load, sel = address, a = r1, b = r2, c = r3, d = r4, e = r5, f = r6, g = r7, h = r8);
    Register(in = in, load = r1, out = ro1); 
    Register(in = in, load = r2, out = ro2);
    Register(in = in, load = r3, out = ro3);
    Register(in = in, load = r4, out = ro4); 
    Register(in = in, load = r5, out = ro5);
    Register(in = in, load = r6, out = ro6);
    Register(in = in, load = r7, out = ro7);
    Register(in = in, load = r8, out = ro8);
    Mux8Way16(a = ro1, b = ro2, c = ro3, d = ro4, e = ro5, f = ro6, g = ro7, h = ro8, sel = address, out = out);
}
```
---