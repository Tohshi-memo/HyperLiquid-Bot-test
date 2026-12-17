# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T22:22:27.747774+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.3361` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0144` n `13`; crypto_alt avg `-0.3964` n `240`; crypto_major avg `-0.5781` n `8`; equity avg `-0.2562` n `170`; fx avg `0.0067` n `6`; index avg `-0.0113` n `27`; metal avg `-0.0237` n `21`; unknown avg `0.2791` n `1279`
- 1h: commodity avg `0.0323` n `13`; crypto_alt avg `-0.4004` n `240`; crypto_major avg `-0.8265` n `8`; equity avg `-0.443` n `170`; fx avg `-0.0012` n `6`; index avg `-0.0098` n `27`; metal avg `-0.0677` n `21`; unknown avg `3.3476` n `1245`
- 4h: commodity avg `0.1363` n `13`; crypto_alt avg `-0.5693` n `240`; crypto_major avg `-1.3687` n `8`; equity avg `-0.854` n `170`; fx avg `0.0291` n `6`; index avg `-0.0326` n `27`; metal avg `-0.1393` n `21`; unknown avg `4.8802` n `1213`
- 24h: commodity avg `0.2577` n `13`; crypto_alt avg `5.1149` n `240`; crypto_major avg `4.3636` n `8`; equity avg `3.6891` n `170`; fx avg `-0.1311` n `6`; index avg `0.4021` n `27`; metal avg `0.6331` n `21`; unknown avg `287.3601` n `1110`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1865`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1809`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1788`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.163`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1569`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1019`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0975`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.095`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0938`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0898`, n `668`, weak_sample_signal
