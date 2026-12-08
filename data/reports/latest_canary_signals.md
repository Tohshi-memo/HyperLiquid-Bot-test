# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T03:37:30.275315+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-2.0558` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0127` n `13`; crypto_alt avg `0.196` n `240`; crypto_major avg `0.2545` n `8`; equity avg `0.3017` n `169`; fx avg `0.0044` n `6`; index avg `0.0352` n `27`; metal avg `0.0474` n `21`; unknown avg `0.139` n `1272`
- 1h: commodity avg `0.0313` n `13`; crypto_alt avg `-0.1826` n `240`; crypto_major avg `-0.4219` n `8`; equity avg `0.0748` n `169`; fx avg `0.0409` n `6`; index avg `-0.0207` n `27`; metal avg `-0.0491` n `21`; unknown avg `-0.6373` n `1254`
- 4h: commodity avg `0.0392` n `13`; crypto_alt avg `0.3216` n `240`; crypto_major avg `-0.5507` n `8`; equity avg `1.5051` n `169`; fx avg `0.0675` n `6`; index avg `0.1393` n `27`; metal avg `0.1298` n `21`; unknown avg `7.9313` n `1244`
- 24h: commodity avg `-1.1276` n `13`; crypto_alt avg `0.4784` n `240`; crypto_major avg `-1.489` n `8`; equity avg `2.2576` n `169`; fx avg `0.0572` n `6`; index avg `-0.0444` n `27`; metal avg `-0.0888` n `21`; unknown avg `16.3498` n `1002`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1436`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1268`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1232`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1111`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.1064`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0947`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0945`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0898`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0862`, n `668`, weak_sample_signal
