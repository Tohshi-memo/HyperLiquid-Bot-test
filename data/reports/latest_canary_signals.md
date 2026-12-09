# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T12:52:28.388061+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.35` - Polymarket crypto volume is unusually high.
- 4h_commodity_crypto_divergence: score `2.0027` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `1.8076` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_crypto_metal_divergence: score `1.6206` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0044` n `13`; crypto_alt avg `0.6297` n `240`; crypto_major avg `0.7694` n `8`; equity avg `0.314` n `169`; fx avg `0.002` n `6`; index avg `0.0285` n `27`; metal avg `0.0422` n `21`; unknown avg `0.9235` n `1274`
- 1h: commodity avg `-0.0385` n `13`; crypto_alt avg `0.9848` n `240`; crypto_major avg `1.6524` n `8`; equity avg `0.8782` n `169`; fx avg `0.0219` n `6`; index avg `0.0759` n `27`; metal avg `0.0318` n `21`; unknown avg `1.1395` n `1244`
- 4h: commodity avg `-0.1663` n `13`; crypto_alt avg `0.5694` n `240`; crypto_major avg `1.8364` n `8`; equity avg `0.6852` n `169`; fx avg `0.0487` n `6`; index avg `0.0697` n `27`; metal avg `0.0288` n `21`; unknown avg `21.959` n `1222`
- 24h: commodity avg `-0.2975` n `13`; crypto_alt avg `-0.8519` n `240`; crypto_major avg `2.274` n `8`; equity avg `-1.0287` n `169`; fx avg `0.2062` n `6`; index avg `-0.0667` n `27`; metal avg `0.1354` n `21`; unknown avg `0.7034` n `1084`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1858`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1219`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0987`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0904`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0879`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0795`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0717`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0703`, n `668`, weak_sample_signal
