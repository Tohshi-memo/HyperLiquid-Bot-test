# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T15:52:30.486605+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0698` n `13`; crypto_alt avg `0.0037` n `240`; crypto_major avg `0.0221` n `8`; equity avg `0.3135` n `169`; fx avg `-0.0104` n `6`; index avg `0.0187` n `27`; metal avg `0.002` n `21`; unknown avg `-0.1165` n `1274`
- 1h: commodity avg `-0.2638` n `13`; crypto_alt avg `-0.6553` n `240`; crypto_major avg `-1.132` n `8`; equity avg `-1.852` n `169`; fx avg `-0.024` n `6`; index avg `-0.2471` n `27`; metal avg `-0.3786` n `21`; unknown avg `1.0112` n `1260`
- 4h: commodity avg `0.3108` n `13`; crypto_alt avg `-0.4533` n `240`; crypto_major avg `-0.8198` n `8`; equity avg `-0.8198` n `169`; fx avg `-0.1046` n `6`; index avg `-0.1316` n `27`; metal avg `-0.3764` n `21`; unknown avg `-0.5409` n `1242`
- 24h: commodity avg `0.1575` n `13`; crypto_alt avg `-1.345` n `240`; crypto_major avg `-3.821` n `8`; equity avg `-1.6458` n `169`; fx avg `-0.1349` n `6`; index avg `-0.2325` n `27`; metal avg `-0.6089` n `21`; unknown avg `76.2623` n `1070`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1588`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.125`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1151`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0963`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0881`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0755`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0753`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0698`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0651`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.057`, n `668`, weak_sample_signal
