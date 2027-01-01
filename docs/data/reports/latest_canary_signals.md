# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T20:37:30.253125+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0618` n `13`; crypto_alt avg `0.0325` n `240`; crypto_major avg `0.0094` n `8`; equity avg `-0.0059` n `212`; fx avg `-0.0108` n `6`; index avg `-0.0043` n `27`; metal avg `-0.0049` n `21`; unknown avg `4.8517` n `1505`
- 1h: commodity avg `0.1494` n `13`; crypto_alt avg `-0.2995` n `240`; crypto_major avg `-0.3536` n `8`; equity avg `-0.0377` n `212`; fx avg `-0.01` n `6`; index avg `-0.0049` n `27`; metal avg `-0.0107` n `21`; unknown avg `13.627` n `1463`
- 4h: commodity avg `0.3933` n `13`; crypto_alt avg `-0.5602` n `240`; crypto_major avg `-0.2295` n `8`; equity avg `-0.0226` n `212`; fx avg `-0.0113` n `6`; index avg `0.0037` n `27`; metal avg `-0.015` n `21`; unknown avg `21.6874` n `1411`
- 24h: commodity avg `0.2686` n `13`; crypto_alt avg `1.5631` n `240`; crypto_major avg `0.8087` n `8`; equity avg `-0.0468` n `212`; fx avg `0.0247` n `6`; index avg `0.0074` n `27`; metal avg `-0.0731` n `21`; unknown avg `0.1103` n `1052`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1421`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.141`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1398`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1293`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.124`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1231`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1201`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1168`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0935`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.093`, n `668`, weak_sample_signal
