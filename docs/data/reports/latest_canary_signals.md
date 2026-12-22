# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T05:52:29.562668+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_crypto_metal_divergence: score `-1.8089` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.7412` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0304` n `13`; crypto_alt avg `-0.0355` n `240`; crypto_major avg `-0.199` n `8`; equity avg `-0.1481` n `188`; fx avg `-0.0093` n `6`; index avg `-0.002` n `27`; metal avg `0.0105` n `21`; unknown avg `14.0506` n `1294`
- 1h: commodity avg `0.0349` n `13`; crypto_alt avg `-1.0816` n `240`; crypto_major avg `-1.7699` n `8`; equity avg `-0.4996` n `188`; fx avg `-0.0054` n `6`; index avg `-0.0287` n `27`; metal avg `0.039` n `21`; unknown avg `3.7721` n `1272`
- 4h: commodity avg `0.0356` n `13`; crypto_alt avg `-0.6938` n `240`; crypto_major avg `-1.1015` n `8`; equity avg `-1.4995` n `188`; fx avg `0.0114` n `6`; index avg `-0.1242` n `27`; metal avg `-0.1895` n `21`; unknown avg `0.805` n `1242`
- 24h: commodity avg `0.2684` n `13`; crypto_alt avg `-3.171` n `240`; crypto_major avg `-2.9156` n `8`; equity avg `-2.3164` n `187`; fx avg `0.0412` n `6`; index avg `-0.2054` n `27`; metal avg `-0.5036` n `21`; unknown avg `0.6291` n `798`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1173`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1093`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1019`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0804`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.076`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0737`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0718`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0605`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0605`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0602`, n `668`, weak_sample_signal
