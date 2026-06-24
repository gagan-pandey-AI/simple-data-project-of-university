

class  animal {
        void eat (){

&#x20;          system.out.println("animal eats");

&#x09;}

}

class dog extend animal{

&#x20;   void bark() {

&#x20;     system.out.println("dog barks");

&#x20;     }

}



public static void main(string\[] args ) {

&#x20;   dog d = new dog();

&#x20;   d.eat();

&#x20;   d.barks();

&#x20; }

}



\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_





class animal {

&#x20; void sound() {

&#x20;      system.out.println("animal makes sound");

&#x20;     }

&#x20; }



class dog extends animal {

&#x20;    void sound () {

&#x20;       system.out.println(" dog barks");

&#x20;     }
  }



&#x20;    public static void main(string\[] args) {

&#x20;      dog d= new dog();

&#x20;      d.sound();

&#x20;    }

&#x20; }



\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_



final class test {

&#x20;   final int x=10;



&#x20;   final void show () {

&#x20;      system.out.println("final method");

&#x20;    }

&#x20; }


class demo {

&#x20;  public static void main (string\[] args) {

&#x20;     test t= new test();

&#x20;     system.out.println(t.x);

&#x20;     t.show();

&#x20;    }

&#x20;}

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_





4\. ABSTRACT CLASS AND METHOD 





abstract class animal {

&#x20;   abstract void sound(); 

&#x20; 

&#x20;  void eat () {

&#x20;        system.out.println("animal eats");

&#x20;     }

}



class dog extends animal {

&#x20;     void sound 

&#x20;        system.out.println(" deg barks");

&#x20;      }

&#x20;

&#x20;     public static void main(string\[] args) {

&#x20;          dog d= new dog();

&#x20;          d.sound();

&#x20;          d.eat();

&#x20;      }

&#x20; }



\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_



5.1D ARRAY 





public class  array1D {

&#x20;    public static void main (string \[] args) {

&#x20;          int arr\[] = {1, 2, 3, 4 ,5};



&#x20;          for(int i=0; i < arr.lenght; i++)

{

&#x20;          system.out.println(arr\[i]);



&#x20;           }

&#x20;    }

&#x20;

}



\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_



6\. 2D  ARRAY 





&#x20;public class array2D {

&#x20;     public static void main(string\[] args) {

&#x20;            int arr\[]= {

&#x20;            {1, 2, 3},

&#x20;            {4, 5, 6}

&#x20;         };

&#x20;

&#x20;      for(int i=0; i<2; i++) {

&#x20;         for(int j=0; j<3; j++) {

&#x20;            saystem.out.print(arr\[i]\[j] + " ");

&#x20;          }

&#x20;         system.out.println();

&#x20;         }

&#x20;     }

&#x20;}





\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_



7\. string example





public class stringExample {

&#x20;        public static void main (string\[] args) {

&#x20;             string name = "gagan";





&#x20;      system.out.println(name.lenght());



&#x20;     system.out.println(name.toUpperCase());

&#x20;            system.out.println(name.charAt(0));

&#x20;     }

&#x20; }



\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_



8\. wrapper class ( autoboxing \& unboxing )



public class wrapperExample {

&#x20;    public static void main(string\[] args) {

&#x20;         int a = 10;



&#x20;      //autoboxing

&#x20;      integer obj = a;



&#x20;     //unboxing

&#x20;     integer b =obj;



&#x20;      system.out.println(a);

&#x20;      system.out.println(obj);

&#x20;      system.out.println(b);



&#x20;      }

&#x20;  }





\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_



**9. interface implementation** 





interface Animal{

&#x20; void sound();

}



class dog implement animal {

&#x20;      public void sount() {

&#x20;         system.out.println(" dog barks");

&#x20;        }



&#x20;   public static  void main (string\[] args) {

&#x20;       dog d = new dog();

&#x20;       d.sound();

&#x20;     }

&#x20; }







\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_





**10. interface extending interface**





&#x20;interface A {

&#x20;    void methodA ();

}



interface B extands A {

&#x20;     void method();

}



class demo elements B {

&#x20;    public void methodA() {

&#x20;       system.out.println("method A");

&#x20;  }

&#x20; 

&#x20;  public  void methodB() {

&#x20;    system.out.println(" method B ");

&#x20;  }





public static void main(string\[] args) {

&#x20;      demo d = new demo();

&#x20;      d.methodA();

&#x20;      d.methodB();



&#x20;    }

&#x20;}







\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

&#x20;   





