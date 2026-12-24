# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T20:07:33.279576+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.9398` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.8707` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0047` n `13`; crypto_alt avg `-0.0648` n `240`; crypto_major avg `-0.0177` n `8`; equity avg `-0.0204` n `198`; fx avg `-0.0058` n `6`; index avg `-0.0025` n `27`; metal avg `-0.0043` n `21`; unknown avg `0.211` n `1340`
- 1h: commodity avg `-0.0309` n `13`; crypto_alt avg `-0.2859` n `240`; crypto_major avg `-0.3015` n `8`; equity avg `-0.0615` n `198`; fx avg `-0.0151` n `6`; index avg `-0.0043` n `27`; metal avg `-0.0045` n `21`; unknown avg `-0.4138` n `1340`
- 4h: commodity avg `-0.0581` n `13`; crypto_alt avg `-1.5727` n `240`; crypto_major avg `-1.9432` n `8`; equity avg `-0.6512` n `198`; fx avg `-0.0149` n `6`; index avg `-0.0725` n `27`; metal avg `-0.0034` n `21`; unknown avg `8.2367` n `1336`
- 24h: commodity avg `-0.5929` n `13`; crypto_alt avg `0.9789` n `240`; crypto_major avg `1.0286` n `8`; equity avg `0.6285` n `197`; fx avg `0.0614` n `6`; index avg `0.0172` n `27`; metal avg `0.3926` n `21`; unknown avg `23.1942` n `1075`

## Correlations

- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1373`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1334`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1129`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1059`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0805`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0773`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.073`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.072`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0642`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0636`, n `668`, weak_sample_signal
