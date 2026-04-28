# Internet-shop-console-
Жоба туралы  Бұл жоба — Java бағдарламалау тілінде жасалған консольдік интернет-дүкен моделі. Жоба барысында пайдаланушы тауарларды қарап, оларды себетке қосып, сатып алу процесін орындай алады.  Жоба объектіге бағытталған бағдарламалау (OOP) принциптеріне негізделген және бірнеше кластар арқылы ұйымдастырылған.
import java.util.ArrayList;
import java.util.Scanner;

// Product класы
class Product {
    String name;
    double price;
    int quantity;

    Product(String name, double price, int quantity) {
        this.name = name;
        this.price = price;
        this.quantity = quantity;
    }

    void display() {
        System.out.println(name + " | Бағасы: " + price + " | Саны: " + quantity);
    }
}

// Cart класы
class Cart {
    ArrayList<Product> products = new ArrayList<>();

    void addProduct(Product product) {
        products.add(product);
        System.out.println(product.name + " себетке қосылды.");
    }

    void showCart() {
        if (products.isEmpty()) {
            System.out.println("Себет бос.");
            return;
        }

        System.out.println("\nСебет:");
        for (Product p : products) {
            p.display();
        }
    }

    double getTotalPrice() {
        double total = 0;
        for (Product p : products) {
            total += p.price * p.quantity;
        }
        return total;
    }
}

// User класы
class User {
    String name;
    Cart cart;

    User(String name) {
        this.name = name;
        this.cart = new Cart();
    }

    void addToCart(Product product) {
        cart.addProduct(product);
    }

    void checkout() {
        System.out.println("\nСатып алу:");
        cart.showCart();
        System.out.println("Жалпы сумма: " + cart.getTotalPrice());
        System.out.println("Сатып алу сәтті аяқталды!");
    }
}

// Main класс
public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        // Тауарлар
        Product p1 = new Product("Телефон", 300000, 1);
        Product p2 = new Product("Ноутбук", 500000, 1);
        Product p3 = new Product("Құлаққап", 20000, 1);

        User user = new User("Пайдаланушы");

        while (true) {
            System.out.println("\n===== Интернет-дүкен =====");
            System.out.println("1 - Тауарларды көру");
            System.out.println("2 - Себетке қосу");
            System.out.println("3 - Себетті көру");
            System.out.println("4 - Сатып алу");
            System.out.println("0 - Шығу");
            System.out.print("Таңдау: ");

            int choice = sc.nextInt();

            switch (choice) {
                case 1:
                    System.out.println("\nТауарлар:");
                    System.out.println("1. "); p1.display();
                    System.out.println("2. "); p2.display();
                    System.out.println("3. "); p3.display();
                    break;

                case 2:
                    System.out.println("Қай тауарды қосасыз? (1-3): ");
                    int n = sc.nextInt();

                    if (n == 1) user.addToCart(p1);
                    else if (n == 2) user.addToCart(p2);
                    else if (n == 3) user.addToCart(p3);
                    else System.out.println("Қате таңдау!");
                    break;

                case 3:
                    user.cart.showCart();
                    break;

                case 4:
                    user.checkout();
                    break;

                case 0:
                    System.out.println("Бағдарлама тоқтатылды.");
                    return;

                default:
                    System.out.println("Қате таңдау!");
            }
        }
    }
}
