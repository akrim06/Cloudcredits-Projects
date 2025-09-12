📘 Project Report: Currency Converter in Python
1. Introduction

In a globalized world, where international trade, travel, and online transactions are common, currency conversion plays an essential role. This project implements a Currency Converter using Python, which provides real-time conversion between different currencies by utilizing exchange rates from an external API. The project demonstrates how Python can be integrated with APIs to create practical applications for daily life.

2. Objectives

To design and implement a simple currency conversion system using Python.

To fetch and use real-time exchange rates from an API (e.g., ExchangeRate-API).

To perform accurate conversions between different world currencies.

To provide an interactive system for users to input amounts and currency types.

To demonstrate Python’s ability to handle API requests and process JSON data.

3. Tools and Technologies Used

Programming Language: Python 3

API Service: ExchangeRate-API (or similar currency exchange API)

Library: requests (for fetching exchange rate data)

Platform: Google Colab / Jupyter Notebook / Python IDE

4. Methodology

User Input: The system asks the user to enter an amount, source currency, and target currency.

API Call: A request is sent to the ExchangeRate-API to retrieve the latest exchange rates.

Processing: The exchange rate between the selected currencies is extracted from the API response.

Calculation: The entered amount is multiplied by the exchange rate to obtain the converted value.

Output: The converted amount is displayed to the user.

5. Program Flow (Workflow)

Start

Input amount and currency codes

Fetch exchange rates from API

Perform conversion using formula:

Converted Amount
=
Amount
×
Exchange Rate
Converted Amount=Amount×Exchange Rate

Display result

End

6. Sample Output
=== Currency Converter ===
Enter amount: 100
From currency (e.g., USD, INR, EUR): USD
To currency (e.g., USD, INR, EUR): INR
100 USD = 8350.50 INR

7. Applications

Useful for travelers to calculate expenses abroad.

Can be integrated into e-commerce platforms for multi-currency pricing.

Helpful for businesses involved in international trade.

A learning tool for students exploring Python, APIs, and real-world applications.

8. Conclusion

The Currency Converter project successfully demonstrates the integration of Python with a real-time API to perform accurate and efficient currency conversions. It highlights the importance of APIs in modern software development and provides a strong foundation for building more advanced financial applications. The project is simple, effective, and extendable, making it useful for both educational and practical purposes.
