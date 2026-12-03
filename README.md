 VARIABLES:

 TYPES OF VARIABLES:
 * var
 * let
 * const


 ..var:
 > var is a global scoop and functional scoop.
 >in var we can use redeclaration and reassingnment
 EXAMPLE:
        var x=10;
        var x=12;
        x=57
        console.log(x);
   OUTPUT:
          57
          "the last declared is the output".

 ..let:
 >let is a block scoop. 
 >let is not used in functional scoop and globa scoop. 
 >it is reassignment but not redeclared.
 EXAMPLE:
         let x=10;
         let x=45;  (redeclared)
         console.log(x);
OUTPUT:
        ERROR;
EXAMPLE2:
         let x;
         x=78;(reassignment)
         console.log(x);
OUTPUT:
          78
..const:
>const is a block scoop.
>it cannot be reassigned or redeclared;
EXAMPLE:
         let const;
         x=89 ;
         console.log(x);
OUTPUT:
        ERROR.                  