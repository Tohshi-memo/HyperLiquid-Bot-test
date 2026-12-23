# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T01:22:32.887725+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.85` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `1.0418` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0076` n `13`; crypto_alt avg `0.2205` n `240`; crypto_major avg `0.2933` n `8`; equity avg `0.0751` n `188`; fx avg `0.0193` n `6`; index avg `-0.0026` n `27`; metal avg `0.0025` n `21`; unknown avg `2.5971` n `1368`
- 1h: commodity avg `-0.0718` n `13`; crypto_alt avg `-0.3323` n `240`; crypto_major avg `-0.4306` n `8`; equity avg `-0.0153` n `188`; fx avg `-0.035` n `6`; index avg `-0.0214` n `27`; metal avg `-0.0169` n `21`; unknown avg `1.4296` n `1350`
- 4h: commodity avg `-0.1544` n `13`; crypto_alt avg `-0.3855` n `240`; crypto_major avg `-0.9791` n `8`; equity avg `0.2274` n `188`; fx avg `-0.026` n `6`; index avg `0.0627` n `27`; metal avg `0.0447` n `21`; unknown avg `7.0648` n `1318`
- 24h: commodity avg `0.574` n `13`; crypto_alt avg `2.094` n `240`; crypto_major avg `3.637` n `8`; equity avg `-1.7569` n `188`; fx avg `0.0443` n `6`; index avg `-0.083` n `27`; metal avg `-0.0709` n `21`; unknown avg `4.9255` n `1020`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1699`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1345`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1031`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0837`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0812`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0783`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0743`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0677`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0566`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0548`, n `668`, weak_sample_signal
