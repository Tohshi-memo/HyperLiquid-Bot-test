# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T06:37:31.974716+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0061` n `13`; crypto_alt avg `-0.0023` n `240`; crypto_major avg `0.0364` n `8`; equity avg `0.0012` n `198`; fx avg `-0.001` n `6`; index avg `0.0008` n `27`; metal avg `0.0016` n `21`; unknown avg `-0.2839` n `1364`
- 1h: commodity avg `0.011` n `13`; crypto_alt avg `0.0116` n `240`; crypto_major avg `0.1406` n `8`; equity avg `0.0448` n `198`; fx avg `0.0041` n `6`; index avg `-0.0056` n `27`; metal avg `-0.0039` n `21`; unknown avg `1.4983` n `1328`
- 4h: commodity avg `-0.0283` n `13`; crypto_alt avg `0.2694` n `240`; crypto_major avg `0.3622` n `8`; equity avg `-0.1121` n `198`; fx avg `0.0141` n `6`; index avg `-0.0167` n `27`; metal avg `0.0078` n `21`; unknown avg `1.8364` n `1314`
- 24h: commodity avg `-0.4056` n `13`; crypto_alt avg `2.1572` n `240`; crypto_major avg `2.3905` n `8`; equity avg `0.5809` n `198`; fx avg `0.0343` n `6`; index avg `-0.0036` n `27`; metal avg `-0.1039` n `21`; unknown avg `0.6701` n `1116`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1334`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1122`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0953`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0799`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0762`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0743`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0678`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0665`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0634`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.059`, n `668`, weak_sample_signal
