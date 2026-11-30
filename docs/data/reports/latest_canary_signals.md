# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T22:37:30.470828+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1331` n `13`; crypto_alt avg `-0.0643` n `239`; crypto_major avg `-0.0863` n `8`; equity avg `0.0242` n `168`; fx avg `-0.001` n `6`; index avg `0.0031` n `27`; metal avg `-0.0049` n `21`; unknown avg `-0.0242` n `1265`
- 1h: commodity avg `0.0568` n `13`; crypto_alt avg `0.7289` n `239`; crypto_major avg `0.8032` n `8`; equity avg `0.1613` n `168`; fx avg `0.0211` n `6`; index avg `0.0092` n `27`; metal avg `0.0076` n `21`; unknown avg `1.9744` n `1255`
- 4h: commodity avg `-0.0729` n `13`; crypto_alt avg `1.0714` n `239`; crypto_major avg `1.3415` n `8`; equity avg `0.2258` n `168`; fx avg `0.0096` n `6`; index avg `-0.0231` n `27`; metal avg `-0.0637` n `21`; unknown avg `173.7178` n `1203`
- 24h: commodity avg `-0.3086` n `13`; crypto_alt avg `1.7774` n `239`; crypto_major avg `1.4368` n `8`; equity avg `2.9662` n `168`; fx avg `-0.2884` n `6`; index avg `0.2863` n `27`; metal avg `-0.3593` n `21`; unknown avg `248.7439` n `1043`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1041`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0809`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0801`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0736`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0689`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0636`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0633`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0537`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.047`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0441`, n `668`, weak_sample_signal
