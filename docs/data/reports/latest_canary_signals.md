# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T20:07:32.283102+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.058` n `13`; crypto_alt avg `0.0732` n `240`; crypto_major avg `0.052` n `8`; equity avg `0.0491` n `169`; fx avg `0.0014` n `6`; index avg `0.0148` n `27`; metal avg `0.0561` n `21`; unknown avg `0.9874` n `1242`
- 1h: commodity avg `-0.2001` n `13`; crypto_alt avg `0.2067` n `240`; crypto_major avg `0.1615` n `8`; equity avg `-0.3158` n `169`; fx avg `-0.0049` n `6`; index avg `-0.0072` n `27`; metal avg `0.084` n `21`; unknown avg `24.375` n `1230`
- 4h: commodity avg `-0.5149` n `13`; crypto_alt avg `-0.2064` n `240`; crypto_major avg `-0.9081` n `8`; equity avg `-0.3497` n `169`; fx avg `0.0086` n `6`; index avg `-0.0052` n `27`; metal avg `0.0947` n `21`; unknown avg `2.5664` n `1236`
- 24h: commodity avg `-0.8887` n `13`; crypto_alt avg `0.5494` n `240`; crypto_major avg `-1.077` n `8`; equity avg `-4.2253` n `169`; fx avg `-0.083` n `6`; index avg `-0.3358` n `27`; metal avg `-0.3858` n `21`; unknown avg `161.1458` n `1025`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1586`, n `669`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1206`, n `669`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1081`, n `669`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1075`, n `669`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1014`, n `669`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1006`, n `669`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0892`, n `669`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0842`, n `669`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0827`, n `669`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0817`, n `669`, weak_sample_signal
