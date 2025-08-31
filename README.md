# 🚀 Solana Arbitrage Bot

A high-performance Solana arbitrage bot that automatically detects and executes profitable trading opportunities across different DEX routes using Jupiter aggregator and fast transaction submission methods.

## ✨ Features

- **Automated Arbitrage Detection**: Continuously monitors price differences between trading pairs
- **Jupiter Integration**: Uses Jupiter aggregator for optimal swap routes and best execution prices
- **Fast Transaction Submission**: Supports multiple fast transaction submission methods:
  - **Jito MEV**: Bundle transactions for faster processing and MEV protection
  - **Solayer**: High-speed transaction submission for competitive advantage
- **Smart Route Optimization**: Automatically finds the most profitable arbitrage paths
- **Real-time Monitoring**: Continuous operation with configurable delays
- **Token Management**: Automatic ATA (Associated Token Account) creation and cleanup
- **Slippage Protection**: Configurable slippage tolerance for safe trading

## 🏗️ Architecture

The bot operates on a continuous loop that:
1. Monitors price differences between USDC and target tokens
2. Calculates potential arbitrage opportunities
3. Executes trades when profit thresholds are met
4. Uses fast transaction submission for competitive advantage
5. Manages token accounts efficiently

## 📋 Prerequisites

- Node.js (v16 or higher)
- Solana CLI tools
- A Solana wallet with SOL for transaction fees
- USDC balance for trading

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone jupiter-arbitrage-bot-master
   cd jupiter-arbitrage-bot-master
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Set up environment variables**
   Create a `.env` file in the root directory:
   ```env
   PRIVATE_KEY=your_wallet_private_key_here
   MAINNET_RPC=your_mainnet_rpc_endpoint_here
   UPPER_AMOUNT_WITH_DECIMAL=1000000
   ```

## ⚙️ Configuration

### Environment Variables

- `PRIVATE_KEY`: Your Solana wallet private key (required)
- `MAINNET_RPC`: Mainnet RPC endpoint (required)
- `UPPER_AMOUNT_WITH_DECIMAL`: Minimum profit threshold in lamports (default: 0)

### Trading Parameters

The bot is currently configured to trade between:
- **Base Token**: USDC (`EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v`)
- **Target Token**: USDT (`Es9vMFrzaCERmJfrF4H2FYD4KCoNkY11McCe8BenwNYB`)
- **Trade Amount**: 5 USDC per trade (5,000,000 lamports)
- **Delay**: 500ms between trades

## 🎯 Usage

### Development Mode
```bash
npm run dev
# or
yarn dev
```

### Production Mode
```bash
npm start
# or
yarn start
```

## 🔧 Customization

### Changing Trading Pairs
Edit `src/index.ts` to modify the trading pairs:
```typescript
// Change the target token mint address
await getRoute(STABLE_COIN.usdc, "NEW_TOKEN_MINT_ADDRESS", 5_000_000);
```

### Adjusting Trade Amounts
Modify the amount parameter in the `getRoute` call:
```typescript
// Change from 5 USDC to 10 USDC
await getRoute(STABLE_COIN.usdc, "TOKEN_MINT", 10_000_000);
```

### Modifying Delay
Adjust the sleep duration in the main loop:
```typescript
await sleep(1000); // Change to 1 second delay
```

## 🛡️ Safety Features

- **Slippage Protection**: Configurable slippage tolerance
- **Profit Thresholds**: Minimum profit requirements before execution
- **Error Handling**: Graceful error handling with logging
- **Account Management**: Automatic cleanup of temporary token accounts

## 📊 Supported Networks

- **Mainnet**: Full production support
- **Devnet**: For testing (requires configuration changes)

## 🔗 Dependencies

- `@coral-xyz/anchor`: Solana program interaction
- `@solana/web3.js`: Solana blockchain interaction
- `@solana/spl-token`: Token program utilities
- `undici`: HTTP client for API calls
- `dotenv`: Environment variable management

## 📁 Project Structure

```
src/
├── config/           # Configuration files
├── constant/         # Constants and addresses
├── fast-landing-api/ # Fast transaction submission
├── module/           # Core bot modules
├── types/            # TypeScript type definitions
├── utils/            # Utility functions
└── index.ts          # Main bot entry point
```

## ⚠️ Important Notes

- **Private Key Security**: Never commit your private key to version control
- **Risk Management**: This bot involves real money trading - use at your own risk
- **Testing**: Always test on devnet before mainnet deployment
- **Monitoring**: Keep an eye on the bot's performance and adjust parameters as needed

## 🚨 Disclaimer

This software is for educational and research purposes. Trading cryptocurrencies involves substantial risk of loss and is not suitable for all investors. The value of cryptocurrencies can go down as well as up, and you may lose some or all of your investment. Past performance is not indicative of future results.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📞 Contact

For questions, support, or collaboration opportunities:

[![Telegram](https://img.shields.io/badge/Telegram-Contact%20Me-blue?style=for-the-badge&logo=telegram)](https://t.me/moooncity)

**Telegram**: [@moooncity](https://t.me/moooncity)

---

**Made with ❤️ for the Solana ecosystem**
