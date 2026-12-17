# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T14:22:31.359940+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.097` n `13`; crypto_alt avg `-0.0742` n `240`; crypto_major avg `-0.211` n `8`; equity avg `0.0335` n `170`; fx avg `-0.0175` n `6`; index avg `0.0029` n `27`; metal avg `0.025` n `21`; unknown avg `1.0549` n `1280`
- 1h: commodity avg `-0.1858` n `13`; crypto_alt avg `-0.18` n `240`; crypto_major avg `-0.4225` n `8`; equity avg `-0.1591` n `170`; fx avg `-0.0602` n `6`; index avg `-0.0222` n `27`; metal avg `-0.1762` n `21`; unknown avg `1.1995` n `1258`
- 4h: commodity avg `-0.1027` n `13`; crypto_alt avg `0.4625` n `240`; crypto_major avg `0.3386` n `8`; equity avg `0.1976` n `170`; fx avg `-0.1314` n `6`; index avg `-0.015` n `27`; metal avg `0.0381` n `21`; unknown avg `0.2974` n `1246`
- 24h: commodity avg `0.4619` n `13`; crypto_alt avg `3.8605` n `240`; crypto_major avg `4.2976` n `8`; equity avg `3.6676` n `170`; fx avg `-0.2085` n `6`; index avg `0.3142` n `27`; metal avg `0.652` n `21`; unknown avg `2.8024` n `1100`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1828`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.155`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1345`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.088`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0866`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0611`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0568`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0542`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0526`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0499`, n `668`, weak_sample_signal
