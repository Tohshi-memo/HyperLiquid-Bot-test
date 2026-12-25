# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T05:52:25.014899+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `73.91` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `0.0044` n `13`; crypto_alt avg `0.009` n `240`; crypto_major avg `0.035` n `8`; equity avg `-0.0125` n `198`; fx avg `0.004` n `6`; index avg `-0.0074` n `27`; metal avg `-0.0042` n `21`; unknown avg `1.6107` n `1368`
- 1h: commodity avg `0.0205` n `13`; crypto_alt avg `0.4046` n `240`; crypto_major avg `0.582` n `8`; equity avg `-0.0374` n `198`; fx avg `0.0094` n `6`; index avg `-0.0116` n `27`; metal avg `0.0064` n `21`; unknown avg `3.8892` n `1346`
- 4h: commodity avg `-0.0486` n `13`; crypto_alt avg `0.2954` n `240`; crypto_major avg `0.316` n `8`; equity avg `-0.2585` n `198`; fx avg `0.0049` n `6`; index avg `-0.0257` n `27`; metal avg `0.0059` n `21`; unknown avg `1.6701` n `1334`
- 24h: commodity avg `-0.4734` n `13`; crypto_alt avg `2.091` n `240`; crypto_major avg `2.2141` n `8`; equity avg `0.4741` n `198`; fx avg `0.054` n `6`; index avg `-0.0235` n `27`; metal avg `0.0228` n `21`; unknown avg `3.5514` n `1118`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.135`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1133`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.096`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0798`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0785`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0772`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0676`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0632`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.063`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0579`, n `668`, weak_sample_signal
