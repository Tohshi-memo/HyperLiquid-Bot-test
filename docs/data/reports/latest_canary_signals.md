# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T02:52:27.964456+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.8229` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0398` n `13`; crypto_alt avg `-0.0374` n `240`; crypto_major avg `-0.1434` n `8`; equity avg `-0.0643` n `170`; fx avg `-0.0127` n `6`; index avg `-0.0101` n `27`; metal avg `-0.069` n `21`; unknown avg `-0.2989` n `1278`
- 1h: commodity avg `0.1549` n `13`; crypto_alt avg `0.6194` n `240`; crypto_major avg `-0.0508` n `8`; equity avg `0.4206` n `170`; fx avg `-0.0367` n `6`; index avg `0.0361` n `27`; metal avg `0.0449` n `21`; unknown avg `-0.5352` n `1264`
- 4h: commodity avg `0.2373` n `13`; crypto_alt avg `1.902` n `240`; crypto_major avg `2.0484` n `8`; equity avg `0.7572` n `170`; fx avg `-0.0762` n `6`; index avg `0.0136` n `27`; metal avg `0.2255` n `21`; unknown avg `2.258` n `1224`
- 24h: commodity avg `0.8881` n `13`; crypto_alt avg `0.6262` n `240`; crypto_major avg `0.4893` n `8`; equity avg `4.2207` n `170`; fx avg `-0.2014` n `6`; index avg `0.3317` n `27`; metal avg `0.0932` n `21`; unknown avg `2.1151` n `1105`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1668`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0882`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0745`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0681`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0672`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0468`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0462`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0425`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0312`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0311`, n `668`, weak_sample_signal
