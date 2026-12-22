# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T09:22:36.558342+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.024` n `13`; crypto_alt avg `0.1892` n `240`; crypto_major avg `0.1958` n `8`; equity avg `0.0731` n `188`; fx avg `-0.0006` n `6`; index avg `0.0068` n `27`; metal avg `-0.0178` n `21`; unknown avg `0.1101` n `1296`
- 1h: commodity avg `0.1147` n `13`; crypto_alt avg `0.9912` n `240`; crypto_major avg `1.3008` n `8`; equity avg `0.2802` n `188`; fx avg `-0.0011` n `6`; index avg `-0.0033` n `27`; metal avg `0.0539` n `21`; unknown avg `0.7269` n `1274`
- 4h: commodity avg `0.426` n `13`; crypto_alt avg `0.6623` n `240`; crypto_major avg `0.4468` n `8`; equity avg `-0.7303` n `188`; fx avg `0.069` n `6`; index avg `-0.0779` n `27`; metal avg `-0.0876` n `21`; unknown avg `0.0796` n `1206`
- 24h: commodity avg `0.8729` n `13`; crypto_alt avg `-1.1688` n `240`; crypto_major avg `-0.5028` n `8`; equity avg `-2.7195` n `187`; fx avg `0.1014` n `6`; index avg `-0.2654` n `27`; metal avg `-0.3613` n `21`; unknown avg `0.7859` n `976`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1197`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1118`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1039`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0808`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0787`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0743`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0723`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.07`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0672`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0646`, n `668`, weak_sample_signal
