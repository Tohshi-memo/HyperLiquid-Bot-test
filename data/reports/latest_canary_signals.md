# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T11:07:31.567204+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0` n `13`; crypto_alt avg `-0.2825` n `240`; crypto_major avg `-0.45` n `8`; equity avg `-0.0062` n `198`; fx avg `-0.0083` n `6`; index avg `0.0024` n `27`; metal avg `-0.0005` n `21`; unknown avg `0.9298` n `1350`
- 1h: commodity avg `0.0177` n `13`; crypto_alt avg `-0.0105` n `240`; crypto_major avg `0.1365` n `8`; equity avg `0.1298` n `198`; fx avg `-0.0156` n `6`; index avg `0.0173` n `27`; metal avg `-0.0014` n `21`; unknown avg `0.9367` n `1350`
- 4h: commodity avg `-0.0335` n `13`; crypto_alt avg `0.7109` n `240`; crypto_major avg `0.6043` n `8`; equity avg `0.0003` n `198`; fx avg `-0.0081` n `6`; index avg `-0.0002` n `27`; metal avg `0.0155` n `21`; unknown avg `18.1552` n `1296`
- 24h: commodity avg `-0.3737` n `13`; crypto_alt avg `1.7266` n `240`; crypto_major avg `2.3794` n `8`; equity avg `0.2015` n `198`; fx avg `0.018` n `6`; index avg `-0.0167` n `27`; metal avg `-0.0201` n `21`; unknown avg `0.5552` n `1116`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1295`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0914`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.085`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0799`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0761`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0696`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0684`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.065`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.065`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0607`, n `668`, weak_sample_signal
