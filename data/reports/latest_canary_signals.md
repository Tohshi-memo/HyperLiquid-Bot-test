# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T00:22:30.188000+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0013` n `13`; crypto_alt avg `0.0178` n `240`; crypto_major avg `0.1346` n `8`; equity avg `0.0329` n `206`; fx avg `0.0072` n `6`; index avg `0.0028` n `27`; metal avg `0.0191` n `21`; unknown avg `-0.0935` n `1365`
- 1h: commodity avg `-0.0337` n `13`; crypto_alt avg `-0.0477` n `240`; crypto_major avg `0.2332` n `8`; equity avg `0.005` n `206`; fx avg `-0.0263` n `6`; index avg `0.002` n `27`; metal avg `-0.001` n `21`; unknown avg `0.2326` n `1333`
- 4h: commodity avg `-0.0728` n `13`; crypto_alt avg `-0.1439` n `240`; crypto_major avg `-0.0029` n `8`; equity avg `0.0874` n `206`; fx avg `-0.0202` n `6`; index avg `-0.001` n `27`; metal avg `-0.0007` n `21`; unknown avg `1.2523` n `1233`
- 24h: commodity avg `-0.1002` n `13`; crypto_alt avg `-1.0618` n `240`; crypto_major avg `-0.7784` n `8`; equity avg `0.2683` n `203`; fx avg `-0.0107` n `6`; index avg `-0.012` n `27`; metal avg `0.0253` n `21`; unknown avg `101.3802` n `1081`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.115`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1008`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0971`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.092`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0859`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0844`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0823`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0775`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0766`, n `668`, weak_sample_signal
