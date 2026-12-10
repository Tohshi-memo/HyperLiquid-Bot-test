# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T14:52:33.931091+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0509` n `13`; crypto_alt avg `0.0736` n `240`; crypto_major avg `0.1038` n `8`; equity avg `0.3193` n `169`; fx avg `0.0012` n `6`; index avg `0.0022` n `27`; metal avg `0.0448` n `21`; unknown avg `0.3166` n `1274`
- 1h: commodity avg `0.3353` n `13`; crypto_alt avg `-0.0285` n `240`; crypto_major avg `0.2233` n `8`; equity avg `1.4619` n `169`; fx avg `-0.0441` n `6`; index avg `0.1688` n `27`; metal avg `0.0081` n `21`; unknown avg `408.0987` n `1258`
- 4h: commodity avg `0.7109` n `13`; crypto_alt avg `0.5383` n `240`; crypto_major avg `0.9032` n `8`; equity avg `1.3484` n `169`; fx avg `-0.0921` n `6`; index avg `0.1362` n `27`; metal avg `0.0453` n `21`; unknown avg `0.8547` n `1244`
- 24h: commodity avg `0.0976` n `13`; crypto_alt avg `-1.0131` n `240`; crypto_major avg `-2.9358` n `8`; equity avg `0.958` n `169`; fx avg `-0.1265` n `6`; index avg `0.0421` n `27`; metal avg `-0.2299` n `21`; unknown avg `76.4076` n `1072`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1489`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.11`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1021`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0917`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0912`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0703`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.066`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0624`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0507`, n `668`, weak_sample_signal
