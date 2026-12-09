# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T14:07:39.701122+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.5` - Polymarket crypto volume is unusually high.
- 4h_crypto_metal_divergence: score `2.3103` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.1703` - Commodity perps and crypto are moving differently; check macro-linked stress.

## Class Returns

- 15m: commodity avg `0.0809` n `13`; crypto_alt avg `0.0249` n `240`; crypto_major avg `-0.0101` n `8`; equity avg `-0.0374` n `169`; fx avg `0.0002` n `6`; index avg `-0.0067` n `27`; metal avg `-0.0159` n `21`; unknown avg `0.7025` n `1276`
- 1h: commodity avg `0.1748` n `13`; crypto_alt avg `0.0066` n `240`; crypto_major avg `0.1749` n `8`; equity avg `0.2213` n `169`; fx avg `0.0165` n `6`; index avg `0.0237` n `27`; metal avg `0.1244` n `21`; unknown avg `1.722` n `1262`
- 4h: commodity avg `0.198` n `13`; crypto_alt avg `1.1389` n `240`; crypto_major avg `2.3683` n `8`; equity avg `1.3182` n `169`; fx avg `0.0521` n `6`; index avg `0.1017` n `27`; metal avg `0.058` n `21`; unknown avg `2.2176` n `1238`
- 24h: commodity avg `-0.1505` n `13`; crypto_alt avg `-0.6963` n `240`; crypto_major avg `2.9878` n `8`; equity avg `0.0206` n `169`; fx avg `0.1926` n `6`; index avg `0.0328` n `27`; metal avg `0.1683` n `21`; unknown avg `1.4512` n `1080`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1854`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1455`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1008`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.094`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0938`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0923`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0919`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0805`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0792`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0762`, n `668`, weak_sample_signal
