# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T12:52:36.665423+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0303` n `13`; crypto_alt avg `-0.1084` n `240`; crypto_major avg `-0.1732` n `8`; equity avg `-0.0297` n `170`; fx avg `-0.0299` n `6`; index avg `0.0018` n `27`; metal avg `-0.0033` n `21`; unknown avg `0.1162` n `1279`
- 1h: commodity avg `-0.0582` n `13`; crypto_alt avg `0.1936` n `240`; crypto_major avg `0.0082` n `8`; equity avg `0.1475` n `170`; fx avg `-0.0241` n `6`; index avg `0.0104` n `27`; metal avg `0.0784` n `21`; unknown avg `0.0858` n `1251`
- 4h: commodity avg `0.0052` n `13`; crypto_alt avg `-0.2678` n `240`; crypto_major avg `-0.0032` n `8`; equity avg `0.4763` n `170`; fx avg `0.0027` n `6`; index avg `0.0394` n `27`; metal avg `-0.0876` n `21`; unknown avg `-0.1848` n `1233`
- 24h: commodity avg `-0.2724` n `13`; crypto_alt avg `0.3319` n `240`; crypto_major avg `-1.363` n `8`; equity avg `1.0502` n `170`; fx avg `0.069` n `6`; index avg `0.1894` n `27`; metal avg `-0.2905` n `21`; unknown avg `279.9735` n `1112`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1364`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1272`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.126`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0938`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0932`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0834`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.081`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0806`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0795`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0763`, n `668`, weak_sample_signal
