# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T15:07:35.054441+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0211` n `13`; crypto_alt avg `0.6457` n `240`; crypto_major avg `0.9579` n `8`; equity avg `0.3572` n `170`; fx avg `0.0022` n `6`; index avg `0.0464` n `27`; metal avg `-0.0847` n `21`; unknown avg `0.5945` n `1256`
- 1h: commodity avg `-0.1573` n `13`; crypto_alt avg `0.8712` n `240`; crypto_major avg `1.2528` n `8`; equity avg `1.546` n `170`; fx avg `-0.0195` n `6`; index avg `0.1699` n `27`; metal avg `-0.0209` n `21`; unknown avg `0.4962` n `1256`
- 4h: commodity avg `-0.2342` n `13`; crypto_alt avg `1.032` n `240`; crypto_major avg `0.958` n `8`; equity avg `1.407` n `170`; fx avg `-0.1373` n `6`; index avg `0.1261` n `27`; metal avg `0.0318` n `21`; unknown avg `0.2389` n `1248`
- 24h: commodity avg `0.4417` n `13`; crypto_alt avg `5.1237` n `240`; crypto_major avg `6.3015` n `8`; equity avg `5.3881` n `170`; fx avg `-0.2217` n `6`; index avg `0.5196` n `27`; metal avg `0.7243` n `21`; unknown avg `5.4443` n `1100`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1891`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1741`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1376`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1121`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0821`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0739`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0699`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0581`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0543`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.052`, n `668`, weak_sample_signal
