# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T09:52:25.300691+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.036` n `13`; crypto_alt avg `0.0545` n `240`; crypto_major avg `0.0557` n `8`; equity avg `0.0811` n `169`; fx avg `0.0135` n `6`; index avg `0.0078` n `27`; metal avg `0.0526` n `21`; unknown avg `0.4248` n `1282`
- 1h: commodity avg `-0.1151` n `13`; crypto_alt avg `0.7685` n `240`; crypto_major avg `0.3519` n `8`; equity avg `-0.0692` n `169`; fx avg `0.0024` n `6`; index avg `-0.0058` n `27`; metal avg `0.0516` n `21`; unknown avg `-0.0169` n `1258`
- 4h: commodity avg `-0.2809` n `13`; crypto_alt avg `0.5597` n `240`; crypto_major avg `0.0881` n `8`; equity avg `0.052` n `169`; fx avg `0.0111` n `6`; index avg `0.0085` n `27`; metal avg `-0.0119` n `21`; unknown avg `0.357` n `1172`
- 24h: commodity avg `-0.5185` n `13`; crypto_alt avg `-3.6233` n `240`; crypto_major avg `-3.6702` n `8`; equity avg `-1.4383` n `169`; fx avg `0.0652` n `6`; index avg `-0.1946` n `27`; metal avg `0.0808` n `21`; unknown avg `0.2054` n `1119`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1558`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1387`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1219`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1143`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1129`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.108`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1072`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1058`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1012`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1006`, n `668`, weak_sample_signal
