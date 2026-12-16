# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T21:07:29.261433+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0112` n `13`; crypto_alt avg `-0.1705` n `240`; crypto_major avg `-0.2657` n `8`; equity avg `-0.2049` n `170`; fx avg `0.012` n `6`; index avg `-0.0302` n `27`; metal avg `-0.0264` n `21`; unknown avg `0.2237` n `1222`
- 1h: commodity avg `0.0062` n `13`; crypto_alt avg `0.0529` n `240`; crypto_major avg `-0.1892` n `8`; equity avg `0.0379` n `170`; fx avg `0.0172` n `6`; index avg `0.0048` n `27`; metal avg `0.0145` n `21`; unknown avg `0.6878` n `1222`
- 4h: commodity avg `0.1707` n `13`; crypto_alt avg `0.8963` n `240`; crypto_major avg `1.2483` n `8`; equity avg `1.756` n `170`; fx avg `-0.0048` n `6`; index avg `0.1785` n `27`; metal avg `0.2722` n `21`; unknown avg `2.6018` n `1210`
- 24h: commodity avg `0.8914` n `13`; crypto_alt avg `-0.8311` n `240`; crypto_major avg `-2.7768` n `8`; equity avg `3.1112` n `170`; fx avg `-0.0144` n `6`; index avg `0.3203` n `27`; metal avg `-0.3348` n `21`; unknown avg `133.3712` n `1143`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.0851`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0782`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0581`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.057`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0491`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0484`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.043`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0424`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0411`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0395`, n `668`, weak_sample_signal
