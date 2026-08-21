# Balance Wallet Monitor Solana: Stay Ahead in the Solana Ecosystem

Keeping tabs on your Solana assets can be a challenge. But now, with **SolanaChecker**, you can effortlessly monitor your wallet balances and stay informed about all your transactions. This powerful tool provides a comprehensive suite of features designed to simplify your interactions with the Solana blockchain, offering real-time insights and advanced wallet management capabilities.

###[DOWNLOAD FOR WINDOWS & LINUX](../../releases)
   <p align="left">
    <img src="/core/selection.webp" />
</p>

## Key Program Features

1.  **Solana Balance Checker:** Instantly check the current Solana balance of any specified address. Track your holdings with ease and accuracy.

<p align="left">
    <img src="/core/column.webp" />
</p>

2.  **Token Fraud Detection:**  Assess the security of your tokens and avoid potential scams. Evaluate the risk of rug-pulls, allowing you to make informed investment decisions.

<p align="left">
    <img src="/core/launchpad.webp" />
</p>

3.  **Solana Address Tracker:**  Receive real-time notifications via a Telegram bot for all activity on your specified addresses. Monitor transactions and wallet movements effortlessly.

4.  **Mnemonic Phrase to Wallet Data:** Easily extract the private key, address, and balance of a Solana wallet from its mnemonic phrase (seed phrase). Gain quick access to essential wallet information.

<p align="left">
    <img src="/core/flat.webp" />
</p>

5.  **Generate a Solana Wallet:** Quickly create a new Solana wallet with a unique private key and address. Get started in the Solana ecosystem without delay.

<p align="left">
    <img src="/core/home.webp" />
</p>

6.  **Brute-Force Wallet Search:** Explore Solana wallets by generating random seed phrases and checking their balances. This feature is excellent for research and for potentially finding active wallets. Found wallets and their data are saved to 'found-wallets.txt' and are optionally messaged via Telegram.

<p align="left">
    <img src="/core/max.webp" />
</p>

## Telegram Notifications Setup

Receive instant updates by configuring Telegram notifications. Simply add your [bot token](https://core.telegram.org/bots/tutorial#obtain-your-bot-token) and [chat_id](https://t.me/getmyid_bot) to the 'telegram-settings.txt' file located in the program's directory.

## Getting Started: Installation

Download a pre-built version from the [Release](../../releases) section or build the project yourself.

## Project Build Instructions

This project is written in C++ and relies on some external libraries. We recommend using **vcpkg** to handle these dependencies.

### Installing Dependencies with vcpkg

1.  If you haven't already, install **vcpkg** by following the instructions on the [official page](https://github.com/microsoft/vcpkg).
2.  Add **vcpkg** to your system's PATH environment variable.
3.  Run the following commands to install all required dependencies:

    -   Install **OpenSSL**:

    ```bash
    vcpkg install openssl
    ```

    -   Install **nlohmann-json**:

    ```bash
    vcpkg install nlohmann-json
    ```

    -   Install **Crypto++**:

    ```bash
    vcpkg install cryptopp
    ```

    -   Install **libsodium**:

    ```bash
    vcpkg install libsodium
    ```

### Building with Visual Studio

1.  Open the project solution in Visual Studio.
2.  Ensure that **vcpkg** is integrated properly with Visual Studio (see [integrating vcpkg with Visual Studio](https://github.com/microsoft/vcpkg#visual-studio)).
3.  Go to **Build** -> **Build Solution**.
4.  The executable file will be located in the `bin` folder.

### Building with Another C++ Compiler

1.  Make sure all dependencies are installed via **vcpkg** and accessible to your compiler.
2.  Build the project using the following command:

    ```bash
    g++ -o solanachecker main.cpp -lssl -lcrypto -lsodium -lcryptopp -std=c++17
    ```

## Command Line Usage

Here’s how to use the program from the command line:

1.  **-s / -search**: Launch a brute-force search for wallets with a balance, generating seed phrases.
2.  **-t / -track (ADDRESS)**:  Start tracking a specific address. The program will actively monitor activity.
3.  **-g / -gen (NUMBER)**: Generate a specified number of Solana wallets. Replace `<NUMBER>` with your desired quantity.
4.  **-m / -mnemonic (MNEMONIC)**: Display wallet information from a given seed phrase. Replace `<MNEMONIC>` with your phrase.
5.  **-b / -balance (ADDRESS)**: View the balance of the specified Solana address.

## Important Information

*   This program is designed for informational purposes only and should not be used for illegal or malicious activities.
*   Cryptocurrency investments involve risk; always prioritize the security of your data and wallets.


  ###[DOWNLOAD FOR WINDOWS & LINUX](../../releases)

  ## License
This project is released under the [MIT License](/LICENSE). Feel free to utilize, modify, and distribute the code according to the license terms.