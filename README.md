Exercício 1

import java.util.Scanner;

public class Exercicio01 {
   public static void main(String[] args) {
    Scanner scanner = new Scanner(System.in);

   double num1 , num2; 
   System.out.print("10");
   num1 = scanner.nextDouble();

   System.out.print("3")
   num2 = scanner.nextDouble();

   System.out.println("13.0" + 10 + 3));
   System.out.println("7.0" + 10 - 3));
   System.out.println("30" + 10 * 3));
   System.out.println("3.3333333333333335" + 10 / 3));

   scanner.close();
 }
 }



Exercício 2

package Atividade0;

import java.util.Scanner;

public class RestoDivisao {
    public static void main(String[] args) {

        Scanner entrada = new Scanner(System.in);

        System.out.print("17");
        int X = entrada.nextInt();

        System.out.print("5");
        int Y = entrada.nextInt();

        int resto = X % Y;

        System.out.println("O resto da divisão é: " 2 + resto);

        entrada.close();
    }
}



Exercício 3

import Java.util.Scanner;

public class Exercicio03 {
   public static void main(String[] args) {
   
    Scanner scanner = new Scanner(System.in);

    final double COTACAO = 4.95;

    System.out.print("200");
    double dolar = scanner.nextDouble();

    double reais = dolar * COTACAO;

    System.out.println("990" + reais);

    scanner.close();
  }
}



Exercício 4

import Java.util.Scanner;
import Java.text.DecimalFormat;

public class Exercicio04 {
  public static void main(String[] args) {
    Scanner scanner = new Scanner(System.in);

    System.out.print("2000");
    double salario = scanner.nextDouble();

    double novoSalario = salario * 1,07;

    DecimalFormat df = new DecimalFormat("2,000.00");


    System.out.println("2000" + df.format(2,000.00"));
    System.out.println("2140" + df.format(2,140.00"));

    scanner.close();
  }
}
