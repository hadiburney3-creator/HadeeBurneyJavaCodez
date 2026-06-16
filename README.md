import java.util.Scanner;

public class MagicSquare {

    public static void main(String[] args) {

        int a[][] = new int[3][3], f = 0, sum = 0, sumM = 0, sumC = 0, sumR = 0, i, j;
        Scanner sc = new Scanner(System.in);

        for (i = 0; i < 3; i++) {
            for (j = 0; j < 3; j++) {
                System.out.print("Enter Number [" + i + "] [" + j + "]: ");
                a[i][j] = sc.nextInt();
            }
        }

        System.out.println("\nThe Matrix is....");
        for (i = 0; i < 3; i++) {
            for (j = 0; j < 3; j++) {
                System.out.print(a[i][j] + "\t"); 
            }
            System.out.println();
        }

        for (i = 0; i < 3; i++) {
            for (j = 0; j < 3; j++) {
                if (i == j) {
                    sum = sum + a[i][j];
                }
                if (i + j == 3 - 1) {
                    sumM = sumM + a[i][j];
                }
            }
        }

        if (sum != sumM) {
            f = 1;
        } else {
            for (i = 0; i < 3; i++) {
                sumC = 0;
                sumR = 0;
                for (j = 0; j < 3; j++) {
                    sumC = sumC + a[i][j];
                    sumR = sumR + a[j][i];
                }
                if (sumC != sum || sumR != sum) {
                    f = 1;
                    break;
                }
            }
        }

        System.out.println();
        if (f == 0) {
            System.out.println("This Matrix is Magic Square Matrix.");
        } else {
            System.out.println("The Matrix isn't a Magic Square Matrix.");
        }
    }
}
