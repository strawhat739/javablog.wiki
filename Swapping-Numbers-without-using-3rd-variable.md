import java.io.*; <br>
class swapper{    <br>
   public static void main(String args[])<br>
   {<br>
     int a,b;
     Scanner sc = new Scanner(System.in);<br>
     System.out.println("enter number 1");<br>
     a=sc.nextInt();<br>
     System.out.println("enter number 2");<br>
     b=sc.nextInt();<br>
     a=a+b;<br>
     b=a-b;<br>
     a=a-b;<br>
     System.out.println("enter number 1"+a);<br>
     System.out.println("enter number 2"+b);<br>
    }<br>
}<br>