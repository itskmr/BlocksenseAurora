# BlockSense - Aurora Testnet Edition

A comprehensive blockchain development platform powered by AI, now configured for Aurora Testnet.

## 🌟 Features

- **🧠 AI-Powered Smart Contract Analysis** - Uses Google Gemini AI for detailed contract explanations
- **🤖 EVM Chatbot** - Natural language interface for blockchain operations
- **📦 Smart Contract Deployment & Interaction** - Deploy and interact with contracts on Aurora Testnet
- **✅ Contract Verification** - Submit contracts for verification on AuroraScan
- **🌐 BlockDAG Visualization** - Interactive blockchain visualization
- **🔗 Multi-Wallet Support** - MetaMask and private key wallet integration

## 🚀 Quick Start

### Prerequisites
- Python 3.7+
- Google Gemini API Key (free)
- Aurora Testnet RPC access

### Installation

1. **Clone and Install Dependencies**
```bash
cd BlockSense
pip install -r requirements.txt
```

2. **Set Up Environment Variables**
```bash
# Copy the sample environment file
cp env_sample.txt .env

# Edit .env with your API keys
# Required: GEMINI_API_KEY
# Optional: AURORA_API_KEY (for contract verification)
```

3. **Get API Keys**
   - **Gemini API**: Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
   - **Aurora API**: Visit [AuroraScan Testnet](https://testnet.aurorascan.dev/) (optional)

4. **Run the Application**
```bash
python main.py
```

5. **Access the Web Interface**
   Open your browser and navigate to `http://localhost:5000`

## 🌐 Aurora Testnet Configuration

### Network Details
- **RPC URL**: `https://testnet.aurora.dev`
- **Chain ID**: `1313161555`
- **Currency**: ETH
- **Block Explorer**: [testnet.aurorascan.dev](https://testnet.aurorascan.dev/)
- **Faucet**: [testnet.aurora.dev/faucet](https://testnet.aurora.dev/faucet)

### MetaMask Setup
1. Open MetaMask
2. Click "Add Network"
3. Enter these details:
   - **Network Name**: Aurora Testnet
   - **RPC URL**: `https://testnet.aurora.dev`
   - **Chain ID**: `1313161555`
   - **Currency Symbol**: ETH
   - **Block Explorer**: `https://testnet.aurorascan.dev/`

### Get Testnet ETH
Visit the [Aurora Testnet Faucet](https://testnet.aurora.dev/faucet) to get free testnet ETH for development.

## 📖 Usage

### 1. Connect Your Wallet
- Click "Connect Wallet" in the top-right corner
- Choose between MetaMask or Private Key wallet
- For private key: Use Aurora Testnet RPC URL

### 2. Analyze Smart Contracts
- Paste your Solidity code in the "Explain Solidity Contract" section
- Get AI-powered line-by-line analysis

### 3. Use the EVM Chatbot
- Type natural language commands:
  - "transfer 0.1 ETH to 0x..."
  - "check balance"
  - "my balance"
  - Ask questions about Aurora blockchain

### 4. Deploy Contracts
- Enter ABI and bytecode
- Select your active wallet
- Deploy to Aurora Testnet

### 5. Verify Contracts
- Submit contracts for verification on AuroraScan
- Provide source code, contract name, and compiler version

## 🔧 Configuration

### Environment Variables
```env
# Required
GEMINI_API_KEY=your_gemini_api_key_here

# Optional (for contract verification)
AURORA_API_KEY=your_aurora_api_key_here
AURORA_API_BASE_URL=https://api.testnet.aurorascan.dev/api
```

### Alternative RPC URLs
- `https://testnet.aurora.dev`
- `https://rpc.testnet.aurora.dev`

## 🚀 Deployment

The application is configured for deployment on:
- **Render** (as indicated in Procfile)
- **Railway**
- **Heroku**

## ⚠️ Security Notes

- **Use testnet only** - Never use real private keys in production
- **API keys should be kept secure**
- **Current implementation sends private keys to backend (demo purposes only)**

## 🌟 Benefits of Aurora Testnet

- **Fast and Cheap**: Low transaction costs for testing
- **EVM Compatible**: Works with existing Ethereum tools
- **Scalable**: Built on NEAR Protocol
- **Developer Friendly**: Easy setup and testing environment

## 📚 Resources

- [Aurora Documentation](https://doc.aurora.dev/)
- [Aurora Testnet Faucet](https://testnet.aurora.dev/faucet)
- [AuroraScan Testnet](https://testnet.aurorascan.dev/)
- [Google Gemini API](https://makersuite.google.com/app/apikey)

---

**Live Demo**: https://blocksense.onrender.com
