# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T06:07:54.893902+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0054` n `13`; crypto_alt avg `-0.1018` n `240`; crypto_major avg `-0.1059` n `8`; equity avg `-0.0102` n `170`; fx avg `0.0098` n `6`; index avg `0.0004` n `27`; metal avg `-0.0395` n `21`; unknown avg `-0.0387` n `1245`
- 1h: commodity avg `-0.1131` n `13`; crypto_alt avg `-0.074` n `240`; crypto_major avg `0.0463` n `8`; equity avg `0.0213` n `170`; fx avg `0.0291` n `6`; index avg `-0.0004` n `27`; metal avg `-0.1162` n `21`; unknown avg `-0.1874` n `1241`
- 4h: commodity avg `-0.0978` n `13`; crypto_alt avg `0.3039` n `240`; crypto_major avg `-0.0843` n `8`; equity avg `1.1607` n `170`; fx avg `-0.0783` n `6`; index avg `0.1246` n `27`; metal avg `-0.0728` n `21`; unknown avg `0.2031` n `1217`
- 24h: commodity avg `-0.0088` n `13`; crypto_alt avg `-1.9026` n `240`; crypto_major avg `-1.0823` n `8`; equity avg `0.9654` n `170`; fx avg `-0.1093` n `6`; index avg `0.0932` n `27`; metal avg `0.0952` n `21`; unknown avg `1.239` n `978`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.114`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0858`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0812`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0728`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0692`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0663`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0653`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0566`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0552`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0545`, n `668`, weak_sample_signal
