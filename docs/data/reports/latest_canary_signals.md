# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T01:23:01.362667+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.544` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.4735` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0359` n `13`; crypto_alt avg `0.0626` n `240`; crypto_major avg `0.035` n `8`; equity avg `-0.2344` n `170`; fx avg `0.0055` n `6`; index avg `-0.0474` n `27`; metal avg `0.0806` n `21`; unknown avg `-0.0442` n `1281`
- 1h: commodity avg `0.0006` n `13`; crypto_alt avg `0.152` n `240`; crypto_major avg `-0.1403` n `8`; equity avg `0.0419` n `170`; fx avg `0.0491` n `6`; index avg `0.0043` n `27`; metal avg `0.0462` n `21`; unknown avg `0.0671` n `1261`
- 4h: commodity avg `-0.0516` n `13`; crypto_alt avg `-0.6253` n `240`; crypto_major avg `-1.6119` n `8`; equity avg `-0.9445` n `170`; fx avg `-0.0088` n `6`; index avg `-0.1384` n `27`; metal avg `-0.0679` n `21`; unknown avg `20.2805` n `1225`
- 24h: commodity avg `0.2035` n `13`; crypto_alt avg `4.3382` n `240`; crypto_major avg `2.2683` n `8`; equity avg `3.2906` n `170`; fx avg `-0.0919` n `6`; index avg `0.347` n `27`; metal avg `0.6103` n `21`; unknown avg `287.1045` n `1096`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.2011`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1739`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1683`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1649`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1585`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1316`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1178`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1155`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1068`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1029`, n `668`, weak_sample_signal
