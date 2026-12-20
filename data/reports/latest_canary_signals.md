# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T04:37:38.869683+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0009` n `13`; crypto_alt avg `0.0193` n `240`; crypto_major avg `0.0102` n `8`; equity avg `0.0042` n `170`; fx avg `0.0` n `6`; index avg `0.001` n `27`; metal avg `0.0037` n `21`; unknown avg `0.7285` n `1288`
- 1h: commodity avg `0.0093` n `13`; crypto_alt avg `0.1703` n `240`; crypto_major avg `0.1563` n `8`; equity avg `0.0177` n `170`; fx avg `-0.029` n `6`; index avg `-0.0007` n `27`; metal avg `-0.0017` n `21`; unknown avg `0.1069` n `1252`
- 4h: commodity avg `-0.0088` n `13`; crypto_alt avg `-0.9798` n `240`; crypto_major avg `-0.94` n `8`; equity avg `-0.2249` n `170`; fx avg `-0.0302` n `6`; index avg `-0.0171` n `27`; metal avg `-0.037` n `21`; unknown avg `0.5814` n `1252`
- 24h: commodity avg `0.0094` n `13`; crypto_alt avg `-0.4975` n `240`; crypto_major avg `-0.5301` n `8`; equity avg `-0.2998` n `170`; fx avg `-0.0298` n `6`; index avg `-0.0297` n `27`; metal avg `-0.0406` n `21`; unknown avg `5.2843` n `928`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1187`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0857`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0795`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0748`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0659`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0633`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0617`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0613`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0562`, n `668`, weak_sample_signal
