# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T06:37:41.423551+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0079` n `13`; crypto_alt avg `-0.2612` n `240`; crypto_major avg `-0.3331` n `8`; equity avg `-0.1744` n `206`; fx avg `-0.0029` n `6`; index avg `-0.014` n `27`; metal avg `-0.0312` n `21`; unknown avg `0.8315` n `1506`
- 1h: commodity avg `-0.2359` n `13`; crypto_alt avg `-0.2356` n `240`; crypto_major avg `-0.0562` n `8`; equity avg `-0.0572` n `206`; fx avg `-0.0214` n `6`; index avg `-0.0033` n `27`; metal avg `0.0467` n `21`; unknown avg `113.3421` n `1454`
- 4h: commodity avg `-0.2832` n `13`; crypto_alt avg `1.3865` n `240`; crypto_major avg `1.1567` n `8`; equity avg `0.2474` n `206`; fx avg `-0.0759` n `6`; index avg `0.0309` n `27`; metal avg `0.1969` n `21`; unknown avg `2.5434` n `1428`
- 24h: commodity avg `-0.8513` n `13`; crypto_alt avg `0.4601` n `240`; crypto_major avg `-1.3431` n `8`; equity avg `-1.2313` n `206`; fx avg `-0.1362` n `6`; index avg `-0.0778` n `27`; metal avg `-0.4271` n `21`; unknown avg `1.1582` n `1080`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1635`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1514`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1421`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1345`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1088`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.099`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0904`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0903`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0848`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0806`, n `668`, weak_sample_signal
