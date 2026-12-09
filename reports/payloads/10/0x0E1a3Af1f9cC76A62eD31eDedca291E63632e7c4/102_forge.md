## Reserve changes

### Reserves altered

#### USDC ([0x0b2C639c533813f4Aa9D7837CAf62653d097Ff85](https://optimistic.etherscan.io/address/0x0b2C639c533813f4Aa9D7837CAf62653d097Ff85))

| description | value before | value after |
| --- | --- | --- |
| reserveFactor | 10 % [1000] | 15 % [1500] |


#### wstETH ([0x1F32b1c2345538c0c6f582fCB022739c4A194Ebb](https://optimistic.etherscan.io/address/0x1F32b1c2345538c0c6f582fCB022739c4A194Ebb))

| description | value before | value after |
| --- | --- | --- |
| reserveFactor | 5 % [500] | 100 % [10000] |


#### WETH ([0x4200000000000000000000000000000000000006](https://optimistic.etherscan.io/address/0x4200000000000000000000000000000000000006))

| description | value before | value after |
| --- | --- | --- |
| reserveFactor | 15 % [1500] | 20 % [2000] |


#### WBTC ([0x68f180fcCe6836688e9084f035309E29Bf0A2095](https://optimistic.etherscan.io/address/0x68f180fcCe6836688e9084f035309E29Bf0A2095))

| description | value before | value after |
| --- | --- | --- |
| reserveFactor | 50 % [5000] | 100 % [10000] |


#### USDT ([0x94b008aA00579c1307B0EF2c499aD98a8ce58e58](https://optimistic.etherscan.io/address/0x94b008aA00579c1307B0EF2c499aD98a8ce58e58))

| description | value before | value after |
| --- | --- | --- |
| reserveFactor | 10 % [1000] | 15 % [1500] |


## Raw diff

```json
{
  "reserves": {
    "0x0b2C639c533813f4Aa9D7837CAf62653d097Ff85": {
      "reserveFactor": {
        "from": 1000,
        "to": 1500
      }
    },
    "0x1F32b1c2345538c0c6f582fCB022739c4A194Ebb": {
      "reserveFactor": {
        "from": 500,
        "to": 10000
      }
    },
    "0x4200000000000000000000000000000000000006": {
      "reserveFactor": {
        "from": 1500,
        "to": 2000
      }
    },
    "0x68f180fcCe6836688e9084f035309E29Bf0A2095": {
      "reserveFactor": {
        "from": 5000,
        "to": 10000
      }
    },
    "0x94b008aA00579c1307B0EF2c499aD98a8ce58e58": {
      "reserveFactor": {
        "from": 1000,
        "to": 1500
      }
    }
  }
}
```
