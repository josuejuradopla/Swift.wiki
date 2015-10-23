
import UIKit

var serie = 1...100
for numeros in serie {
    switch numeros {
    case 30...40:
        print(numeros,"Viva Swift")
            default: break
    }
    if (numeros%5)==0 {
        print (numeros, "bingo!!")
    }   else if (numeros%2)==0 {
        print (numeros, "par")
        }   else if (numeros%2) != 0 {
            print (numeros, "impar")
            }
}