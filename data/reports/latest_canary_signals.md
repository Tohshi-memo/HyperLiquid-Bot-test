# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T23:07:46.954966+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `5.9728` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `5.8958` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `5.2082` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- polymarket_volume_spike: score `2.59` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.1646` n `13`; crypto_alt avg `-0.0773` n `240`; crypto_major avg `-0.0682` n `8`; equity avg `0.0492` n `188`; fx avg `0.0028` n `6`; index avg `0.0019` n `27`; metal avg `-0.0111` n `21`; unknown avg `4.8848` n `1354`
- 1h: commodity avg `-0.0213` n `13`; crypto_alt avg `0.0928` n `240`; crypto_major avg `0.1093` n `8`; equity avg `0.1055` n `188`; fx avg `-0.0009` n `6`; index avg `0.0057` n `27`; metal avg `-0.0098` n `21`; unknown avg `2.5054` n `1354`
- 4h: commodity avg `0.0401` n `13`; crypto_alt avg `4.5072` n `240`; crypto_major avg `6.0129` n `8`; equity avg `0.8047` n `188`; fx avg `-0.0127` n `6`; index avg `0.0484` n `27`; metal avg `0.1171` n `21`; unknown avg `10.6162` n `1188`
- 24h: commodity avg `0.6871` n `13`; crypto_alt avg `3.3452` n `240`; crypto_major avg `5.6607` n `8`; equity avg `-1.9432` n `188`; fx avg `0.0682` n `6`; index avg `-0.2027` n `27`; metal avg `-0.1709` n `21`; unknown avg `7.294` n `1022`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1344`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.128`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.126`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1125`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0815`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0758`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0734`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0733`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0731`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0723`, n `668`, weak_sample_signal
