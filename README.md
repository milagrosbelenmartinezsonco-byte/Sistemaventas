# Sistemaventas
Ejercicio 04 Sistema ventas.java
import java.util.Scanner;

public class SistemaVentas {
    public static void main(String[] args) {

 Scanner teclado = new Scanner(System.in);

  int venta, total = 0;
        int mayor = 0, menor = 0;
        int cantidad = 0;

  System.out.print("Venta: ");
   venta = teclado.nextInt();

   if (venta != 0) {
            mayor = venta;
            menor = venta;
        }

   while (venta != 0) {

   cantidad++;
     total += venta;

  if (venta > mayor) {
     mayor = venta;
            }

  if (venta < menor) {
    menor = venta;
            }

  System.out.print("Venta: ");
       venta = teclado.nextInt();
        }

   if (cantidad > 0) {
            double promedio = (double) total / cantidad;

System.out.println("\nCantidad de ventas: " + cantidad);
            System.out.println("Venta mayor: " + mayor);
            System.out.println("Venta menor: " + menor);
            System.out.println("Total vendido: " + total);
            System.out.println("Promedio: " + promedio);
        } else {
            System.out.println("No se registraron ventas.");
        }

  teclado.close();
    }
}
