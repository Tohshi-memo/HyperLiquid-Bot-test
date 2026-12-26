# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T04:52:38.331486+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.9083` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.8985` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-1.7066` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0017` n `13`; crypto_alt avg `-0.0252` n `240`; crypto_major avg `-0.0467` n `8`; equity avg `-0.0051` n `198`; fx avg `0.0007` n `6`; index avg `-0.0004` n `27`; metal avg `-0.0019` n `21`; unknown avg `-0.4918` n `1372`
- 1h: commodity avg `-0.0029` n `13`; crypto_alt avg `-0.523` n `240`; crypto_major avg `-0.7219` n `8`; equity avg `-0.0971` n `198`; fx avg `0.0022` n `6`; index avg `-0.0037` n `27`; metal avg `-0.0079` n `21`; unknown avg `1.022` n `1346`
- 4h: commodity avg `-0.052` n `13`; crypto_alt avg `-1.033` n `240`; crypto_major avg `-1.9148` n `8`; equity avg `-0.2082` n `198`; fx avg `0.0144` n `6`; index avg `-0.0163` n `27`; metal avg `-0.0065` n `21`; unknown avg `12.0175` n `1334`
- 24h: commodity avg `0.1117` n `13`; crypto_alt avg `-0.3783` n `240`; crypto_major avg `-1.2461` n `8`; equity avg `-0.3727` n `198`; fx avg `0.0227` n `6`; index avg `-0.0499` n `27`; metal avg `0.0359` n `21`; unknown avg `10.5881` n `1068`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1163`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0899`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0891`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0888`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0854`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0815`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0744`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0734`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0726`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0667`, n `668`, weak_sample_signal
