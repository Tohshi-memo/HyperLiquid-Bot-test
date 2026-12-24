# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T21:52:42.444398+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.3449` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0019` n `13`; crypto_alt avg `0.2525` n `240`; crypto_major avg `0.1877` n `8`; equity avg `0.0551` n `198`; fx avg `0.0091` n `6`; index avg `0.004` n `27`; metal avg `0.004` n `21`; unknown avg `1.4509` n `1362`
- 1h: commodity avg `-0.0128` n `13`; crypto_alt avg `0.3045` n `240`; crypto_major avg `0.3603` n `8`; equity avg `0.1117` n `198`; fx avg `0.0082` n `6`; index avg `0.0146` n `27`; metal avg `0.0142` n `21`; unknown avg `136.9966` n `1208`
- 4h: commodity avg `-0.0593` n `13`; crypto_alt avg `-0.975` n `240`; crypto_major avg `-1.3626` n `8`; equity avg `-0.2796` n `198`; fx avg `-0.0037` n `6`; index avg `-0.0177` n `27`; metal avg `0.0549` n `21`; unknown avg `2.4571` n `1192`
- 24h: commodity avg `-0.5572` n `13`; crypto_alt avg `1.8945` n `240`; crypto_major avg `2.0954` n `8`; equity avg `0.3153` n `197`; fx avg `0.0663` n `6`; index avg `-0.0474` n `27`; metal avg `0.242` n `21`; unknown avg `22.2913` n `1093`

## Correlations

- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1334`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1322`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1101`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1098`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0809`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0774`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0717`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0716`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0599`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0597`, n `668`, weak_sample_signal
