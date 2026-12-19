# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T00:07:56.956808+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0092` n `13`; crypto_alt avg `-0.0186` n `240`; crypto_major avg `0.1597` n `8`; equity avg `0.0397` n `170`; fx avg `0.0` n `6`; index avg `0.0001` n `27`; metal avg `-0.0059` n `21`; unknown avg `-0.0249` n `1247`
- 1h: commodity avg `0.0026` n `13`; crypto_alt avg `0.243` n `240`; crypto_major avg `0.3832` n `8`; equity avg `0.1042` n `170`; fx avg `-0.0031` n `6`; index avg `0.0066` n `27`; metal avg `0.0021` n `21`; unknown avg `0.302` n `1251`
- 4h: commodity avg `-0.0039` n `13`; crypto_alt avg `0.3915` n `240`; crypto_major avg `0.8982` n `8`; equity avg `0.7602` n `170`; fx avg `0.0243` n `6`; index avg `-0.0097` n `27`; metal avg `0.0292` n `21`; unknown avg `193.7902` n `1063`
- 24h: commodity avg `-0.0044` n `13`; crypto_alt avg `1.8023` n `240`; crypto_major avg `2.6386` n `8`; equity avg `3.2095` n `170`; fx avg `0.0421` n `6`; index avg `0.2976` n `27`; metal avg `-0.1584` n `21`; unknown avg `209.9825` n `963`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1203`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0849`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0827`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0823`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0821`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.082`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0769`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.073`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0703`, n `668`, weak_sample_signal
