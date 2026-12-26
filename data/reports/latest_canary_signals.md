# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T18:22:30.182779+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0197` n `13`; crypto_alt avg `-0.0619` n `240`; crypto_major avg `-0.0635` n `8`; equity avg `-0.0011` n `206`; fx avg `0.0` n `6`; index avg `-0.0005` n `27`; metal avg `-0.0008` n `21`; unknown avg `-0.2812` n `1343`
- 1h: commodity avg `0.014` n `13`; crypto_alt avg `-0.0385` n `240`; crypto_major avg `0.1783` n `8`; equity avg `-0.0988` n `206`; fx avg `0.001` n `6`; index avg `-0.0013` n `27`; metal avg `-0.0049` n `21`; unknown avg `1.633` n `1321`
- 4h: commodity avg `0.0312` n `13`; crypto_alt avg `-0.1318` n `240`; crypto_major avg `0.2533` n `8`; equity avg `0.0467` n `203`; fx avg `0.0131` n `6`; index avg `-0.0051` n `27`; metal avg `-0.0003` n `21`; unknown avg `-0.3812` n `1293`
- 24h: commodity avg `-0.0341` n `13`; crypto_alt avg `-0.2169` n `240`; crypto_major avg `-0.1804` n `8`; equity avg `-0.1855` n `203`; fx avg `0.0534` n `6`; index avg `-0.0052` n `27`; metal avg `-0.0112` n `21`; unknown avg `116.1612` n `999`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1161`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0958`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0892`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0883`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0863`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0849`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0797`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0781`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0757`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0687`, n `668`, weak_sample_signal
