# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T18:07:37.021047+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0077` n `13`; crypto_alt avg `-0.1531` n `240`; crypto_major avg `-0.1517` n `8`; equity avg `-0.0109` n `170`; fx avg `0.0` n `6`; index avg `0.0026` n `27`; metal avg `-0.003` n `21`; unknown avg `0.543` n `1271`
- 1h: commodity avg `0.0004` n `13`; crypto_alt avg `-0.0396` n `240`; crypto_major avg `-0.0004` n `8`; equity avg `0.053` n `170`; fx avg `-0.0013` n `6`; index avg `0.0115` n `27`; metal avg `0.0018` n `21`; unknown avg `1.6097` n `1273`
- 4h: commodity avg `0.0046` n `13`; crypto_alt avg `-0.7504` n `240`; crypto_major avg `0.0031` n `8`; equity avg `0.0136` n `170`; fx avg `0.0117` n `6`; index avg `0.0094` n `27`; metal avg `-0.0032` n `21`; unknown avg `-0.1255` n `1235`
- 24h: commodity avg `0.0571` n `13`; crypto_alt avg `-0.7054` n `240`; crypto_major avg `0.37` n `8`; equity avg `-0.3218` n `170`; fx avg `0.0027` n `6`; index avg `-0.0109` n `27`; metal avg `0.0028` n `21`; unknown avg `204.1212` n `1004`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0826`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0781`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0741`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0711`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0689`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0597`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0572`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0558`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0518`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0511`, n `668`, weak_sample_signal
