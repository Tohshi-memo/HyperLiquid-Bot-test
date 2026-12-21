# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T14:22:54.610678+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0227` n `13`; crypto_alt avg `0.0937` n `240`; crypto_major avg `0.2241` n `8`; equity avg `0.1833` n `186`; fx avg `-0.0034` n `6`; index avg `0.016` n `27`; metal avg `-0.0414` n `21`; unknown avg `0.2488` n `1289`
- 1h: commodity avg `0.1748` n `13`; crypto_alt avg `-0.2022` n `240`; crypto_major avg `0.2069` n `8`; equity avg `0.1713` n `186`; fx avg `0.022` n `6`; index avg `-0.0313` n `27`; metal avg `-0.1071` n `21`; unknown avg `0.0859` n `1271`
- 4h: commodity avg `0.4375` n `13`; crypto_alt avg `-0.6488` n `240`; crypto_major avg `-0.1879` n `8`; equity avg `-0.4559` n `186`; fx avg `0.0486` n `6`; index avg `-0.0638` n `27`; metal avg `-0.1798` n `21`; unknown avg `0.3353` n `1237`
- 24h: commodity avg `0.2013` n `13`; crypto_alt avg `-3.7388` n `240`; crypto_major avg `-2.6573` n `8`; equity avg `0.8167` n `186`; fx avg `-0.0593` n `6`; index avg `0.0594` n `27`; metal avg `-0.2267` n `21`; unknown avg `-0.5515` n `861`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1236`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.089`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.073`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0728`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0715`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0675`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0581`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0571`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0567`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0562`, n `668`, weak_sample_signal
