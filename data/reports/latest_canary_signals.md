# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T20:20:15.590335+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0356` n `13`; crypto_alt avg `-0.0463` n `240`; crypto_major avg `-0.1245` n `8`; equity avg `0.0796` n `188`; fx avg `-0.0058` n `6`; index avg `0.0073` n `27`; metal avg `-0.0152` n `21`; unknown avg `0.0321` n `1292`
- 1h: commodity avg `0.0818` n `13`; crypto_alt avg `-0.0101` n `240`; crypto_major avg `-0.1543` n `8`; equity avg `0.1538` n `188`; fx avg `0.0022` n `6`; index avg `0.0148` n `27`; metal avg `-0.0543` n `21`; unknown avg `-0.0184` n `1266`
- 4h: commodity avg `0.2025` n `13`; crypto_alt avg `-0.1818` n `240`; crypto_major avg `-0.8085` n `8`; equity avg `0.3754` n `188`; fx avg `-0.0161` n `6`; index avg `0.047` n `27`; metal avg `-0.0588` n `21`; unknown avg `0.3919` n `1254`
- 24h: commodity avg `0.2486` n `13`; crypto_alt avg `-4.1019` n `240`; crypto_major avg `-4.0328` n `8`; equity avg `-0.0698` n `187`; fx avg `-0.1328` n `6`; index avg `-0.0008` n `27`; metal avg `-0.2764` n `21`; unknown avg `-0.6988` n `858`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1297`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0961`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0874`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0855`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0791`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0767`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0696`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0689`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0675`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0588`, n `668`, weak_sample_signal
