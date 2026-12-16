# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T23:22:44.443671+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0251` n `13`; crypto_alt avg `0.0431` n `240`; crypto_major avg `-0.0158` n `8`; equity avg `0.0342` n `170`; fx avg `-0.0052` n `6`; index avg `0.0005` n `27`; metal avg `0.0869` n `21`; unknown avg `-0.0369` n `1272`
- 1h: commodity avg `-0.047` n `13`; crypto_alt avg `0.0809` n `240`; crypto_major avg `0.1781` n `8`; equity avg `0.1799` n `170`; fx avg `-0.0148` n `6`; index avg `0.0072` n `27`; metal avg `0.134` n `21`; unknown avg `-0.0144` n `1236`
- 4h: commodity avg `0.0896` n `13`; crypto_alt avg `0.4446` n `240`; crypto_major avg `0.6098` n `8`; equity avg `0.9017` n `170`; fx avg `0.0076` n `6`; index avg `0.0686` n `27`; metal avg `0.2705` n `21`; unknown avg `0.6427` n `1172`
- 24h: commodity avg `0.8477` n `13`; crypto_alt avg `0.2009` n `240`; crypto_major avg `-0.7114` n `8`; equity avg `3.9509` n `170`; fx avg `-0.0226` n `6`; index avg `0.4276` n `27`; metal avg `-0.0562` n `21`; unknown avg `1.5423` n `1101`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.157`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0846`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0842`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0733`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0683`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0635`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0567`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.056`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0494`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0423`, n `668`, weak_sample_signal
