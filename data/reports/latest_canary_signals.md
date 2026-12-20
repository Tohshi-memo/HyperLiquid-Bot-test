# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T03:52:27.375986+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.1667` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0006` n `13`; crypto_alt avg `0.2194` n `240`; crypto_major avg `0.0547` n `8`; equity avg `-0.0232` n `170`; fx avg `-0.0126` n `6`; index avg `-0.0012` n `27`; metal avg `-0.0004` n `21`; unknown avg `0.4059` n `1284`
- 1h: commodity avg `-0.0144` n `13`; crypto_alt avg `0.113` n `240`; crypto_major avg `-0.27` n `8`; equity avg `-0.0967` n `170`; fx avg `-0.0115` n `6`; index avg `-0.0044` n `27`; metal avg `-0.0202` n `21`; unknown avg `2.3532` n `1270`
- 4h: commodity avg `-0.0277` n `13`; crypto_alt avg `-0.8011` n `240`; crypto_major avg `-1.1883` n `8`; equity avg `-0.2734` n `170`; fx avg `-0.0117` n `6`; index avg `-0.0216` n `27`; metal avg `-0.0338` n `21`; unknown avg `5.5985` n `1246`
- 24h: commodity avg `-0.0481` n `13`; crypto_alt avg `-0.366` n `240`; crypto_major avg `-0.6356` n `8`; equity avg `-0.327` n `170`; fx avg `-0.0158` n `6`; index avg `-0.0317` n `27`; metal avg `-0.0387` n `21`; unknown avg `7.8691` n `926`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1177`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0873`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0829`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0781`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0651`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0641`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0621`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0615`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0613`, n `668`, weak_sample_signal
