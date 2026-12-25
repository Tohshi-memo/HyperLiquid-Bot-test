# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T08:22:33.978975+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0088` n `13`; crypto_alt avg `-0.191` n `240`; crypto_major avg `-0.3272` n `8`; equity avg `-0.027` n `198`; fx avg `0.0014` n `6`; index avg `-0.0014` n `27`; metal avg `-0.0013` n `21`; unknown avg `0.7374` n `1370`
- 1h: commodity avg `-0.0146` n `13`; crypto_alt avg `0.2019` n `240`; crypto_major avg `-0.1527` n `8`; equity avg `-0.0553` n `198`; fx avg `0.0105` n `6`; index avg `-0.0036` n `27`; metal avg `0.008` n `21`; unknown avg `20.9077` n `1294`
- 4h: commodity avg `0.0589` n `13`; crypto_alt avg `0.5218` n `240`; crypto_major avg `0.4391` n `8`; equity avg `-0.0868` n `198`; fx avg `0.0198` n `6`; index avg `-0.0279` n `27`; metal avg `0.0201` n `21`; unknown avg `19.061` n `1268`
- 24h: commodity avg `-0.2865` n `13`; crypto_alt avg `1.6405` n `240`; crypto_major avg `1.5198` n `8`; equity avg `0.2677` n `198`; fx avg `0.0282` n `6`; index avg `-0.0241` n `27`; metal avg `-0.1009` n `21`; unknown avg `180.6004` n `1110`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1283`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1026`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0898`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0761`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0757`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0747`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0736`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0665`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0665`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0653`, n `668`, weak_sample_signal
