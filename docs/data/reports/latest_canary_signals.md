# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T11:37:35.923111+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0106` n `13`; crypto_alt avg `-0.0844` n `240`; crypto_major avg `-0.0824` n `8`; equity avg `0.1496` n `168`; fx avg `0.0057` n `6`; index avg `0.0278` n `27`; metal avg `0.0182` n `21`; unknown avg `0.5075` n `1265`
- 1h: commodity avg `-0.0186` n `13`; crypto_alt avg `0.0163` n `240`; crypto_major avg `0.1867` n `8`; equity avg `0.1904` n `168`; fx avg `0.0194` n `6`; index avg `0.0288` n `27`; metal avg `0.0529` n `21`; unknown avg `85.1983` n `1213`
- 4h: commodity avg `0.1217` n `13`; crypto_alt avg `0.0825` n `240`; crypto_major avg `-0.3343` n `8`; equity avg `0.0355` n `168`; fx avg `0.0865` n `6`; index avg `0.0104` n `27`; metal avg `0.2142` n `21`; unknown avg `86.4329` n `1197`
- 24h: commodity avg `1.254` n `13`; crypto_alt avg `-1.2198` n `240`; crypto_major avg `-1.9491` n `8`; equity avg `-1.2266` n `168`; fx avg `0.0357` n `6`; index avg `-0.0623` n `27`; metal avg `-0.1916` n `21`; unknown avg `4.1619` n `1100`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.104`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.077`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0689`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0685`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.068`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0677`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0637`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0603`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0561`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0511`, n `668`, weak_sample_signal
