# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T12:22:30.630625+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0216` n `13`; crypto_alt avg `0.1575` n `240`; crypto_major avg `0.22` n `8`; equity avg `0.3055` n `168`; fx avg `-0.0072` n `6`; index avg `0.0305` n `27`; metal avg `0.0316` n `21`; unknown avg `1.7272` n `1265`
- 1h: commodity avg `0.0743` n `13`; crypto_alt avg `0.4693` n `240`; crypto_major avg `0.4983` n `8`; equity avg `0.6966` n `168`; fx avg `-0.0093` n `6`; index avg `0.0769` n `27`; metal avg `0.0966` n `21`; unknown avg `43.5676` n `1253`
- 4h: commodity avg `0.1149` n `13`; crypto_alt avg `0.1234` n `240`; crypto_major avg `-0.3666` n `8`; equity avg `0.3131` n `168`; fx avg `0.0653` n `6`; index avg `0.0366` n `27`; metal avg `0.1828` n `21`; unknown avg `146.0362` n `1207`
- 24h: commodity avg `1.1284` n `13`; crypto_alt avg `-0.7567` n `240`; crypto_major avg `-1.3413` n `8`; equity avg `-0.6973` n `168`; fx avg `0.0385` n `6`; index avg `-0.0041` n `27`; metal avg `-0.0964` n `21`; unknown avg `3.9681` n `1100`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1058`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0841`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0762`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0756`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0712`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0692`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.066`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0641`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0604`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0527`, n `668`, weak_sample_signal
