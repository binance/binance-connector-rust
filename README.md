# Binance Rust Connector

[![Build Status](https://img.shields.io/github/actions/workflow/status/binance/binance-connector-rust/ci.yaml)](https://github.com/binance/binance-connector-rust/actions)
[![Open Issues](https://img.shields.io/github/issues/binance/binance-connector-rust)](https://github.com/binance/binance-connector-rust/issues)
[![Crates.io](https://img.shields.io/crates/v/binance-sdk)](https://crates.io/crates/binance-sdk)
[![docs.rs](https://img.shields.io/docsrs/binance-sdk)](https://docs.rs/binance-sdk)
[![Dependency Status](https://deps.rs/repo/github/binance/binance-connector-rust/status.svg)](https://deps.rs/repo/github/binance/binance-connector-rust)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Official collection of auto-generated Rust SDK modules for Binance APIs.

## Migration Guide

If you're upgrading from the previous connector, refer to our [Migration Guide](./MIGRATION.md) for detailed steps on transitioning to the new modular structure. The legacy connector will still be available for a limited time. You can find the code for the old connector in the `legacy` branch.

## Prerequisites

Before using the connector, ensure you have:

* **Rust** (version 1.86.0 or later)
* **cargo** (comes with Rust)

Install or update Rust via [rustup](https://rustup.rs/):

```bash
rustup install 1.86.0
rustup default 1.86.0
```

## Available Modules

All connectors are bundled within the single `binance-sdk` crate. Enable only the modules you need by specifying feature flags. Available features are:

* [`algo`](./src/algo) – Algo Trading connector
* [`alpha`](./src/alpha) – Alpha connector
* [`c2c`](./src/c2c) – C2C connector
* [`cms`](./src/cms) – CMS (Announcements) connector
* [`convert`](./src/convert) – Convert connector
* [`copy_trading`](./src/copy_trading) – Copy Trading connector
* [`crypto_loan`](./src/crypto_loan) – Crypto Loan connector
* [`derivatives_trading_coin_futures`](./src/derivatives_trading_coin_futures) – Derivatives Trading (COIN-M Futures) connector
* [`derivatives_trading_options`](./src/derivatives_trading_options) – Derivatives Trading (Options) connector
* [`derivatives_trading_portfolio_margin`](./src/derivatives_trading_portfolio_margin) – Derivatives Trading (Portfolio Margin) connector
* [`derivatives_trading_portfolio_margin_pro`](./src/derivatives_trading_portfolio_margin_pro) – Derivatives Trading (Portfolio Margin Pro) connector
* [`derivatives_trading_usds_futures`](./src/derivatives_trading_usds_futures) – Derivatives Trading (USDS-M Futures) connector
* [`dual_investment`](./src/dual_investment) – Dual Investment connector
* [`fiat`](./src/fiat) – Fiat connector
* [`gift_card`](./src/gift_card) – Gift Card connector
* [`margin_trading`](./src/margin_trading) – Margin Trading connector
* [`mining`](./src/mining) – Mining connector
* [`pay`](./src/pay) – Pay connector
* [`rebate`](./src/rebate) – Rebate connector
* [`simple_earn`](./src/simple_earn) – Simple Earn connector
* [`spot`](./src/spot) – Spot Trading connector
* [`staking`](./src/staking) – Staking connector
* [`stock_options`](./src/stock_options) – Stock Options connector
* [`stocks`](./src/stocks) – Stocks connector
* [`sub_account`](./src/sub_account) – Sub Account connector
* [`vip_loan`](./src/vip_loan) – VIP Loan connector
* [`w3w_prediction`](./src/w3w_prediction) – W3W Prediction connector
* [`wallet`](./src/wallet) – Wallet connector

## Documentation

* **Crate documentation:** [docs.rs/binance_sdk](https://docs.rs/binance_sdk)
* **Official Binance API docs:** [Binance API Documentation](https://developers.binance.com)

## Installation

Add `binance-sdk` to your `Cargo.toml`, enabling only the features you need. For example, to include `Spot` and `USDS-M Futures` modules:

```toml
[dependencies]
binance-sdk = { version = "81.2.0", features = ["derivatives_trading_usds_futures", "spot"] }
```

If you require all available connectors:

```toml
[dependencies]
binance-sdk = { version = "81.2.0", features = ["all"] }
```

## TLS Backend Selection

This library supports **OpenSSL** (default) and two **Rustls** backends (`ring` and `aws-lc-rs`). Exactly one TLS feature may be enabled.

**Default (OpenSSL):** Standard installation uses OpenSSL. This requires OpenSSL development headers to be installed on your system.

```toml
[dependencies]
binance-sdk = { version = "81.2.0", features = ["spot"] }
```

**Using Rustls (Pure Rust):** To use rustls (useful for cross-compilation or avoiding C-dependencies), you must disable default features and enable rustls-tls.

Note: Private key signing features currently require the openssl-tls feature.

```toml
[dependencies]
binance-sdk = { version = "81.2.0", default-features = false, features = ["rustls-tls", "spot"] }
```

**Rustls with aws-lc-rs (post-quantum key exchange, no system OpenSSL):** `rustls-tls` uses the `ring` provider, which has no post-quantum key exchange. Enable `rustls-tls-aws-lc-rs` instead to use the `aws-lc-rs` provider (X25519MLKEM768). It cannot be combined with `rustls-tls` or `openssl-tls`.

```toml
[dependencies]
binance-sdk = { version = "81.2.0", default-features = false, features = ["rustls-tls-aws-lc-rs", "spot"] }
```

## Contributing

This repository contains auto-generated code using OpenAPI Generator. To contribute or request changes:

1. **Open a GitHub issue** to discuss new features, bugs, or enhancements.
2. **Fork the repository**, make your changes, and submit a pull request.
3. **Respect the code generation workflow** — manual edits to generated files will be overwritten.

Please ensure all new code is covered by existing or new tests. We follow [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/) for naming and documentation.

## Disclaimer

This SDK is provided by Binance on an "as is" and "as available" basis for use at your own risk. Binance makes no representations or warranties of any kind, whether express or implied, as to the operation of the SDK, its accuracy, reliability, completeness, or fitness for any particular purpose.

To the fullest extent permitted by law, Binance shall not be liable for any losses, damages, or expenses of any kind arising from or in connection with your use of, or inability to use, this SDK, including but not limited to any financial losses resulting from errors, bugs, interruptions, or inaccuracies in the SDK.

Your use of this SDK to access the Binance Platform is subject to the Binance API Key Terms and the Binance Terms of Use, which shall prevail in the event of any conflict with this disclaimer. You are solely responsible for any orders or transactions executed through the Binance Platform using this SDK.

This SDK is not intended to constitute investment advice or a recommendation to buy, sell, or hold any digital asset. You should independently evaluate and verify all information before acting.

- [Binance Terms of Use](https://www.binance.com/en/terms)
- [Binance API Key Terms](https://www.binance.com/en/about-legal/terms-binance-api)

## License

This project is licensed under the MIT License. See the [LICENCE](./LICENCE) file for details.
