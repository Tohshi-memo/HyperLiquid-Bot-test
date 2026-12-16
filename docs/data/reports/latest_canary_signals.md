# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T22:22:28.948571+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0107` n `13`; crypto_alt avg `0.272` n `240`; crypto_major avg `0.1574` n `8`; equity avg `0.0958` n `170`; fx avg `0.0056` n `6`; index avg `0.0118` n `27`; metal avg `0.0101` n `21`; unknown avg `-0.1018` n `1280`
- 1h: commodity avg `0.0596` n `13`; crypto_alt avg `0.4881` n `240`; crypto_major avg `0.3962` n `8`; equity avg `0.2149` n `170`; fx avg `0.0097` n `6`; index avg `0.03` n `27`; metal avg `0.0248` n `21`; unknown avg `132.6474` n `1250`
- 4h: commodity avg `0.1709` n `13`; crypto_alt avg `1.386` n `240`; crypto_major avg `1.8878` n `8`; equity avg `2.1764` n `170`; fx avg `0.0188` n `6`; index avg `0.2099` n `27`; metal avg `0.4082` n `21`; unknown avg `3.8023` n `1204`
- 24h: commodity avg `0.9034` n `13`; crypto_alt avg `-0.5497` n `240`; crypto_major avg `-2.0868` n `8`; equity avg `3.4989` n `170`; fx avg `-0.0048` n `6`; index avg `0.3798` n `27`; metal avg `-0.2679` n `21`; unknown avg `3.6413` n `1133`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1557`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0834`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0723`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0682`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0614`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0554`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0553`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0485`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0451`, n `668`, weak_sample_signal
