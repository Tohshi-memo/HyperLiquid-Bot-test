# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T23:37:35.665143+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0091` n `13`; crypto_alt avg `0.1891` n `240`; crypto_major avg `0.2587` n `8`; equity avg `0.0496` n `198`; fx avg `-0.0015` n `6`; index avg `0.0042` n `27`; metal avg `0.0116` n `21`; unknown avg `0.093` n `1370`
- 1h: commodity avg `-0.0046` n `13`; crypto_alt avg `0.104` n `240`; crypto_major avg `0.0718` n `8`; equity avg `0.0304` n `198`; fx avg `-0.0011` n `6`; index avg `0.0088` n `27`; metal avg `0.0049` n `21`; unknown avg `-0.7207` n `1350`
- 4h: commodity avg `-0.0198` n `13`; crypto_alt avg `1.1919` n `240`; crypto_major avg `1.4937` n `8`; equity avg `0.3702` n `198`; fx avg `0.0044` n `6`; index avg `0.0156` n `27`; metal avg `0.0252` n `21`; unknown avg `0.7189` n `1188`
- 24h: commodity avg `-0.5363` n `13`; crypto_alt avg `2.2758` n `240`; crypto_major avg `2.7409` n `8`; equity avg `0.5042` n `197`; fx avg `0.074` n `6`; index avg `-0.0367` n `27`; metal avg `0.2974` n `21`; unknown avg `0.4568` n `1089`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1321`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1246`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1107`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1021`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0789`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0733`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0722`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0603`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0572`, n `668`, weak_sample_signal
