# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T19:22:46.504451+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0109` n `13`; crypto_alt avg `0.017` n `240`; crypto_major avg `0.0623` n `8`; equity avg `-0.0427` n `170`; fx avg `0.0009` n `6`; index avg `0.0108` n `27`; metal avg `0.0412` n `21`; unknown avg `-0.3043` n `1279`
- 1h: commodity avg `0.0405` n `13`; crypto_alt avg `-0.0388` n `240`; crypto_major avg `-0.2159` n `8`; equity avg `0.019` n `170`; fx avg `0.0072` n `6`; index avg `0.0064` n `27`; metal avg `-0.0344` n `21`; unknown avg `-0.2374` n `1259`
- 4h: commodity avg `0.1533` n `13`; crypto_alt avg `1.4617` n `240`; crypto_major avg `1.1409` n `8`; equity avg `1.045` n `170`; fx avg `0.0345` n `6`; index avg `0.1572` n `27`; metal avg `0.2705` n `21`; unknown avg `96.9643` n `1244`
- 24h: commodity avg `0.3024` n `13`; crypto_alt avg `6.1038` n `240`; crypto_major avg `6.0534` n `8`; equity avg `5.4198` n `170`; fx avg `-0.1304` n `6`; index avg `0.5049` n `27`; metal avg `0.8811` n `21`; unknown avg `115.5145` n `1096`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1937`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1881`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1797`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1638`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1581`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1556`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0914`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0765`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0645`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0567`, n `668`, weak_sample_signal
