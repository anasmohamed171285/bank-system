/*
    Simple Banking System
    --------------------------
    A simple C++ console application (OOP) for basic banking operations.

    Features:
      1. Deposit
      2. Withdraw
      3. Display Account Info
      4. Exit

    Compile:
      g++ -std=c++17 -o bank BankingSystem.cpp
    Run:
      ./bank
*/

#include <iostream>
#include <string>
#include <limits>
#include <iomanip>

using namespace std;

// ------------------------------------------------------------
// Class: Account
// Represents a single bank account with holder name, account number,
// and balance. Handles deposit/withdraw logic and validation.
// ------------------------------------------------------------
class Account {
private:
    string holderName;
    string accountNumber;
    double balance;

public:
    Account(const string& holderName, const string& accountNumber, double initialBalance = 0.0)
        : holderName(holderName), accountNumber(accountNumber), balance(initialBalance) {}

    string getHolderName() const { return holderName; }
    string getAccountNumber() const { return accountNumber; }
    double getBalance() const { return balance; }

    // Returns true if deposit succeeded
    bool deposit(double amount) {
        if (amount <= 0) return false;
        balance += amount;
        return true;
    }

    // Returns true if withdrawal succeeded (sufficient funds)
    bool withdraw(double amount) {
        if (amount <= 0) return false;
        if (amount > balance) return false; // insufficient funds
        balance -= amount;
        return true;
    }

    void display() const {
        cout << fixed << setprecision(2);
        cout << "\n================ Account Information ================\n";
        cout << "Account Holder : " << holderName << endl;
        cout << "Account Number : " << accountNumber << endl;
        cout << "Current Balance: $" << balance << endl;
        cout << "=======================================================\n";
    }
};

// ------------------------------------------------------------
// Helper: Safely read a positive double amount from the user
// ------------------------------------------------------------
double readAmount(const string& prompt) {
    double amount;
    while (true) {
        cout << prompt;
        if (!(cin >> amount)) {
            cin.clear();
            cin.ignore(numeric_limits<streamsize>::max(), '\n');
            cout << "Invalid input. Please enter a numeric amount.\n";
            continue;
        }
        cin.ignore(numeric_limits<streamsize>::max(), '\n');

        if (amount <= 0) {
            cout << "Amount must be greater than zero. Try again.\n";
            continue;
        }
        return amount;
    }
}

// ------------------------------------------------------------
// Helper: Display the main menu
// ------------------------------------------------------------
void displayMenu() {
    cout << "\n============= Banking System Menu =============\n";
    cout << "1. Deposit\n";
    cout << "2. Withdraw\n";
    cout << "3. Display Account Info\n";
    cout << "4. Exit\n";
    cout << "=================================================\n";
    cout << "Enter your choice: ";
}

// ------------------------------------------------------------
// Main Program
// ------------------------------------------------------------
int main() {
    cout << "Welcome to the Simple Banking System!\n";

    // Initial account setup
    string holderName, accountNumber;
    cout << "Enter account holder's name: ";
    getline(cin, holderName);
    if (holderName.empty()) holderName = "Unknown";

    cout << "Enter account number: ";
    getline(cin, accountNumber);
    if (accountNumber.empty()) accountNumber = "0000";

    double initialBalance = readAmount("Enter initial deposit amount (or 0 to start with $0): ");
    // Allow 0 as a valid starting balance even though readAmount enforces > 0;
    // handle that case directly here for flexibility.
    Account account(holderName, accountNumber, 0.0);
    if (initialBalance > 0) {
        account.deposit(initialBalance);
    }

    cout << "\nAccount created successfully!\n";
    account.display();

    int choice;
    bool running = true;

    while (running) {
        displayMenu();

        if (!(cin >> choice)) {
            cin.clear();
            cin.ignore(numeric_limits<streamsize>::max(), '\n');
            cout << "Invalid input. Please enter a number between 1 and 4.\n";
            continue;
        }
        cin.ignore(numeric_limits<streamsize>::max(), '\n'); // clear leftover newline

        switch (choice) {
            case 1: { // Deposit
                double amount = readAmount("Enter amount to deposit: $");
                if (account.deposit(amount)) {
                    cout << fixed << setprecision(2);
                    cout << "Deposit successful! New balance: $" << account.getBalance() << endl;
                } else {
                    cout << "Deposit failed. Please enter a valid amount.\n";
                }
                break;
            }
            case 2: { // Withdraw
                double amount = readAmount("Enter amount to withdraw: $");
                if (account.withdraw(amount)) {
                    cout << fixed << setprecision(2);
                    cout << "Withdrawal successful! New balance: $" << account.getBalance() << endl;
                } else {
                    cout << "Error: Insufficient balance. Current balance: $"
                         << fixed << setprecision(2) << account.getBalance() << endl;
                }
                break;
            }
            case 3: // Display Account Info
                account.display();
                break;
            case 4: // Exit
                cout << "Thank you for using the Banking System. Goodbye!\n";
                running = false;
                break;
            default:
                cout << "Invalid choice. Please select an option between 1 and 4.\n";
        }
    }

    return 0;
}
