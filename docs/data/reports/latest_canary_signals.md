# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T01:52:29.501217+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.5267` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.3767` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0632` n `13`; crypto_alt avg `-0.0051` n `240`; crypto_major avg `0.1212` n `8`; equity avg `0.1343` n `169`; fx avg `0.0056` n `6`; index avg `-0.008` n `27`; metal avg `0.0289` n `21`; unknown avg `0.2313` n `1279`
- 1h: commodity avg `0.008` n `13`; crypto_alt avg `0.0181` n `240`; crypto_major avg `0.0494` n `8`; equity avg `-0.4576` n `169`; fx avg `0.0365` n `6`; index avg `-0.0663` n `27`; metal avg `-0.0661` n `21`; unknown avg `-0.0164` n `1263`
- 4h: commodity avg `-0.0502` n `13`; crypto_alt avg `-1.574` n `240`; crypto_major avg `-1.4846` n `8`; equity avg `-0.5116` n `169`; fx avg `0.0933` n `6`; index avg `-0.1079` n `27`; metal avg `0.0421` n `21`; unknown avg `-0.3584` n `1237`
- 24h: commodity avg `-0.3391` n `13`; crypto_alt avg `-3.7241` n `240`; crypto_major avg `-2.9538` n `8`; equity avg `-1.9124` n `169`; fx avg `0.0618` n `6`; index avg `-0.2577` n `27`; metal avg `-0.6344` n `21`; unknown avg `253.0337` n `987`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1705`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1459`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.128`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1223`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1211`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1136`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1071`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1062`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1052`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.099`, n `668`, weak_sample_signal
