# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T02:07:28.281422+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0695` n `13`; crypto_alt avg `-0.0356` n `240`; crypto_major avg `-0.0429` n `8`; equity avg `0.2028` n `170`; fx avg `0.0006` n `6`; index avg `0.02` n `27`; metal avg `-0.1066` n `21`; unknown avg `0.2606` n `1271`
- 1h: commodity avg `0.1809` n `13`; crypto_alt avg `-0.1898` n `240`; crypto_major avg `-0.0753` n `8`; equity avg `0.2676` n `170`; fx avg `0.0283` n `6`; index avg `0.0032` n `27`; metal avg `-0.1449` n `21`; unknown avg `0.1452` n `1257`
- 4h: commodity avg `0.0934` n `13`; crypto_alt avg `-0.8831` n `240`; crypto_major avg `-0.8559` n `8`; equity avg `0.0647` n `170`; fx avg `-0.0143` n `6`; index avg `-0.0212` n `27`; metal avg `0.1555` n `21`; unknown avg `0.3607` n `1219`
- 24h: commodity avg `0.0796` n `13`; crypto_alt avg `-2.2925` n `240`; crypto_major avg `-1.4766` n `8`; equity avg `-0.2915` n `170`; fx avg `-0.0602` n `6`; index avg `-0.0342` n `27`; metal avg `0.153` n `21`; unknown avg `1.1821` n `990`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.114`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0867`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.084`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0778`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0769`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0766`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0752`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0733`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0703`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0682`, n `668`, weak_sample_signal
