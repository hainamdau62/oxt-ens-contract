# ENS Contracts for .oorth Domain

This is a customized version of the ENS (Ethereum Name Service) contracts, modified to use the `.oorth` top-level domain instead of `.eth`.

## 🚀 Key Changes

### Modified Contracts
- **BaseRegistrarImplementation**: Updated comments to reference `.oorth` instead of `.eth`
- **ETHRegistrarController**: Changed domain concatenation from `.eth` to `.oorth`
- **NameWrapper**: Updated all documentation and comments to reference `.oorth` domains

### Updated Deployment Scripts
All deployment scripts in the `deploy/` directory have been updated to use `namehash('oorth')` instead of `namehash('eth')`:
- `deploy/ethregistrar/00_deploy_base_registrar_implementation.ts`
- `deploy/ethregistrar/03_deploy_wrapped_eth_registrar_controller.ts`
- `deploy/ethregistrar/04_deploy_eth_registrar_controller.ts`
- `deploy/ethregistrar/05_deploy_static_bulk_renewal.ts`
- `deploy/wrapper/01_deploy_name_wrapper.ts`
- `deploy/resolvers/00_deploy_public_resolver.ts`

## 🌐 Deployed on Oorth Network

### Network Details
- **Network Name**: Oorth
- **RPC URL**: https://rpc-data.oorthnexus.xyz
- **Chain ID**: 982025
- **Block Explorer**: https://explorer.oorthnexus.xyz

### Contract Addresses
- **ENS Registry**: `0x0eDC5c309C341CBb248ff4578018230BaCB589B1`
- **Base Registrar (.oorth)**: `0xFb183Fe46135335e165335D0443286Ad6b651324`
- **Reverse Registrar**: `0x6177195438740cb0B394E125B1bA2dd56490a918`
- **Price Oracle**: `0x3eDA186A22Aef62FFAB0CD873EeBd343fb037af0`

## 📋 Registered Test Domains
- `test.oorth`
- `demo.oorth`
- `example.oorth`
- `alice.oorth`

## 🛠️ Usage

### Domain Registration
```javascript
import { ethers } from 'ethers';

// Setup
const provider = new ethers.JsonRpcProvider('https://rpc-data.oorthnexus.xyz');
const wallet = new ethers.Wallet('YOUR_PRIVATE_KEY', provider);

// Base Registrar contract
const baseRegistrar = new ethers.Contract(
  '0xFb183Fe46135335e165335D0443286Ad6b651324',
  [
    'function available(bytes32 label) view returns (bool)',
    'function register(bytes32 label, address owner, uint256 duration)',
    'function nameExpires(bytes32 label) view returns (uint256)',
    'function addController(address controller)',
    'function controllers(address) view returns (bool)'
  ],
  wallet
);

// Register a domain
async function registerDomain(domainName, ownerAddress, durationInSeconds) {
  const label = ethers.keccak256(ethers.toUtf8Bytes(domainName));
  
  // Check availability
  const available = await baseRegistrar.available(label);
  if (!available) {
    throw new Error('Domain not available');
  }
  
  // Register domain
  const tx = await baseRegistrar.register(label, ownerAddress, durationInSeconds);
  await tx.wait();
  
  console.log(`${domainName}.oorth registered successfully!`);
}

// Usage
const oneYear = 365 * 24 * 60 * 60; // 1 year in seconds
await registerDomain('mydomain', wallet.address, oneYear);
```

### Domain Verification
```javascript
// ENS Registry contract
const registry = new ethers.Contract(
  '0x0eDC5c309C341CBb248ff4578018230BaCB589B1',
  ['function owner(bytes32 node) view returns (address)'],
  provider
);

// Check domain ownership
const domainNode = ethers.namehash('mydomain.oorth');
const owner = await registry.owner(domainNode);
console.log(`Owner of mydomain.oorth: ${owner}`);
```

## 🔧 Development

### Compile Contracts
```bash
npm install
npx hardhat compile
```

### Deploy to Oorth Network
The contracts are already deployed. See `oorth-ens-deployment.json` for deployment details.

### Run Tests
```bash
npm test
```

## 📁 Files Structure

### Key Files
- `oorth-ens-deployment.json` - Deployment information
- `OORTH-DOMAIN-GUIDE.md` - Detailed registration guide
- `hardhat.config.ts` - Network configuration (includes Oorth network)

### Modified Contracts
- `contracts/ethregistrar/BaseRegistrarImplementation.sol`
- `contracts/ethregistrar/ETHRegistrarController.sol`
- `contracts/wrapper/NameWrapper.sol`

## 🎯 Features

- ✅ Complete ENS infrastructure for `.oorth` domains
- ✅ Domain registration and management
- ✅ Reverse resolution support
- ✅ Name wrapper functionality
- ✅ Price oracle integration
- ✅ Controller-based access control

## 📄 License

MIT License - see original ENS contracts license

## 🤝 Contributing

This is a customized fork of the original ENS contracts. For the original project, see: https://github.com/ensdomains/ens-contracts

---

**Note**: This implementation uses `.oorth` as the top-level domain instead of `.eth`. All functionality remains the same, but domains are registered under the `.oorth` namespace.