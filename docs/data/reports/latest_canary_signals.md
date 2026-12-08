# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T05:07:30.516019+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0093` n `13`; crypto_alt avg `0.1307` n `240`; crypto_major avg `0.1184` n `8`; equity avg `0.0799` n `169`; fx avg `0.0065` n `6`; index avg `0.0201` n `27`; metal avg `0.0371` n `21`; unknown avg `40.1374` n `1248`
- 1h: commodity avg `-0.0184` n `13`; crypto_alt avg `0.2576` n `240`; crypto_major avg `0.432` n `8`; equity avg `0.3247` n `169`; fx avg `-0.0028` n `6`; index avg `0.0586` n `27`; metal avg `-0.0402` n `21`; unknown avg `-0.0241` n `1242`
- 4h: commodity avg `0.0559` n `13`; crypto_alt avg `1.0378` n `240`; crypto_major avg `0.9913` n `8`; equity avg `1.8705` n `169`; fx avg `0.0749` n `6`; index avg `0.2755` n `27`; metal avg `0.1167` n `21`; unknown avg `0.2388` n `1234`
- 24h: commodity avg `-1.1657` n `13`; crypto_alt avg `0.1914` n `240`; crypto_major avg `-2.0845` n `8`; equity avg `2.7792` n `169`; fx avg `0.0852` n `6`; index avg `0.0193` n `27`; metal avg `-0.1004` n `21`; unknown avg `374.4523` n `1000`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1408`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1269`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1219`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1086`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.1084`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0948`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0945`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0888`, n `668`, weak_sample_signal
- news_risk_score -> unknown_forward_1h_return_pct: corr `0.0865`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0865`, n `668`, weak_sample_signal
