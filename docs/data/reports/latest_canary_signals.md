# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T02:07:30.973956+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0056` n `13`; crypto_alt avg `-0.3773` n `240`; crypto_major avg `-0.2594` n `8`; equity avg `-0.0585` n `170`; fx avg `0.0` n `6`; index avg `-0.0032` n `27`; metal avg `-0.0067` n `21`; unknown avg `0.1208` n `1268`
- 1h: commodity avg `-0.0094` n `13`; crypto_alt avg `-0.6965` n `240`; crypto_major avg `-0.4271` n `8`; equity avg `-0.0741` n `170`; fx avg `-0.0005` n `6`; index avg `-0.0073` n `27`; metal avg `-0.0087` n `21`; unknown avg `-0.0052` n `1270`
- 4h: commodity avg `0.0028` n `13`; crypto_alt avg `-0.7356` n `240`; crypto_major avg `-0.3275` n `8`; equity avg `-0.0785` n `170`; fx avg `-0.0042` n `6`; index avg `-0.0107` n `27`; metal avg `-0.0063` n `21`; unknown avg `-0.3279` n `1234`
- 24h: commodity avg `-0.0437` n `13`; crypto_alt avg `-0.3955` n `240`; crypto_major avg `-0.2369` n `8`; equity avg `-0.2894` n `170`; fx avg `-0.0012` n `6`; index avg `-0.0194` n `27`; metal avg `-0.0207` n `21`; unknown avg `4.8165` n `930`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1165`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0868`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0812`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0747`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0654`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0647`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0621`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.062`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0606`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0584`, n `668`, weak_sample_signal
