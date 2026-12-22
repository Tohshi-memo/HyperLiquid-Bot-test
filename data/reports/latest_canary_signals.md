# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T21:08:21.224378+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `4.3091` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `4.259` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `3.2975` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_commodity_crypto_divergence: score `3.0215` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_metal_divergence: score `2.9448` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_crypto_equity_divergence: score `2.5041` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0003` n `13`; crypto_alt avg `0.2773` n `240`; crypto_major avg `0.5971` n `8`; equity avg `0.2769` n `188`; fx avg `-0.0074` n `6`; index avg `0.0243` n `27`; metal avg `0.0055` n `21`; unknown avg `16.8412` n `1208`
- 1h: commodity avg `-0.0048` n `13`; crypto_alt avg `1.9372` n `240`; crypto_major avg `3.0167` n `8`; equity avg `0.5126` n `188`; fx avg `-0.0101` n `6`; index avg `0.0444` n `27`; metal avg `0.0719` n `21`; unknown avg `7.8434` n `1212`
- 4h: commodity avg `0.0098` n `13`; crypto_alt avg `2.8936` n `240`; crypto_major avg `4.3189` n `8`; equity avg `1.0214` n `188`; fx avg `0.0043` n `6`; index avg `0.0939` n `27`; metal avg `0.0599` n `21`; unknown avg `9.0234` n `1200`
- 24h: commodity avg `0.7191` n `13`; crypto_alt avg `1.609` n `240`; crypto_major avg `4.1174` n `8`; equity avg `-2.3017` n `188`; fx avg `0.0708` n `6`; index avg `-0.1955` n `27`; metal avg `-0.2083` n `21`; unknown avg `3.489` n `1016`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1314`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1237`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1179`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0745`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0712`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0693`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.069`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0682`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0659`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0658`, n `668`, weak_sample_signal
