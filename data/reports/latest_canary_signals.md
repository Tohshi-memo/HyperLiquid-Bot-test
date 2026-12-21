# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T09:07:35.686864+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_index_leads_crypto: score `1.1147` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0429` n `13`; crypto_alt avg `-0.1913` n `240`; crypto_major avg `-0.1155` n `8`; equity avg `0.0736` n `170`; fx avg `0.0102` n `6`; index avg `0.004` n `27`; metal avg `0.0175` n `21`; unknown avg `-0.2101` n `1271`
- 1h: commodity avg `-0.1007` n `13`; crypto_alt avg `-0.6756` n `240`; crypto_major avg `-1.1063` n `8`; equity avg `-0.0717` n `170`; fx avg `0.0283` n `6`; index avg `0.0084` n `27`; metal avg `-0.0017` n `21`; unknown avg `-0.0806` n `1141`
- 4h: commodity avg `-0.3429` n `13`; crypto_alt avg `-1.0353` n `240`; crypto_major avg `-0.9076` n `8`; equity avg `0.137` n `170`; fx avg `0.008` n `6`; index avg `-0.0021` n `27`; metal avg `-0.2637` n `21`; unknown avg `-0.1924` n `1031`
- 24h: commodity avg `-0.2528` n `13`; crypto_alt avg `-2.8513` n `240`; crypto_major avg `-2.2634` n `8`; equity avg `1.1778` n `170`; fx avg `-0.1361` n `6`; index avg `0.0899` n `27`; metal avg `-0.052` n `21`; unknown avg `0.8109` n `887`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1156`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0862`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0705`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0678`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0677`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0632`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0626`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0591`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0575`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0555`, n `668`, weak_sample_signal
