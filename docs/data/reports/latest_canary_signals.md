# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T08:52:29.618741+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0059` n `13`; crypto_alt avg `-0.1672` n `240`; crypto_major avg `-0.093` n `8`; equity avg `-0.0272` n `170`; fx avg `0.0007` n `6`; index avg `-0.0036` n `27`; metal avg `-0.001` n `21`; unknown avg `0.3174` n `1285`
- 1h: commodity avg `0.0224` n `13`; crypto_alt avg `-0.0996` n `240`; crypto_major avg `0.0305` n `8`; equity avg `-0.1196` n `170`; fx avg `0.0016` n `6`; index avg `-0.0013` n `27`; metal avg `-0.0038` n `21`; unknown avg `-0.0096` n `1228`
- 4h: commodity avg `0.0038` n `13`; crypto_alt avg `0.1937` n `240`; crypto_major avg `0.3244` n `8`; equity avg `-0.0377` n `170`; fx avg `0.0082` n `6`; index avg `0.0046` n `27`; metal avg `0.0079` n `21`; unknown avg `-0.1389` n `1196`
- 24h: commodity avg `0.0314` n `13`; crypto_alt avg `-1.0093` n `240`; crypto_major avg `-0.8185` n `8`; equity avg `-0.4321` n `170`; fx avg `-0.0059` n `6`; index avg `-0.0271` n `27`; metal avg `-0.0505` n `21`; unknown avg `4.9889` n `920`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1187`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.086`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.079`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.074`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0665`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0643`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0615`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0591`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0572`, n `668`, weak_sample_signal
