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

CHIP Not16 {
    IN in[16];
    OUT out[16];

    PARTS:
    // Put your code here:
    Not(in=in[0],out=out[0]);
    Not(in=in[1],out=out[1]);
    Not(in=in[2],out=out[2]);
    Not(in=in[3],out=out[3]);
    Not(in=in[4],out=out[4]);
    Not(in=in[5],out=out[5]);
    Not(in=in[6],out=out[6]);
    Not(in=in[7],out=out[7]);
    Not(in=in[8],out=out[8]);
    Not(in=in[9],out=out[9]);
    Not(in=in[10],out=out[10]);
    Not(in=in[11],out=out[11]);
    Not(in=in[12],out=out[12]);
    Not(in=in[13],out=out[13]);
    Not(in=in[14],out=out[14]);
    Not(in=in[15],out=out[15]);
}


