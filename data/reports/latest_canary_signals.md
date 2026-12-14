# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T03:07:31.192139+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0142` n `13`; crypto_alt avg `-0.1581` n `240`; crypto_major avg `-0.3215` n `8`; equity avg `-0.3071` n `169`; fx avg `0.0033` n `6`; index avg `-0.0341` n `27`; metal avg `-0.0251` n `21`; unknown avg `0.4159` n `1263`
- 1h: commodity avg `0.0564` n `13`; crypto_alt avg `0.9565` n `240`; crypto_major avg `0.8758` n `8`; equity avg `0.3463` n `169`; fx avg `0.0114` n `6`; index avg `0.0219` n `27`; metal avg `0.0738` n `21`; unknown avg `1.0583` n `1261`
- 4h: commodity avg `0.2115` n `13`; crypto_alt avg `0.7867` n `240`; crypto_major avg `-0.1883` n `8`; equity avg `-0.4176` n `169`; fx avg `-0.0997` n `6`; index avg `-0.02` n `27`; metal avg `-0.2211` n `21`; unknown avg `4.9239` n `1235`
- 24h: commodity avg `0.1536` n `13`; crypto_alt avg `0.0942` n `240`; crypto_major avg `-0.0014` n `8`; equity avg `-0.4601` n `169`; fx avg `-0.0755` n `6`; index avg `-0.0039` n `27`; metal avg `-0.2385` n `21`; unknown avg `0.294` n `1036`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1543`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.144`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1243`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1152`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1077`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1069`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1032`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0981`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0946`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.092`, n `668`, weak_sample_signal
