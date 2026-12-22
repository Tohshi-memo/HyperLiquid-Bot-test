# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T00:22:34.349621+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.004` n `13`; crypto_alt avg `-0.2398` n `240`; crypto_major avg `-0.1077` n `8`; equity avg `-0.1747` n `188`; fx avg `-0.0011` n `6`; index avg `-0.0368` n `27`; metal avg `-0.0302` n `21`; unknown avg `0.0572` n `1294`
- 1h: commodity avg `-0.0031` n `13`; crypto_alt avg `-0.4746` n `240`; crypto_major avg `-0.1578` n `8`; equity avg `-0.3732` n `188`; fx avg `0.0221` n `6`; index avg `-0.0572` n `27`; metal avg `-0.0007` n `21`; unknown avg `0.7213` n `1264`
- 4h: commodity avg `0.0813` n `13`; crypto_alt avg `-0.1132` n `240`; crypto_major avg `0.5159` n `8`; equity avg `-0.0173` n `188`; fx avg `0.0151` n `6`; index avg `-0.0013` n `27`; metal avg `0.1002` n `21`; unknown avg `3.7454` n `1076`
- 24h: commodity avg `0.3599` n `13`; crypto_alt avg `-2.671` n `240`; crypto_major avg `-2.226` n `8`; equity avg `0.1164` n `187`; fx avg `-0.0729` n `6`; index avg `0.0232` n `27`; metal avg `-0.4614` n `21`; unknown avg `0.9029` n `818`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1193`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0875`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0826`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0816`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0801`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0795`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0744`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0692`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0681`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0617`, n `668`, weak_sample_signal
