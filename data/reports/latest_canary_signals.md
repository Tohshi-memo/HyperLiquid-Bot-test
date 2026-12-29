# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T04:52:30.793304+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.62` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0015` n `13`; crypto_alt avg `0.0106` n `240`; crypto_major avg `0.0845` n `8`; equity avg `0.0709` n `206`; fx avg `-0.0116` n `6`; index avg `0.0072` n `27`; metal avg `-0.0091` n `21`; unknown avg `0.7687` n `1400`
- 1h: commodity avg `0.0087` n `13`; crypto_alt avg `-0.0759` n `240`; crypto_major avg `0.0521` n `8`; equity avg `-0.0626` n `206`; fx avg `-0.0403` n `6`; index avg `-0.0142` n `27`; metal avg `-0.0209` n `21`; unknown avg `5.566` n `1362`
- 4h: commodity avg `0.2544` n `13`; crypto_alt avg `0.8808` n `240`; crypto_major avg `0.4135` n `8`; equity avg `0.2663` n `206`; fx avg `-0.0663` n `6`; index avg `0.0069` n `27`; metal avg `0.1672` n `21`; unknown avg `1.8315` n `1356`
- 24h: commodity avg `-0.349` n `13`; crypto_alt avg `1.132` n `240`; crypto_major avg `0.8736` n `8`; equity avg `0.8058` n `206`; fx avg `-0.0344` n `6`; index avg `0.1058` n `27`; metal avg `0.1293` n `21`; unknown avg `5.627` n `934`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1208`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1163`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1074`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1074`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1015`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1007`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0988`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0916`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0842`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.083`, n `668`, weak_sample_signal
