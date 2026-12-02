# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T19:22:31.226116+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0344` n `13`; crypto_alt avg `0.0859` n `240`; crypto_major avg `0.2175` n `8`; equity avg `-0.0571` n `168`; fx avg `-0.0028` n `6`; index avg `-0.0088` n `27`; metal avg `0.0338` n `21`; unknown avg `1.7293` n `1265`
- 1h: commodity avg `0.202` n `13`; crypto_alt avg `0.1842` n `240`; crypto_major avg `0.4084` n `8`; equity avg `0.0963` n `168`; fx avg `-0.0238` n `6`; index avg `-0.0111` n `27`; metal avg `0.0357` n `21`; unknown avg `43.0226` n `1235`
- 4h: commodity avg `-0.1012` n `13`; crypto_alt avg `0.0137` n `240`; crypto_major avg `0.4812` n `8`; equity avg `1.1058` n `168`; fx avg `-0.0655` n `6`; index avg `0.0746` n `27`; metal avg `0.1502` n `21`; unknown avg `44.1045` n `1213`
- 24h: commodity avg `0.2459` n `13`; crypto_alt avg `-1.1169` n `240`; crypto_major avg `-1.3012` n `8`; equity avg `-0.2799` n `168`; fx avg `-0.0746` n `6`; index avg `-0.0058` n `27`; metal avg `0.7741` n `21`; unknown avg `5.4389` n `1094`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0801`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0753`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0714`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0651`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0627`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0597`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.057`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0504`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0502`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0501`, n `668`, weak_sample_signal
