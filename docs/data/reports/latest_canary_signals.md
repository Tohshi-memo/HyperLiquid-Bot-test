# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T04:37:32.983685+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0267` n `13`; crypto_alt avg `-0.0894` n `240`; crypto_major avg `-0.036` n `8`; equity avg `0.0861` n `169`; fx avg `-0.0011` n `6`; index avg `0.0107` n `27`; metal avg `-0.0121` n `21`; unknown avg `0.1453` n `1276`
- 1h: commodity avg `0.0312` n `13`; crypto_alt avg `0.1783` n `240`; crypto_major avg `0.0256` n `8`; equity avg `0.1583` n `169`; fx avg `-0.005` n `6`; index avg `0.0125` n `27`; metal avg `0.0224` n `21`; unknown avg `0.1895` n `1250`
- 4h: commodity avg `-0.1625` n `13`; crypto_alt avg `0.1249` n `240`; crypto_major avg `-0.8532` n `8`; equity avg `-1.3857` n `169`; fx avg `0.0171` n `6`; index avg `-0.1018` n `27`; metal avg `-0.3768` n `21`; unknown avg `3.4181` n `1246`
- 24h: commodity avg `-0.271` n `13`; crypto_alt avg `1.6927` n `240`; crypto_major avg `2.7907` n `8`; equity avg `2.7845` n `169`; fx avg `0.0564` n `6`; index avg `0.1705` n `27`; metal avg `0.0475` n `21`; unknown avg `152.2413` n `1006`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1316`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1205`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1066`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0944`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0929`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0878`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0867`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0812`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0736`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0614`, n `668`, weak_sample_signal
