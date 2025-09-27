
# .oorth Domain Registration Guide

## Contract Addresses
- ENS Registry: 0x0eDC5c309C341CBb248ff4578018230BaCB589B1
- Base Registrar (.oorth): 0xFb183Fe46135335e165335D0443286Ad6b651324
- Reverse Registrar: 0x6177195438740cb0B394E125B1bA2dd56490a918

## Registration Process

1. **Check if domain is available:**
   ```javascript
   const available = await baseRegistrar.available(ethers.keccak256(ethers.toUtf8Bytes('mydomain')));
   ```

2. **Register domain (requires controller access):**
   ```javascript
   const label = ethers.keccak256(ethers.toUtf8Bytes('mydomain'));
   const duration = 365 * 24 * 60 * 60; // 1 year
   await baseRegistrar.register(label, ownerAddress, duration);
   ```

3. **Verify registration:**
   ```javascript
   const domainNode = ethers.namehash('mydomain.oorth');
   const owner = await registry.owner(domainNode);
   ```

## Registered Domains
- test.oorth
- demo.oorth  
- example.oorth
- alice.oorth

All domains are registered to: 0x3E2AA6Bc40400e74224353ee1e804313BB9144F4
