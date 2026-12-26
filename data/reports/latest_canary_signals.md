# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T23:52:33.164087+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0105` n `13`; crypto_alt avg `-0.0156` n `240`; crypto_major avg `-0.0103` n `8`; equity avg `-0.0211` n `206`; fx avg `0.0067` n `6`; index avg `-0.0022` n `27`; metal avg `-0.0058` n `21`; unknown avg `1.2134` n `1371`
- 1h: commodity avg `-0.0391` n `13`; crypto_alt avg `0.1607` n `240`; crypto_major avg `0.1743` n `8`; equity avg `0.028` n `206`; fx avg `0.0095` n `6`; index avg `-0.0042` n `27`; metal avg `-0.003` n `21`; unknown avg `0.6254` n `1355`
- 4h: commodity avg `-0.048` n `13`; crypto_alt avg `-0.1608` n `240`; crypto_major avg `-0.3962` n `8`; equity avg `0.2068` n `206`; fx avg `0.0062` n `6`; index avg `-0.0027` n `27`; metal avg `-0.0063` n `21`; unknown avg `0.4633` n `1241`
- 24h: commodity avg `-0.1036` n `13`; crypto_alt avg `-1.0273` n `240`; crypto_major avg `-1.2628` n `8`; equity avg `0.169` n `203`; fx avg `0.0341` n `6`; index avg `-0.0162` n `27`; metal avg `-0.0432` n `21`; unknown avg `102.2778` n `1075`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1148`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0969`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.095`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0917`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0867`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0841`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0821`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0782`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0757`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0752`, n `668`, weak_sample_signal
