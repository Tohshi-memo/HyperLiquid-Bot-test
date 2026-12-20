# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T08:37:43.828984+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0082` n `13`; crypto_alt avg `0.1325` n `240`; crypto_major avg `0.2185` n `8`; equity avg `-0.0366` n `170`; fx avg `0.0` n `6`; index avg `-0.0039` n `27`; metal avg `0.0023` n `21`; unknown avg `0.1665` n `1289`
- 1h: commodity avg `0.0252` n `13`; crypto_alt avg `0.194` n `240`; crypto_major avg `0.3773` n `8`; equity avg `-0.0597` n `170`; fx avg `0.0061` n `6`; index avg `0.0018` n `27`; metal avg `0.0054` n `21`; unknown avg `0.1283` n `1230`
- 4h: commodity avg `-0.0042` n `13`; crypto_alt avg `0.3001` n `240`; crypto_major avg `0.4226` n `8`; equity avg `-0.0166` n `170`; fx avg `0.006` n `6`; index avg `0.0122` n `27`; metal avg `0.0096` n `21`; unknown avg `-0.2206` n `1196`
- 24h: commodity avg `0.0354` n `13`; crypto_alt avg `-0.905` n `240`; crypto_major avg `-0.8882` n `8`; equity avg `-0.4119` n `170`; fx avg `-0.0066` n `6`; index avg `-0.0256` n `27`; metal avg `-0.0527` n `21`; unknown avg `4.9763` n `920`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1187`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0859`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0792`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0734`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0665`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0635`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0615`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.059`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0571`, n `668`, weak_sample_signal
