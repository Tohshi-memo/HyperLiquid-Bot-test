# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T08:22:30.194279+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0657` n `13`; crypto_alt avg `-0.0228` n `240`; crypto_major avg `-0.1661` n `8`; equity avg `-0.1739` n `188`; fx avg `-0.0124` n `6`; index avg `-0.0158` n `27`; metal avg `-0.0238` n `21`; unknown avg `0.1158` n `1374`
- 1h: commodity avg `-0.0875` n `13`; crypto_alt avg `0.0371` n `240`; crypto_major avg `-0.206` n `8`; equity avg `-0.0166` n `188`; fx avg `-0.0239` n `6`; index avg `-0.0007` n `27`; metal avg `0.0203` n `21`; unknown avg `1.3897` n `1320`
- 4h: commodity avg `-0.3042` n `13`; crypto_alt avg `0.3097` n `240`; crypto_major avg `0.4573` n `8`; equity avg `0.456` n `188`; fx avg `0.0031` n `6`; index avg `0.0444` n `27`; metal avg `0.0843` n `21`; unknown avg `1.6477` n `1288`
- 24h: commodity avg `-0.0542` n `13`; crypto_alt avg `2.0302` n `240`; crypto_major avg `3.6679` n `8`; equity avg `-0.2999` n `188`; fx avg `-0.0621` n `6`; index avg `0.0218` n `27`; metal avg `0.0309` n `21`; unknown avg `4.5209` n `1026`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1553`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1023`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0824`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0789`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0778`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.071`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0666`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0664`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.062`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0567`, n `668`, weak_sample_signal
