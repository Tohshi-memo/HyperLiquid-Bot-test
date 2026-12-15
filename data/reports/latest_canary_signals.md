# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T15:22:29.901421+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.026` n `13`; crypto_alt avg `0.0003` n `240`; crypto_major avg `0.1052` n `8`; equity avg `0.0943` n `169`; fx avg `-0.0021` n `6`; index avg `-0.0022` n `27`; metal avg `-0.0493` n `21`; unknown avg `0.83` n `1280`
- 1h: commodity avg `-0.0199` n `13`; crypto_alt avg `-0.6498` n `240`; crypto_major avg `-0.6772` n `8`; equity avg `-0.3015` n `169`; fx avg `-0.0157` n `6`; index avg `-0.0531` n `27`; metal avg `0.1093` n `21`; unknown avg `-0.0932` n `1264`
- 4h: commodity avg `0.0377` n `13`; crypto_alt avg `-0.0808` n `240`; crypto_major avg `0.1102` n `8`; equity avg `0.1744` n `169`; fx avg `0.03` n `6`; index avg `0.0149` n `27`; metal avg `0.0457` n `21`; unknown avg `0.4498` n `1250`
- 24h: commodity avg `-0.3787` n `13`; crypto_alt avg `-3.7023` n `240`; crypto_major avg `-3.6891` n `8`; equity avg `-2.6914` n `169`; fx avg `0.1821` n `6`; index avg `-0.3388` n `27`; metal avg `0.0612` n `21`; unknown avg `1.3424` n `1113`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1588`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1498`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1396`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1236`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1193`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1185`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1075`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.102`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0988`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0987`, n `668`, weak_sample_signal
