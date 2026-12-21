# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T15:52:47.309944+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0733` n `13`; crypto_alt avg `0.004` n `240`; crypto_major avg `0.3188` n `8`; equity avg `0.1437` n `187`; fx avg `-0.0032` n `6`; index avg `0.0126` n `27`; metal avg `0.0734` n `21`; unknown avg `1.1775` n `1291`
- 1h: commodity avg `-0.0845` n `13`; crypto_alt avg `-0.2378` n `240`; crypto_major avg `0.4262` n `8`; equity avg `0.0715` n `187`; fx avg `-0.0293` n `6`; index avg `0.0104` n `27`; metal avg `-0.0175` n `21`; unknown avg `-0.1932` n `1271`
- 4h: commodity avg `0.1158` n `13`; crypto_alt avg `-0.8028` n `240`; crypto_major avg `-0.3244` n `8`; equity avg `-1.1335` n `186`; fx avg `0.032` n `6`; index avg `-0.1223` n `27`; metal avg `-0.1354` n `21`; unknown avg `0.4034` n `1259`
- 24h: commodity avg `0.0814` n `13`; crypto_alt avg `-3.427` n `240`; crypto_major avg `-2.2416` n `8`; equity avg `-0.0262` n `186`; fx avg `-0.1035` n `6`; index avg `0.0177` n `27`; metal avg `-0.1818` n `21`; unknown avg `-0.7662` n `863`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.125`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0896`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0822`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0763`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.076`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0741`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0705`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0679`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0593`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0571`, n `668`, weak_sample_signal
