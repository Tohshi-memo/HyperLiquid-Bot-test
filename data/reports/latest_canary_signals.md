# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T06:22:22.724397+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0012` n `13`; crypto_alt avg `-0.138` n `240`; crypto_major avg `-0.3225` n `8`; equity avg `-0.0626` n `169`; fx avg `-0.0016` n `6`; index avg `-0.0096` n `27`; metal avg `-0.0007` n `21`; unknown avg `18.6423` n `1269`
- 1h: commodity avg `-0.0011` n `13`; crypto_alt avg `-0.5248` n `240`; crypto_major avg `-0.5391` n `8`; equity avg `-0.1445` n `169`; fx avg `-0.0016` n `6`; index avg `-0.022` n `27`; metal avg `-0.0047` n `21`; unknown avg `18.9983` n `1237`
- 4h: commodity avg `0.0272` n `13`; crypto_alt avg `-0.3323` n `240`; crypto_major avg `0.4422` n `8`; equity avg `0.1203` n `169`; fx avg `0.0004` n `6`; index avg `0.0051` n `27`; metal avg `0.0237` n `21`; unknown avg `13.4659` n `1215`
- 24h: commodity avg `0.0703` n `13`; crypto_alt avg `-0.8598` n `240`; crypto_major avg `-0.756` n `8`; equity avg `-0.2774` n `169`; fx avg `0.0404` n `6`; index avg `-0.1043` n `27`; metal avg `-0.0256` n `21`; unknown avg `251.9379` n `1043`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1289`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1019`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1016`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0989`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0979`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0951`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0816`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0777`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0698`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0676`, n `668`, weak_sample_signal
