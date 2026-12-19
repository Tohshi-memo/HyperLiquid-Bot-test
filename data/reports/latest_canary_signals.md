# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T15:22:30.152556+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0014` n `13`; crypto_alt avg `0.0417` n `240`; crypto_major avg `-0.0287` n `8`; equity avg `-0.0029` n `170`; fx avg `-0.0007` n `6`; index avg `-0.0015` n `27`; metal avg `-0.004` n `21`; unknown avg `0.4855` n `1290`
- 1h: commodity avg `-0.0043` n `13`; crypto_alt avg `0.0386` n `240`; crypto_major avg `0.0986` n `8`; equity avg `-0.0077` n `170`; fx avg `0.0027` n `6`; index avg `-0.0009` n `27`; metal avg `0.0018` n `21`; unknown avg `0.3656` n `1268`
- 4h: commodity avg `0.0129` n `13`; crypto_alt avg `-0.1572` n `240`; crypto_major avg `-0.0953` n `8`; equity avg `-0.0186` n `170`; fx avg `0.0065` n `6`; index avg `-0.0014` n `27`; metal avg `-0.0069` n `21`; unknown avg `0.8647` n `1260`
- 24h: commodity avg `-0.2346` n `13`; crypto_alt avg `3.6612` n `240`; crypto_major avg `4.8678` n `8`; equity avg `2.2371` n `170`; fx avg `0.0034` n `6`; index avg `0.1762` n `27`; metal avg `0.2257` n `21`; unknown avg `9.1338` n `955`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1146`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0874`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0802`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0788`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0758`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0729`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0729`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0685`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.067`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0666`, n `668`, weak_sample_signal
