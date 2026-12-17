# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T07:07:27.981170+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0219` n `13`; crypto_alt avg `0.0651` n `240`; crypto_major avg `-0.0032` n `8`; equity avg `-0.1507` n `170`; fx avg `0.02` n `6`; index avg `-0.0262` n `27`; metal avg `0.0013` n `21`; unknown avg `0.1244` n `1260`
- 1h: commodity avg `-0.0864` n `13`; crypto_alt avg `0.0739` n `240`; crypto_major avg `0.3298` n `8`; equity avg `-0.0287` n `170`; fx avg `0.0008` n `6`; index avg `-0.0144` n `27`; metal avg `0.0391` n `21`; unknown avg `0.1167` n `1256`
- 4h: commodity avg `-0.1039` n `13`; crypto_alt avg `0.8044` n `240`; crypto_major avg `0.5547` n `8`; equity avg `0.3639` n `170`; fx avg `-0.0356` n `6`; index avg `-0.0086` n `27`; metal avg `0.209` n `21`; unknown avg `-0.3583` n `1208`
- 24h: commodity avg `0.8934` n `13`; crypto_alt avg `2.3368` n `240`; crypto_major avg `2.2372` n `8`; equity avg `3.5494` n `170`; fx avg `-0.1713` n `6`; index avg `0.3059` n `27`; metal avg `0.3627` n `21`; unknown avg `2.2453` n `1077`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1808`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0884`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0718`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0717`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0669`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0584`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0456`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0411`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0309`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0297`, n `668`, weak_sample_signal
