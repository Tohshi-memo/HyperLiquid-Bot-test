# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T22:52:37.169299+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.056` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0036` n `13`; crypto_alt avg `-0.4461` n `240`; crypto_major avg `-0.4798` n `8`; equity avg `-0.1006` n `169`; fx avg `-0.0006` n `6`; index avg `-0.0091` n `27`; metal avg `-0.016` n `21`; unknown avg `0.8569` n `1272`
- 1h: commodity avg `-0.0466` n `13`; crypto_alt avg `-0.4806` n `240`; crypto_major avg `-0.4796` n `8`; equity avg `-0.038` n `169`; fx avg `0.0214` n `6`; index avg `0.0082` n `27`; metal avg `0.0084` n `21`; unknown avg `358.9032` n `1250`
- 4h: commodity avg `-0.2224` n `13`; crypto_alt avg `-1.2725` n `240`; crypto_major avg `-1.1486` n `8`; equity avg `-0.9398` n `169`; fx avg `-0.0556` n `6`; index avg `-0.0926` n `27`; metal avg `-0.3383` n `21`; unknown avg `4.0864` n `1174`
- 24h: commodity avg `0.0159` n `13`; crypto_alt avg `-2.4189` n `240`; crypto_major avg `-4.5945` n `8`; equity avg `-5.6326` n `169`; fx avg `-0.1598` n `6`; index avg `-0.6279` n `27`; metal avg `-1.458` n `21`; unknown avg `562.0601` n `1048`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1764`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1496`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1353`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1043`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0892`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.087`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0858`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.082`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0811`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.081`, n `668`, weak_sample_signal
