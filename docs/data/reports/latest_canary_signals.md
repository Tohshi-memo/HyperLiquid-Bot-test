# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T04:07:27.756247+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.05` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0516` n `13`; crypto_alt avg `0.1316` n `240`; crypto_major avg `0.362` n `8`; equity avg `0.0378` n `169`; fx avg `0.0204` n `6`; index avg `0.0065` n `27`; metal avg `0.0533` n `21`; unknown avg `0.4224` n `1246`
- 1h: commodity avg `0.014` n `13`; crypto_alt avg `0.1958` n `240`; crypto_major avg `0.569` n `8`; equity avg `0.0587` n `169`; fx avg `0.0091` n `6`; index avg `0.0158` n `27`; metal avg `0.1014` n `21`; unknown avg `8.4372` n `1246`
- 4h: commodity avg `-0.0666` n `13`; crypto_alt avg `-0.7213` n `240`; crypto_major avg `-0.2906` n `8`; equity avg `-0.4411` n `169`; fx avg `-0.01` n `6`; index avg `0.0166` n `27`; metal avg `0.2378` n `21`; unknown avg `43.2918` n `1256`
- 24h: commodity avg `0.1468` n `13`; crypto_alt avg `-0.6133` n `240`; crypto_major avg `0.0431` n `8`; equity avg `-1.6317` n `169`; fx avg `0.0785` n `6`; index avg `-0.0325` n `27`; metal avg `-0.2016` n `21`; unknown avg `0.6146` n `1080`

## Correlations

- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1214`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1152`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.111`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.1075`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1015`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0991`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0961`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0891`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0799`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0788`, n `668`, weak_sample_signal
