# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T12:37:28.600072+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `4.1807` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `4.1328` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `3.4617` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_commodity_crypto_divergence: score `2.4111` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_metal_divergence: score `2.4088` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_crypto_equity_divergence: score `2.1495` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0052` n `13`; crypto_alt avg `1.0957` n `240`; crypto_major avg `2.0817` n `8`; equity avg `0.3133` n `169`; fx avg `0.0021` n `6`; index avg `0.0204` n `27`; metal avg `0.0073` n `21`; unknown avg `165.2472` n `1271`
- 1h: commodity avg `0.0115` n `13`; crypto_alt avg `1.4635` n `240`; crypto_major avg `2.4226` n `8`; equity avg `0.2731` n `169`; fx avg `0.0057` n `6`; index avg `0.018` n `27`; metal avg `0.0138` n `21`; unknown avg `0.9693` n `1241`
- 4h: commodity avg `-0.0086` n `13`; crypto_alt avg `3.3308` n `240`; crypto_major avg `4.1721` n `8`; equity avg `0.7104` n `169`; fx avg `-0.0204` n `6`; index avg `0.0626` n `27`; metal avg `0.0393` n `21`; unknown avg `221.1129` n `1185`
- 24h: commodity avg `0.0733` n `13`; crypto_alt avg `7.1898` n `240`; crypto_major avg `8.44` n `8`; equity avg `1.4765` n `169`; fx avg `0.0526` n `6`; index avg `0.0341` n `27`; metal avg `0.1032` n `21`; unknown avg `69.0568` n `1075`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1386`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.107`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1035`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0996`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.096`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0936`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.09`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0844`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0842`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0711`, n `668`, weak_sample_signal
