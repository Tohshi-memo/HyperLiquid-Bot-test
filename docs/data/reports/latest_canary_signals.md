# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T10:22:31.287061+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0025` n `13`; crypto_alt avg `-0.1989` n `240`; crypto_major avg `-0.1707` n `8`; equity avg `-0.0191` n `170`; fx avg `-0.0046` n `6`; index avg `0.0016` n `27`; metal avg `-0.0021` n `21`; unknown avg `0.0721` n `1284`
- 1h: commodity avg `0.0081` n `13`; crypto_alt avg `-0.2739` n `240`; crypto_major avg `-0.1571` n `8`; equity avg `-0.0483` n `170`; fx avg `-0.0042` n `6`; index avg `0.0007` n `27`; metal avg `-0.003` n `21`; unknown avg `1.5794` n `1244`
- 4h: commodity avg `0.0039` n `13`; crypto_alt avg `0.2599` n `240`; crypto_major avg `0.1767` n `8`; equity avg `-0.0589` n `170`; fx avg `-0.0198` n `6`; index avg `0.0024` n `27`; metal avg `0.0113` n `21`; unknown avg `1.7682` n `1164`
- 24h: commodity avg `0.0961` n `13`; crypto_alt avg `4.5834` n `240`; crypto_major avg `6.2307` n `8`; equity avg `3.1036` n `170`; fx avg `-0.0871` n `6`; index avg `0.2208` n `27`; metal avg `0.3097` n `21`; unknown avg `15.4685` n `955`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1166`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.088`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0824`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0798`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.079`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0755`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0746`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0724`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0711`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0666`, n `668`, weak_sample_signal
