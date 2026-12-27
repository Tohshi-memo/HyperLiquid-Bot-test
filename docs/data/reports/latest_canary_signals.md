# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T05:52:48.707096+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0004` n `13`; crypto_alt avg `0.0193` n `240`; crypto_major avg `-0.0749` n `8`; equity avg `-0.0187` n `206`; fx avg `0.0065` n `6`; index avg `-0.001` n `27`; metal avg `0.0011` n `21`; unknown avg `-0.0029` n `1369`
- 1h: commodity avg `0.0036` n `13`; crypto_alt avg `0.1108` n `240`; crypto_major avg `0.0015` n `8`; equity avg `-0.0329` n `206`; fx avg `0.0269` n `6`; index avg `-0.0043` n `27`; metal avg `0.0074` n `21`; unknown avg `13.1257` n `1351`
- 4h: commodity avg `-0.016` n `13`; crypto_alt avg `0.0221` n `240`; crypto_major avg `-0.0986` n `8`; equity avg `0.0254` n `206`; fx avg `0.0002` n `6`; index avg `-0.0058` n `27`; metal avg `0.0246` n `21`; unknown avg `134.4805` n `1213`
- 24h: commodity avg `-0.0936` n `13`; crypto_alt avg `-0.7404` n `240`; crypto_major avg `0.1461` n `8`; equity avg `0.4507` n `203`; fx avg `-0.0168` n `6`; index avg `-0.0075` n `27`; metal avg `0.0522` n `21`; unknown avg `159.5187` n `1021`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1164`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0956`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0943`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.09`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0896`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0892`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0863`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0831`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0797`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0795`, n `668`, weak_sample_signal
