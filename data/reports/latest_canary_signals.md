# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T15:22:33.303585+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0465` n `13`; crypto_alt avg `-0.0841` n `240`; crypto_major avg `0.1009` n `8`; equity avg `0.3875` n `186`; fx avg `-0.0226` n `6`; index avg `0.0376` n `27`; metal avg `-0.0148` n `21`; unknown avg `0.7321` n `1298`
- 1h: commodity avg `0.0377` n `13`; crypto_alt avg `-0.2258` n `240`; crypto_major avg `-0.1236` n `8`; equity avg `-1.1406` n `186`; fx avg `0.0034` n `6`; index avg `-0.0789` n `27`; metal avg `-0.0469` n `21`; unknown avg `1.6131` n `1267`
- 4h: commodity avg `0.2449` n `13`; crypto_alt avg `-0.7664` n `240`; crypto_major avg `-0.3303` n `8`; equity avg `-1.3133` n `186`; fx avg `0.0547` n `6`; index avg `-0.1265` n `27`; metal avg `-0.2518` n `21`; unknown avg `1.3127` n `1255`
- 24h: commodity avg `0.2479` n `13`; crypto_alt avg `-3.1987` n `240`; crypto_major avg `-2.1002` n `8`; equity avg `-0.156` n `186`; fx avg `-0.0693` n `6`; index avg `-0.0053` n `27`; metal avg `-0.2488` n `21`; unknown avg `0.0358` n `859`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1251`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0894`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0857`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0772`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0762`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0743`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0708`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0677`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0594`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.057`, n `668`, weak_sample_signal
