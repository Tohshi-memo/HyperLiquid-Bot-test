# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T12:22:32.818479+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0289` n `13`; crypto_alt avg `0.1299` n `240`; crypto_major avg `-0.1088` n `8`; equity avg `-0.2084` n `186`; fx avg `0.0126` n `6`; index avg `-0.011` n `27`; metal avg `0.0014` n `21`; unknown avg `0.0536` n `1291`
- 1h: commodity avg `-0.0567` n `13`; crypto_alt avg `-0.2457` n `240`; crypto_major avg `-0.1786` n `8`; equity avg `-0.3917` n `186`; fx avg `0.0131` n `6`; index avg `-0.0074` n `27`; metal avg `-0.0522` n `21`; unknown avg `0.5846` n `1255`
- 4h: commodity avg `0.1156` n `13`; crypto_alt avg `-0.8972` n `240`; crypto_major avg `-0.6884` n `8`; equity avg `-0.585` n `186`; fx avg `0.0687` n `6`; index avg `0.0161` n `27`; metal avg `0.0313` n `21`; unknown avg `1.2485` n `1189`
- 24h: commodity avg `-0.0421` n `13`; crypto_alt avg `-2.9431` n `240`; crypto_major avg `-2.6562` n `8`; equity avg `0.6389` n `186`; fx avg `-0.097` n `6`; index avg `0.1045` n `27`; metal avg `-0.0536` n `21`; unknown avg `2.0499` n `863`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1193`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0873`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0705`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.068`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0679`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0672`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.056`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0556`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0534`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.053`, n `668`, weak_sample_signal
