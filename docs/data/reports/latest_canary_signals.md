# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T05:07:32.879902+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `73.0` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `0.0125` n `13`; crypto_alt avg `0.2053` n `240`; crypto_major avg `0.2271` n `8`; equity avg `0.0204` n `198`; fx avg `0.0029` n `6`; index avg `0.0025` n `27`; metal avg `0.0052` n `21`; unknown avg `0.6681` n `1346`
- 1h: commodity avg `-0.0226` n `13`; crypto_alt avg `0.1989` n `240`; crypto_major avg `0.1541` n `8`; equity avg `0.0608` n `198`; fx avg `0.0058` n `6`; index avg `0.0066` n `27`; metal avg `0.0083` n `21`; unknown avg `1.0574` n `1348`
- 4h: commodity avg `-0.0795` n `13`; crypto_alt avg `0.2534` n `240`; crypto_major avg `0.2515` n `8`; equity avg `-0.1899` n `198`; fx avg `0.0008` n `6`; index avg `-0.0044` n `27`; metal avg `0.0028` n `21`; unknown avg `-0.0552` n `1338`
- 24h: commodity avg `-0.4834` n `13`; crypto_alt avg `2.6907` n `240`; crypto_major avg `2.6316` n `8`; equity avg `0.8617` n `198`; fx avg `0.0471` n `6`; index avg `0.0332` n `27`; metal avg `0.0541` n `21`; unknown avg `0.2219` n `1108`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1369`, n `669`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.114`, n `669`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0983`, n `669`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0822`, n `669`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0816`, n `669`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0813`, n `669`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0662`, n `669`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0643`, n `669`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0575`, n `669`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.057`, n `669`, weak_sample_signal
