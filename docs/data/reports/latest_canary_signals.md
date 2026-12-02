# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T21:37:31.671054+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.011` n `13`; crypto_alt avg `-0.2943` n `240`; crypto_major avg `-0.4886` n `8`; equity avg `0.0838` n `168`; fx avg `-0.0006` n `6`; index avg `0.0239` n `27`; metal avg `0.0071` n `21`; unknown avg `163.723` n `1267`
- 1h: commodity avg `0.1032` n `13`; crypto_alt avg `-0.7751` n `240`; crypto_major avg `-1.0053` n `8`; equity avg `-0.5855` n `168`; fx avg `-0.0091` n `6`; index avg `-0.0399` n `27`; metal avg `-0.0746` n `21`; unknown avg `3.3825` n `1193`
- 4h: commodity avg `0.2077` n `13`; crypto_alt avg `-0.6607` n `240`; crypto_major avg `-0.519` n `8`; equity avg `-0.3474` n `168`; fx avg `-0.0116` n `6`; index avg `-0.026` n `27`; metal avg `0.0787` n `21`; unknown avg `191.3667` n `1167`
- 24h: commodity avg `0.1762` n `13`; crypto_alt avg `-1.1593` n `240`; crypto_major avg `-1.7065` n `8`; equity avg `-0.4266` n `168`; fx avg `-0.0704` n `6`; index avg `-0.0438` n `27`; metal avg `0.7696` n `21`; unknown avg `159.6252` n `1062`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0787`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0776`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0766`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0632`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0599`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0575`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0537`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0529`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0502`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.049`, n `668`, weak_sample_signal
