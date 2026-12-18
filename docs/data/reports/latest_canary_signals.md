# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T05:37:30.560464+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.1082` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0433` n `13`; crypto_alt avg `0.2408` n `240`; crypto_major avg `0.3575` n `8`; equity avg `0.0045` n `170`; fx avg `0.0008` n `6`; index avg `-0.0112` n `27`; metal avg `-0.0465` n `21`; unknown avg `1.343` n `1279`
- 1h: commodity avg `0.0327` n `13`; crypto_alt avg `-0.174` n `240`; crypto_major avg `0.0731` n `8`; equity avg `-0.148` n `170`; fx avg `-0.0105` n `6`; index avg `-0.0183` n `27`; metal avg `-0.0052` n `21`; unknown avg `0.1012` n `1257`
- 4h: commodity avg `-0.0245` n `13`; crypto_alt avg `-0.7661` n `240`; crypto_major avg `-1.1218` n `8`; equity avg `-0.4235` n `170`; fx avg `-0.0412` n `6`; index avg `-0.0136` n `27`; metal avg `-0.2585` n `21`; unknown avg `4.4703` n `1239`
- 24h: commodity avg `-0.1125` n `13`; crypto_alt avg `1.513` n `240`; crypto_major avg `0.179` n `8`; equity avg `1.5456` n `170`; fx avg `-0.0618` n `6`; index avg `0.2293` n `27`; metal avg `0.0456` n `21`; unknown avg `514.8372` n `1094`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1403`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.14`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1257`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1249`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1233`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1123`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1083`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.108`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1056`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0969`, n `668`, weak_sample_signal
