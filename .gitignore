#include <iostream>
#include <string>
using namespace std;

int main()
{
    int choice;
    int quantity;
    int price = 0;
    int valid = 0;
    int subtotal;
    int discount;
    int totalPay;
    int repeat;
    string itemName = "";

    do
    {
        valid = 0;
        price = 0;

        cout << "=============================================" << endl;
        cout << "         DIGITAL CORNER                      " << endl;
        cout << "      Electronic & Gaming Shop               " << endl;
        cout << "=============================================" << endl;
        cout << "   Get 15% OFF for purchases of Rp100.000+   " << endl;
        cout << "=============================================" << endl;

        while (valid == 0)
        {
            cout << endl;
            cout << "--------------- PRODUCT LIST ----------------" << endl;
            cout << " 1. Wireless Headset       Rp150.000" << endl;
            cout << " 2. Mechanical Keyboard    Rp250.000" << endl;
            cout << " 3. Gaming Mouse           Rp120.000" << endl;
            cout << "--------------- BUNDLE DEALS ----------------" << endl;
            cout << " 4. Gaming Starter Pack    Rp250.000" << endl;
            cout << "    (Wireless Headset + Gaming Mouse)" << endl;
            cout << " 5. Complete Gaming Pack   Rp450.000" << endl;
            cout << "    (Headset + Keyboard + Mouse)" << endl;
            cout << "---------------------------------------------" << endl;
            cout << "Choose an item (1-5): ";
            cin >> choice;

            switch (choice)
            {
            case 1:
                itemName = "Wireless Headset";
                price = 150000;
                valid = 1;
                break;
            case 2:
                itemName = "Mechanical Keyboard";
                price = 250000;
                valid = 1;
                break;
            case 3:
                itemName = "Gaming Mouse";
                price = 120000;
                valid = 1;
                break;
            case 4:
                itemName = "Gaming Starter Pack";
                price = 250000;
                valid = 1;
                break;
            case 5:
                itemName = "Complete Gaming Pack";
                price = 450000;
                valid = 1;
                break;
            default:
                cout << endl;
                cout << ">> Invalid choice! Please pick 1 to 5." << endl;
            }
        }

        quantity = 0;
        while (quantity < 1)
        {
            cout << "Enter quantity: ";
            cin >> quantity;

            switch (quantity < 1)
            {
            case 1:
                cout << ">> Quantity must be at least 1!" << endl;
                break;
            }
        }

        subtotal = price * quantity;

        switch (subtotal >= 100000)
        {
        case 1:
            discount = subtotal * 15 / 100;
            break;
        default:
            discount = 0;
        }

        totalPay = subtotal - discount;

        cout << endl;
        cout << "=============================================" << endl;
        cout << "               PURCHASE RECEIPT              " << endl;
        cout << "=============================================" << endl;
        cout << "Item           : " << itemName << endl;
        cout << "Price per item : Rp" << price << endl;
        cout << "Quantity       : " << quantity << endl;
        cout << "---------------------------------------------" << endl;
        cout << "Total (before discount) : Rp" << subtotal << endl;
        cout << "Discount (15%)          : Rp" << discount << endl;
        cout << "---------------------------------------------" << endl;
        cout << "TOTAL PAYMENT           : Rp" << totalPay << endl;
        cout << "=============================================" << endl;

        cout << endl;
        cout << "Would you like to buy again?" << endl;
        cout << "1. Yes" << endl;
        cout << "2. No" << endl;
        cout << "Choose (1-2): ";
        cin >> repeat;

        while (repeat != 1 && repeat != 2)
        {
            cout << ">> Invalid choice! Please pick 1 or 2." << endl;
            cout << "Choose (1-2): ";
            cin >> repeat;
        }

    } while (repeat == 1);

    cout << endl;
    cout << "=============================================" << endl;
    cout << "  Thank you for shopping at Digital Corner!  " << endl;
    cout << "        Happy gaming, see you again!         " << endl;
    cout << "=============================================" << endl;

    return 0;
}
