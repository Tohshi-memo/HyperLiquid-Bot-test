# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T17:52:28.323520+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.1747` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `1.9553` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0594` n `13`; crypto_alt avg `0.0024` n `240`; crypto_major avg `-0.0382` n `8`; equity avg `0.0457` n `170`; fx avg `-0.0033` n `6`; index avg `0.0032` n `27`; metal avg `0.0456` n `21`; unknown avg `0.4209` n `1274`
- 1h: commodity avg `-0.052` n `13`; crypto_alt avg `0.7387` n `240`; crypto_major avg `0.8371` n `8`; equity avg `0.0471` n `170`; fx avg `-0.0336` n `6`; index avg `0.0325` n `27`; metal avg `0.2177` n `21`; unknown avg `0.7138` n `1254`
- 4h: commodity avg `-0.025` n `13`; crypto_alt avg `2.0598` n `240`; crypto_major avg `2.1497` n `8`; equity avg `2.5006` n `170`; fx avg `0.0036` n `6`; index avg `0.338` n `27`; metal avg `0.1944` n `21`; unknown avg `-0.0323` n `1238`
- 24h: commodity avg `0.3262` n `13`; crypto_alt avg `7.4256` n `240`; crypto_major avg `7.9155` n `8`; equity avg `6.714` n `170`; fx avg `-0.1404` n `6`; index avg `0.624` n `27`; metal avg `1.0792` n `21`; unknown avg `7.9729` n `1092`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1913`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1842`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1746`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1675`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1652`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1528`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0716`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.065`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0606`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.058`, n `668`, weak_sample_signal
