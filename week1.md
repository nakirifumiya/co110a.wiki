## [回主頁](https://github.com/nakirifumiya/co110a/wiki)
---
## 第一周筆記
---
### Not
```
CHIP Not {
    IN in;
    OUT out;

    PARTS:
    // Put your code here:
    Nand(a=in, b=in, out=out);
}
```
![NOT](https://user-images.githubusercontent.com/80063674/149087119-56ea341d-e40c-4a59-8361-8e6855fb803b.png)
---
### And
```
CHIP And {
    IN a, b;
    OUT out;

    PARTS:
    Nand(a=a,b=b,out=iphone);
    Not(in=iphone,out=out);
}
```
![AND](https://user-images.githubusercontent.com/80063674/149087106-479afb24-d5e3-4372-b2e4-ce351a77db52.png)
---
### Or
```
CHIP Or {
    IN a, b;
    OUT out;

    PARTS:
    Not(in=a, out=oa);
    Not(in=b, out=ob);
    Nand(a=oa, b=ob, out=out);
}
```
![OR](https://user-images.githubusercontent.com/80063674/149087122-5f397ae8-c2cc-4834-891d-ccb77147974b.png)
---
### Xor
```
CHIP Xor {
    IN a, b;
    OUT out;

    PARTS:
    // Put your code here:
    Or(a=a, b=b, out=oab);
    Nand(a=a, b=b, out=nab);
    And(a=oab, b=nab, out=out);
}
```
![XOR](https://user-images.githubusercontent.com/80063674/149087124-badea6f2-78b5-40cf-b9f5-74637b5c6888.png)
---
### Mux
```
CHIP Mux {
    IN a, b, sel;
    OUT out;

    PARTS:
    // Put your code here:
    Not(in=sel, out=osel);
    And(a=a, b=osel, out=sel1);
    And(a=b, b=sel, out=sel2);
    Or(a=sel1, b=sel2, out=out);
}
```
![Mux](https://user-images.githubusercontent.com/80063674/149087116-28a2448a-469b-4013-be83-a7eb7435f8dd.png)
---
### DMux
```
CHIP DMux {
    IN in, sel;
    OUT a, b;

    PARTS:
    // Put your code here:
    Not(in=sel, out=osel);
    And(a=in, b=osel, out=a);
    And(a=in, b=sel, out=b);
}
```
![Dmux](https://user-images.githubusercontent.com/80063674/149087111-2f64261d-c7cc-4758-a7e1-36ce461a790e.png)
---