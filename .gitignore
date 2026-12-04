#include <iostream>
#include <iomanip>
#include <string>
using namespace std;

int main() {
    const double APPLE_PRICE = 45000;
    const double ORANGE_PRICE = 35000;
    const double DRAGON_PRICE = 40000;

    const double ECONOMY_APPLE = 82000;
    const double ECONOMY_ORANGE = 63000;
    const double ECONOMY_DRAGON = 72000;
    const double PREMIUM_APPLE = 205000;
    const double PREMIUM_ORANGE = 160000;
    const double PREMIUM_DRAGON = 182000;

    string itemName[20];
    string itemType[20];
    double itemKg[20];
    double itemPricePerKg[20];
    double itemSubtotal[20];
    int itemCount = 0;

    int menuChoice;
    int fruitChoice;
    int repeat;
    string fruitName;
    string packageType;
    double regularPrice, economyPrice, premiumPrice;
    double kg, pricePerKg, subtotal;
    double totalKg = 0;
    double totalPrice = 0;
    double discount = 0;
    double finalPay = 0;
    string discountText;

    cout << "\n";
    cout << "  *****************************************************\n";
    cout << "  *   @@   @@   @@   @@   @@   @@   @@   @@   @@   @@  *\n";
    cout << "  *                                                   *\n";
    cout << "  *          WELCOME TO  FRESH FRUIT MARKET           *\n";
    cout << "  *                                                   *\n";
    cout << "  *        ( )  ( )  ( )  Fresh Every Day!  ( )       *\n";
    cout << "  *     Apple  ~  Orange  ~  Dragon Fruit             *\n";
    cout << "  *                                                   *\n";
    cout << "  *   @@   @@   @@   @@   @@   @@   @@   @@   @@   @@  *\n";
    cout << "  *****************************************************\n";

    cout << fixed << setprecision(0);

    do {
        itemCount = 0;
        totalKg = 0;
        totalPrice = 0;
        discount = 0;
        finalPay = 0;

        do {
            cout << "\n  =====================================================\n";
            cout << "                    TODAY'S PRICE LIST\n";
            cout << "  =====================================================\n";
            cout << "   Apple ........... Rp45,000 per kg\n";
            cout << "   Orange .......... Rp35,000 per kg\n";
            cout << "   Dragon Fruit .... Rp40,000 per kg\n";
            cout << "  -----------------------------------------------------\n";
            cout << "   SPECIAL PACKAGES (you pick the fruit!)\n";
            cout << "   Economy (2 kg): Apple Rp82,000 | Orange Rp63,000\n";
            cout << "                   Dragon Fruit Rp72,000\n";
            cout << "   Premium (5 kg): Apple Rp205,000 | Orange Rp160,000\n";
            cout << "                   Dragon Fruit Rp182,000\n";
            cout << "  =====================================================\n";
            cout << "   BIG SALE: spend more than Rp100,000 = 15% OFF!\n";
            cout << "  =====================================================\n";

            cout << "\n  ----------------- MAIN MENU -----------------\n";
            cout << "   [1] Buy fruit by kg\n";
            cout << "   [2] Buy Economy Package (2 kg)\n";
            cout << "   [3] Buy Premium Package (5 kg)\n";
            cout << "   [4] Checkout and print receipt\n";
            cout << "  ---------------------------------------------\n";
            cout << "   Your choice: ";
            cin >> menuChoice;

            switch (menuChoice) {
                case 1:
                case 2:
                case 3:
                    do {
                        cout << "\n   ~~ Choose your fruit ~~\n";
                        cout << "   [1] Apple\n";
                        cout << "   [2] Orange\n";
                        cout << "   [3] Dragon Fruit\n";
                        cout << "   Fruit number: ";
                        cin >> fruitChoice;

                        switch (fruitChoice) {
                            case 1:
                                fruitName = "Apple";
                                regularPrice = APPLE_PRICE;
                                economyPrice = ECONOMY_APPLE;
                                premiumPrice = PREMIUM_APPLE;
                                break;
                            case 2:
                                fruitName = "Orange";
                                regularPrice = ORANGE_PRICE;
                                economyPrice = ECONOMY_ORANGE;
                                premiumPrice = PREMIUM_ORANGE;
                                break;
                            case 3:
                                fruitName = "Dragon Fruit";
                                regularPrice = DRAGON_PRICE;
                                economyPrice = ECONOMY_DRAGON;
                                premiumPrice = PREMIUM_DRAGON;
                                break;
                            default:
                                cout << "   Oops! Please choose 1, 2, or 3.\n";
                        }
                    } while (fruitChoice < 1 || fruitChoice > 3);

                    switch (menuChoice) {
                        case 1:
                            packageType = "Regular";
                            do {
                                cout << "   How many kg of " << fruitName << "? ";
                                cin >> kg;
                            } while (kg <= 0);
                            pricePerKg = regularPrice;
                            subtotal = kg * pricePerKg;
                            break;
                        case 2:
                            packageType = "Economy Package";
                            kg = 2;
                            subtotal = economyPrice;
                            pricePerKg = subtotal / kg;
                            break;
                        case 3:
                            packageType = "Premium Package";
                            kg = 5;
                            subtotal = premiumPrice;
                            pricePerKg = subtotal / kg;
                            break;
                    }

                    itemName[itemCount] = fruitName;
                    itemType[itemCount] = packageType;
                    itemKg[itemCount] = kg;
                    itemPricePerKg[itemCount] = pricePerKg;
                    itemSubtotal[itemCount] = subtotal;
                    itemCount++;

                    totalKg = totalKg + kg;
                    totalPrice = totalPrice + subtotal;

                    cout << "\n   >>> Added to basket: " << fruitName << " (" << packageType << ")\n";
                    cout << "   >>> Subtotal: Rp" << subtotal << "\n";
                    cout << "   >>> Basket total so far: Rp" << totalPrice << "\n";

                    switch (itemCount) {
                        case 20:
                            cout << "   Your basket is full! Going to checkout...\n";
                            menuChoice = 4;
                            break;
                    }
                    break;

                case 4:
                    switch (itemCount) {
                        case 0:
                            cout << "\n   Your basket is empty! Please buy something first :)\n";
                            menuChoice = 0;
                            break;
                    }
                    break;

                default:
                    cout << "\n   Oops! Please choose a number from 1 to 4.\n";
            }

        } while (menuChoice != 4);

        switch (totalPrice > 100000) {
            case 1:
                discount = totalPrice * 15 / 100;
                discountText = "Discount (15%)";
                break;
            case 0:
                discount = 0;
                discountText = "Discount (none)";
                break;
        }

        finalPay = totalPrice - discount;

        cout << "\n\n";
        cout << "  ####################################################################\n";
        cout << "  #                                                                  #\n";
        cout << "  #                       FRESH FRUIT MARKET                         #\n";
        cout << "  #                  Fresh Fruit, Happy Family!                      #\n";
        cout << "  #                                                                  #\n";
        cout << "  ####################################################################\n";
        cout << "   " << left << setw(14) << "FRUIT"
             << setw(18) << "PACKAGE TYPE"
             << setw(7) << "KG"
             << setw(13) << "PRICE/KG"
             << "SUBTOTAL\n";
        cout << "  --------------------------------------------------------------------\n";

        for (int i = 0; i < itemCount; i++) {
            cout << "   " << left << setw(14) << itemName[i]
                 << setw(18) << itemType[i]
                 << setw(7) << setprecision(1) << itemKg[i]
                 << setprecision(0)
                 << "Rp" << right << setw(9) << itemPricePerKg[i] << "  "
                 << "Rp" << setw(9) << itemSubtotal[i] << "\n";
        }

        cout << "  --------------------------------------------------------------------\n";
        cout << left << "   " << setw(34) << "Total weight"
             << setprecision(1) << totalKg << " kg\n" << setprecision(0);
        cout << "   " << setw(34) << "Original total price"
             << "Rp" << totalPrice << "\n";
        cout << "   " << setw(34) << discountText
             << "- Rp" << discount << "\n";
        cout << "  ====================================================================\n";
        cout << "   " << setw(34) << "FINAL PAYMENT"
             << "Rp" << finalPay << "\n";
        cout << "  ====================================================================\n";

        cout << "\n   Would you like to buy again?\n";
        cout << "   [1] Yes\n";
        cout << "   [2] No\n";
        cout << "   Your choice: ";
        cin >> repeat;

        while (repeat != 1 && repeat != 2) {
            cout << "   Oops! Please choose 1 or 2.\n";
            cout << "   Your choice: ";
            cin >> repeat;
        }

    } while (repeat == 1);

    cout << "\n";
    cout << "        Thank you for shopping at FRESH FRUIT MARKET!\n";
    cout << "           Eat fruit every day, stay healthy! :)\n";
    cout << "  ####################################################################\n\n";

    return 0;
}
