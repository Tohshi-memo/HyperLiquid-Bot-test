# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T17:22:31.598049+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0499` n `13`; crypto_alt avg `0.0012` n `240`; crypto_major avg `-0.0206` n `8`; equity avg `0.1632` n `206`; fx avg `-0.0002` n `6`; index avg `0.0282` n `27`; metal avg `0.0087` n `21`; unknown avg `0.0187` n `1509`
- 1h: commodity avg `-0.014` n `13`; crypto_alt avg `-0.2468` n `240`; crypto_major avg `-0.1762` n `8`; equity avg `0.0635` n `206`; fx avg `-0.0157` n `6`; index avg `0.0076` n `27`; metal avg `-0.0771` n `21`; unknown avg `111.6101` n `1467`
- 4h: commodity avg `-0.2766` n `13`; crypto_alt avg `-0.7045` n `240`; crypto_major avg `-0.6045` n `8`; equity avg `-1.1931` n `206`; fx avg `0.0102` n `6`; index avg `-0.1463` n `27`; metal avg `-0.0256` n `21`; unknown avg `119.3348` n `1450`
- 24h: commodity avg `-0.8549` n `13`; crypto_alt avg `1.0146` n `240`; crypto_major avg `-0.6444` n `8`; equity avg `-1.2004` n `206`; fx avg `-0.0894` n `6`; index avg `-0.1041` n `27`; metal avg `-0.4235` n `21`; unknown avg `0.5046` n `1070`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1745`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1617`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1269`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1185`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1184`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.105`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0949`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.0901`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0893`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0841`, n `668`, weak_sample_signal
