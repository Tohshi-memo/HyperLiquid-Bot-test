# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T02:07:58.927472+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0097` n `13`; crypto_alt avg `0.1864` n `240`; crypto_major avg `0.1472` n `8`; equity avg `-0.0292` n `198`; fx avg `-0.0034` n `6`; index avg `-0.0061` n `27`; metal avg `0.0007` n `21`; unknown avg `0.27` n `1350`
- 1h: commodity avg `-0.0326` n `13`; crypto_alt avg `0.3431` n `240`; crypto_major avg `0.4372` n `8`; equity avg `-0.0185` n `198`; fx avg `-0.0009` n `6`; index avg `0.0012` n `27`; metal avg `-0.0011` n `21`; unknown avg `0.265` n `1348`
- 4h: commodity avg `-0.0288` n `13`; crypto_alt avg `0.7913` n `240`; crypto_major avg `1.3676` n `8`; equity avg `0.1809` n `198`; fx avg `-0.0141` n `6`; index avg `0.0042` n `27`; metal avg `0.0119` n `21`; unknown avg `5.8684` n `1334`
- 24h: commodity avg `-0.5176` n `13`; crypto_alt avg `2.3814` n `240`; crypto_major avg `3.0024` n `8`; equity avg `1.0265` n `197`; fx avg `0.0313` n `6`; index avg `0.0366` n `27`; metal avg `0.2586` n `21`; unknown avg `1.1442` n `1091`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.134`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.128`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1121`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1045`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0855`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0789`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0743`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0725`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0611`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0565`, n `668`, weak_sample_signal
