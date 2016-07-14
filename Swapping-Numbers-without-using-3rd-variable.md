import java.io.*;
class swapper{
   public static void main(String args[])
   {
     int a,b;
     Scanner sc = new Scanner(System.in);
     System.out.println("enter number 1");
     a=sc.nextInt();
     System.out.println("enter number 2");
     b=sc.nextInt();
     a=a+b;
     b=a-b;
     a=a-b;
     System.out.println("enter number 1"+a);
     System.out.println("enter number 2"+b);
    }
}