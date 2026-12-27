# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T01:22:34.061926+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0042` n `13`; crypto_alt avg `0.1389` n `240`; crypto_major avg `0.1725` n `8`; equity avg `0.0391` n `206`; fx avg `0.0008` n `6`; index avg `0.0005` n `27`; metal avg `-0.0004` n `21`; unknown avg `0.6346` n `1363`
- 1h: commodity avg `-0.0189` n `13`; crypto_alt avg `-0.2994` n `240`; crypto_major avg `-0.2187` n `8`; equity avg `-0.0305` n `206`; fx avg `0.0021` n `6`; index avg `0.0012` n `27`; metal avg `0.0056` n `21`; unknown avg `0.8658` n `1343`
- 4h: commodity avg `-0.0418` n `13`; crypto_alt avg `-0.1133` n `240`; crypto_major avg `-0.0675` n `8`; equity avg `0.0888` n `206`; fx avg `-0.0162` n `6`; index avg `0.0039` n `27`; metal avg `0.0012` n `21`; unknown avg `42.3247` n `1313`
- 24h: commodity avg `-0.0971` n `13`; crypto_alt avg `-1.7422` n `240`; crypto_major avg `-1.353` n `8`; equity avg `0.3423` n `203`; fx avg `-0.0065` n `6`; index avg `-0.0078` n `27`; metal avg `0.0211` n `21`; unknown avg `102.1252` n `1073`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1152`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1072`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0971`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0912`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0892`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0874`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0844`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0839`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0792`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.077`, n `668`, weak_sample_signal
