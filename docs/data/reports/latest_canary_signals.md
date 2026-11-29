# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T12:52:26.454977+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0017` n `13`; crypto_alt avg `0.0391` n `239`; crypto_major avg `0.1359` n `8`; equity avg `0.1656` n `168`; fx avg `0.0042` n `6`; index avg `0.0146` n `27`; metal avg `0.0156` n `20`; unknown avg `5.9909` n `1266`
- 1h: commodity avg `-0.0389` n `13`; crypto_alt avg `0.2689` n `239`; crypto_major avg `-0.0535` n `8`; equity avg `0.3064` n `168`; fx avg `0.0057` n `6`; index avg `0.0484` n `27`; metal avg `-0.0034` n `20`; unknown avg `-0.0075` n `1254`
- 4h: commodity avg `-0.0059` n `13`; crypto_alt avg `0.0273` n `239`; crypto_major avg `0.2386` n `8`; equity avg `0.4984` n `168`; fx avg `-0.0028` n `6`; index avg `0.0608` n `27`; metal avg `-0.0106` n `20`; unknown avg `260.0027` n `1166`
- 24h: commodity avg `0.0657` n `13`; crypto_alt avg `-2.0559` n `239`; crypto_major avg `-0.6733` n `8`; equity avg `0.801` n `168`; fx avg `0.02` n `6`; index avg `0.1177` n `27`; metal avg `-0.0602` n `20`; unknown avg `46.9151` n `1075`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1489`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1216`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1215`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1088`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0907`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0773`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0653`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0648`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0612`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0607`, n `668`, weak_sample_signal
