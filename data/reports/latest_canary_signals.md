# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T11:07:39.372611+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.31` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0091` n `13`; crypto_alt avg `0.1264` n `240`; crypto_major avg `0.2024` n `8`; equity avg `0.1889` n `169`; fx avg `-0.0046` n `6`; index avg `0.0114` n `27`; metal avg `0.0048` n `21`; unknown avg `0.2232` n `1258`
- 1h: commodity avg `-0.0553` n `13`; crypto_alt avg `0.3217` n `240`; crypto_major avg `0.5876` n `8`; equity avg `0.3447` n `169`; fx avg `0.0086` n `6`; index avg `0.0191` n `27`; metal avg `-0.0153` n `21`; unknown avg `2.1692` n `1254`
- 4h: commodity avg `-0.1569` n `13`; crypto_alt avg `0.5948` n `240`; crypto_major avg `1.6414` n `8`; equity avg `0.3264` n `169`; fx avg `0.0586` n `6`; index avg `0.0236` n `27`; metal avg `0.1761` n `21`; unknown avg `68.1691` n `1152`
- 24h: commodity avg `-0.4789` n `13`; crypto_alt avg `-1.6322` n `240`; crypto_major avg `0.7625` n `8`; equity avg `-1.552` n `169`; fx avg `0.1197` n `6`; index avg `-0.0939` n `27`; metal avg `-0.0325` n `21`; unknown avg `0.9133` n `1076`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.186`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1182`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.109`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1064`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0934`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0878`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0852`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0744`, n `668`, weak_sample_signal
