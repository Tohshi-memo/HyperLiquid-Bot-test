# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T00:07:31.220578+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0088` n `13`; crypto_alt avg `-0.1915` n `240`; crypto_major avg `-0.1767` n `8`; equity avg `-0.0912` n `188`; fx avg `0.0202` n `6`; index avg `0.0109` n `27`; metal avg `0.0022` n `21`; unknown avg `0.9184` n `1264`
- 1h: commodity avg `0.0159` n `13`; crypto_alt avg `-0.0752` n `240`; crypto_major avg `0.124` n `8`; equity avg `-0.0752` n `188`; fx avg `0.0272` n `6`; index avg `-0.0171` n `27`; metal avg `0.0571` n `21`; unknown avg `5.3503` n `1256`
- 4h: commodity avg `0.1302` n `13`; crypto_alt avg `0.1033` n `240`; crypto_major avg `0.5431` n `8`; equity avg `0.2581` n `188`; fx avg `0.0129` n `6`; index avg `0.0441` n `27`; metal avg `0.1126` n `21`; unknown avg `6.3797` n `1076`
- 24h: commodity avg `0.3871` n `13`; crypto_alt avg `-2.8246` n `240`; crypto_major avg `-2.3816` n `8`; equity avg `0.2478` n `187`; fx avg `-0.0728` n `6`; index avg `0.0471` n `27`; metal avg `-0.3705` n `21`; unknown avg `1.6674` n `818`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1177`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0862`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0816`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0808`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0739`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0689`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0686`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0611`, n `668`, weak_sample_signal
