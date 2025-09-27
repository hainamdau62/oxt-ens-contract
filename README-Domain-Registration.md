# ENS Domain Registration on Oorth Network

## Overview
This setup provides a complete ENS (Ethereum Name Service) implementation on the Oorth private network with support for registering domains under the `avenbreaks` TLD.

## Deployed Contracts

| Contract | Address |
|----------|---------|
| **ENS Registry** | `0x675f74c1888eBdfE0f3437C295E28cd11808Dc33` |
| **Base Registrar Implementation** | `0x9C9dfb90167B7563EFd87dCDf2d1f40FA14A15a3` |
| **Reverse Registrar** | `0x3cfb0243C906873D49b1B2B9BEfc9A4B9607f29C` |
| **Price Oracle (Dummy)** | `0xEbfb04176513C79D8D2b05D6DEF0426336bbf23d` |

## Network Configuration
- **Network**: Oorth
- **RPC URL**: https://rpc-data.oorthnexus.xyz
- **Chain ID**: 982025
- **Block Explorer**: https://explorer.oorthnexus.xyz

## Available Domains
The following domains have been registered under the `avenbreaks` TLD:
- `test.avenbreaks`
- `demo.avenbreaks`
- `example.avenbreaks`
- `mytest.avenbreaks`
- `othertest.avenbreaks`

## Usage

### 1. Using the Registration Script
```bash
node register-domain.js
```

### 2. Custom Domain Registration
Use the provided `custom-domain-registration.js` file or integrate the following code:

```javascript
import { ethers } from 'ethers';

// Setup
const provider = new ethers.JsonRpcProvider('https://rpc-data.oorthnexus.xyz');
const wallet = new ethers.Wallet('YOUR_PRIVATE_KEY', provider);

// Registry contract
const registry = new ethers.Contract(
  '0x675f74c1888eBdfE0f3437C295E28cd11808Dc33',
  [
    'function owner(bytes32 node) view returns (address)',
    'function setSubnodeOwner(bytes32 node, bytes32 label, address owner) returns (bytes32)',
    'function resolver(bytes32 node) view returns (address)',
    'function setResolver(bytes32 node, address resolver)'
  ],
  wallet
);

// Register a domain
async function registerDomain(domainName, ownerAddress) {
  const avenbreaksNode = ethers.namehash('avenbreaks');
  const domainLabel = ethers.keccak256(ethers.toUtf8Bytes(domainName));
  
  const tx = await registry.setSubnodeOwner(avenbreaksNode, domainLabel, ownerAddress);
  await tx.wait();
  
  console.log(`Domain ${domainName}.avenbreaks registered to ${ownerAddress}`);
  return ethers.namehash(`${domainName}.avenbreaks`);
}

// Usage
await registerDomain('myname', '0x...');
```

### 3. Domain Verification
```javascript
// Check domain ownership
const domainNode = ethers.namehash('myname.avenbreaks');
const owner = await registry.owner(domainNode);
console.log(`Owner of myname.avenbreaks: ${owner}`);
```

## Key Features
- ✅ Complete ENS infrastructure deployed
- ✅ Custom `avenbreaks` TLD configured
- ✅ Domain registration functionality
- ✅ Ownership verification
- ✅ Duplicate registration protection
- ✅ Multi-owner support

## Files
- `register-domain.js` - Main registration script
- `custom-domain-registration.js` - Simplified registration function
- `oorth-deployment.json` - Contract addresses and deployment info

## Notes
- All domains are registered under the `avenbreaks` TLD
- The deployer address owns the TLD and can register domains
- Domains can be registered to any Ethereum address
- No resolver is set by default (resolver address is 0x0)
- Gas costs are minimal due to the test network setup

## Next Steps
To extend functionality, you could:
1. Deploy a PublicResolver for address resolution
2. Set up reverse resolution
3. Implement domain expiration
4. Add pricing mechanisms
5. Create a web interface for registration