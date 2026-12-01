# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T07:52:27.415570+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0562` n `13`; crypto_alt avg `-0.0732` n `239`; crypto_major avg `-0.1606` n `8`; equity avg `0.1273` n `168`; fx avg `0.0152` n `6`; index avg `0.0176` n `27`; metal avg `0.0596` n `21`; unknown avg `0.1955` n `1267`
- 1h: commodity avg `-0.0743` n `13`; crypto_alt avg `0.145` n `239`; crypto_major avg `0.0942` n `8`; equity avg `0.2185` n `168`; fx avg `0.0226` n `6`; index avg `0.0226` n `27`; metal avg `0.0844` n `21`; unknown avg `20.0711` n `1261`
- 4h: commodity avg `0.0515` n `13`; crypto_alt avg `-0.4443` n `239`; crypto_major avg `-0.4095` n `8`; equity avg `-0.542` n `168`; fx avg `0.0645` n `6`; index avg `-0.0515` n `27`; metal avg `0.1899` n `21`; unknown avg `163.716` n `1229`
- 24h: commodity avg `-0.1735` n `13`; crypto_alt avg `2.3355` n `239`; crypto_major avg `1.7556` n `8`; equity avg `1.1751` n `168`; fx avg `-0.0568` n `6`; index avg `0.0839` n `27`; metal avg `-0.1499` n `21`; unknown avg `53.9167` n `1039`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1052`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0802`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0553`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0448`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0444`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0429`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0414`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0382`, n `668`, weak_sample_signal
