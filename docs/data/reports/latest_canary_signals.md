# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T08:52:32.513356+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.011` n `13`; crypto_alt avg `0.0336` n `240`; crypto_major avg `0.0439` n `8`; equity avg `-0.0024` n `198`; fx avg `0.0008` n `6`; index avg `0.001` n `27`; metal avg `0.0031` n `21`; unknown avg `-0.0594` n `1374`
- 1h: commodity avg `-0.0425` n `13`; crypto_alt avg `-0.0523` n `240`; crypto_major avg `-0.0268` n `8`; equity avg `0.0173` n `198`; fx avg `-0.0013` n `6`; index avg `0.0018` n `27`; metal avg `0.0073` n `21`; unknown avg `123.4461` n `1302`
- 4h: commodity avg `-0.0349` n `13`; crypto_alt avg `-0.0554` n `240`; crypto_major avg `0.413` n `8`; equity avg `0.0926` n `198`; fx avg `-0.0057` n `6`; index avg `0.0017` n `27`; metal avg `0.0148` n `21`; unknown avg `127.1672` n `1266`
- 24h: commodity avg `0.0062` n `13`; crypto_alt avg `-1.1868` n `240`; crypto_major avg `-1.8141` n `8`; equity avg `-0.1913` n `198`; fx avg `-0.0005` n `6`; index avg `-0.0139` n `27`; metal avg `0.0286` n `21`; unknown avg `165.361` n `1036`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1184`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.091`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0894`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0864`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0859`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0824`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0749`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0731`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0728`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0656`, n `668`, weak_sample_signal
