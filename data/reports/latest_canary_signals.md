# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T19:52:30.848422+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0136` n `13`; crypto_alt avg `0.0775` n `240`; crypto_major avg `0.0733` n `8`; equity avg `0.1966` n `169`; fx avg `0.0037` n `6`; index avg `0.0027` n `27`; metal avg `-0.023` n `21`; unknown avg `1.143` n `1279`
- 1h: commodity avg `-0.1442` n `13`; crypto_alt avg `-0.0573` n `240`; crypto_major avg `-0.0249` n `8`; equity avg `-0.0773` n `169`; fx avg `0.0111` n `6`; index avg `-0.0331` n `27`; metal avg `-0.087` n `21`; unknown avg `0.8692` n `1265`
- 4h: commodity avg `-0.0909` n `13`; crypto_alt avg `-1.1122` n `240`; crypto_major avg `-0.4021` n `8`; equity avg `-1.1256` n `169`; fx avg `-0.0123` n `6`; index avg `-0.1328` n `27`; metal avg `-0.2059` n `21`; unknown avg `4.7532` n `1245`
- 24h: commodity avg `-0.0705` n `13`; crypto_alt avg `-1.6096` n `240`; crypto_major avg `-1.4064` n `8`; equity avg `-1.0982` n `169`; fx avg `-0.1119` n `6`; index avg `-0.104` n `27`; metal avg `-0.9265` n `21`; unknown avg `-0.8947` n `1013`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.174`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1219`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1164`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1158`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1142`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1122`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1108`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1073`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0971`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0845`, n `668`, weak_sample_signal
