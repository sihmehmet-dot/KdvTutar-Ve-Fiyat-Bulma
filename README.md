# KdvTutar-Ve-Fiyat-Bulma
import java.util.Scanner;
public class kdvOrani {
    static void main(String[] args) {
        double tutar,kdvOrani,kdvliTutar,kdvsizTutar,kdvTutar;
        Scanner input = new Scanner(System.in);
        System.out.print("Lütfen fiyatı Giriniz : ");
        tutar = input.nextDouble();
        kdvOrani = 0.18;
        kdvTutar = kdvOrani*tutar;
        kdvliTutar = kdvTutar+tutar;
            System.out.println("KDV Tutar : "+ kdvTutar + " TL");
            System.out.println("Kdvli Tutar : "+ kdvliTutar + " TL");
            System.out.println("Kdvli Orani: "+ kdvOrani + " TL");

    }
}
