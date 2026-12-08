# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T19:52:25.469894+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.5132` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0866` n `13`; crypto_alt avg `0.0618` n `240`; crypto_major avg `-0.0091` n `8`; equity avg `0.0338` n `169`; fx avg `0.0023` n `6`; index avg `0.0045` n `27`; metal avg `-0.0142` n `21`; unknown avg `0.2165` n `1273`
- 1h: commodity avg `-0.0099` n `13`; crypto_alt avg `-0.2828` n `240`; crypto_major avg `-0.328` n `8`; equity avg `0.0347` n `169`; fx avg `0.007` n `6`; index avg `0.0095` n `27`; metal avg `0.0293` n `21`; unknown avg `5.0084` n `1259`
- 4h: commodity avg `0.0326` n `13`; crypto_alt avg `0.285` n `240`; crypto_major avg `1.5774` n `8`; equity avg `0.6913` n `169`; fx avg `0.0036` n `6`; index avg `0.0621` n `27`; metal avg `0.0642` n `21`; unknown avg `26.9003` n `1244`
- 24h: commodity avg `0.1574` n `13`; crypto_alt avg `0.7692` n `240`; crypto_major avg `0.0445` n `8`; equity avg `4.8787` n `169`; fx avg `0.1322` n `6`; index avg `0.1635` n `27`; metal avg `-0.0771` n `21`; unknown avg `10.8006` n `1136`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1341`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.129`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1097`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1082`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0991`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0933`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.09`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0836`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0812`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0782`, n `668`, weak_sample_signal
