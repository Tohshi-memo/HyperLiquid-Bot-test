# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T00:07:47.651687+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0001` n `13`; crypto_alt avg `-0.0063` n `240`; crypto_major avg `-0.0027` n `8`; equity avg `-0.2582` n `170`; fx avg `-0.0471` n `6`; index avg `-0.0375` n `27`; metal avg `-0.0361` n `21`; unknown avg `0.0374` n `1254`
- 1h: commodity avg `-0.0064` n `13`; crypto_alt avg `0.3165` n `240`; crypto_major avg `0.0891` n `8`; equity avg `-0.3006` n `170`; fx avg `-0.0583` n `6`; index avg `-0.0632` n `27`; metal avg `-0.0012` n `21`; unknown avg `0.2994` n `1248`
- 4h: commodity avg `0.0453` n `13`; crypto_alt avg `0.7249` n `240`; crypto_major avg `0.4913` n `8`; equity avg `0.1995` n `170`; fx avg `-0.0494` n `6`; index avg `-0.0142` n `27`; metal avg `0.1172` n `21`; unknown avg `0.309` n `1172`
- 24h: commodity avg `0.917` n `13`; crypto_alt avg `0.8013` n `240`; crypto_major avg `-0.1521` n `8`; equity avg `4.2775` n `170`; fx avg `-0.1392` n `6`; index avg `0.4922` n `27`; metal avg `-0.0561` n `21`; unknown avg `2.6798` n `1105`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1583`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0828`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.078`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0711`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0646`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0579`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0551`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.053`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0478`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0424`, n `668`, weak_sample_signal
