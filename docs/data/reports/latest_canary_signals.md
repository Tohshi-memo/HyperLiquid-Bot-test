# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T17:07:31.375070+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0065` n `13`; crypto_alt avg `-0.1623` n `240`; crypto_major avg `-0.1903` n `8`; equity avg `-0.1625` n `206`; fx avg `-0.0068` n `6`; index avg `-0.0206` n `27`; metal avg `-0.0329` n `21`; unknown avg `0.2545` n `1481`
- 1h: commodity avg `-0.1001` n `13`; crypto_alt avg `-0.4131` n `240`; crypto_major avg `-0.3214` n `8`; equity avg `-0.2736` n `206`; fx avg `-0.0211` n `6`; index avg `-0.0362` n `27`; metal avg `-0.1478` n `21`; unknown avg `0.9938` n `1467`
- 4h: commodity avg `-0.3092` n `13`; crypto_alt avg `-0.781` n `240`; crypto_major avg `-0.6656` n `8`; equity avg `-1.3748` n `206`; fx avg `0.0313` n `6`; index avg `-0.1815` n `27`; metal avg `-0.0733` n `21`; unknown avg `10.2139` n `1448`
- 24h: commodity avg `-0.9236` n `13`; crypto_alt avg `1.3325` n `240`; crypto_major avg `-0.3242` n `8`; equity avg `-1.3044` n `206`; fx avg `-0.0918` n `6`; index avg `-0.1254` n `27`; metal avg `-0.4221` n `21`; unknown avg `1.1062` n `1070`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.174`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1613`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1247`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1184`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1157`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1075`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0944`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.0901`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0859`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0844`, n `668`, weak_sample_signal
