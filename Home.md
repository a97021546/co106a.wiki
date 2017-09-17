CHIP Not {

    IN in;
    OUT out;

    PARTS:
    // Put your code here:
    Nand(a=in , b=in ,out=out);
}

CHIP And {

    IN a, b;
    OUT out;

    PARTS:
    Nand(a=a ,b=b ,out=x);
    Not(in=x ,out=out);
}

CHIP Or {

    IN a, b;
    OUT out;

    PARTS:
    // Put your code here:
     Not(in=a ,out=x);
     Not(in=b ,out=y);
     Nand(a=x ,b=y ,out=out);
}

CHIP Xor {

    IN a, b;
    OUT out;

    PARTS:
    // Put your code here:
    Not(in=a ,out=x);
    Not(in=b ,out=y);
    And(a=x ,b=b ,out=andone);
    And(a=a ,b=y ,out=andtwo);
    Or(a=andone ,b=andtwo ,out=out);
}

![Xor閘](https://upload.wikimedia.org/wikipedia/commons/3/3f/Overzicht_XOR.jpg)

CHIP Mux {

    IN a, b, sel;
    OUT out;

    PARTS:
    // Put your code here:
    Not(in=sel ,out=s);
    And(a=a ,b=s ,out=x);
    And(a=b ,b=sel ,out=y);
    Or(a=x ,b=y ,out=out);
}

![Mux](https://market.cloud.edu.tw/content/vocation/control/tp_nh/logic/ch8/ch8/p19-4.gif)

CHIP DMux {

    IN in, sel;
    OUT a, b;

    PARTS:
    // Put your code here:
    Not(in=sel ,out=s);
    And(a=in ,b=s ,out=a);
    And(a=in ,b=sel ,out=b);
}

![DMux](https://market.cloud.edu.tw/content/vocation/control/tp_nh/logic/ch8/ch8/p22-3.gif)


