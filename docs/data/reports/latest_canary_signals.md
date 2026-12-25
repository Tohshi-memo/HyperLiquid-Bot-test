# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T00:07:35.996832+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.6007` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0081` n `13`; crypto_alt avg `-0.2021` n `240`; crypto_major avg `-0.1905` n `8`; equity avg `-0.0237` n `198`; fx avg `0.0008` n `6`; index avg `0.0042` n `27`; metal avg `0.0076` n `21`; unknown avg `0.2181` n `1334`
- 1h: commodity avg `0.0322` n `13`; crypto_alt avg `0.0456` n `240`; crypto_major avg `0.1075` n `8`; equity avg `0.004` n `198`; fx avg `0.0033` n `6`; index avg `-0.0021` n `27`; metal avg `0.0159` n `21`; unknown avg `3.2093` n `1334`
- 4h: commodity avg `0.0078` n `13`; crypto_alt avg `1.2675` n `240`; crypto_major avg `1.6307` n `8`; equity avg `0.3837` n `198`; fx avg `0.0044` n `6`; index avg `0.018` n `27`; metal avg `0.03` n `21`; unknown avg `1.3064` n `1188`
- 24h: commodity avg `-0.4967` n `13`; crypto_alt avg `2.0001` n `240`; crypto_major avg `2.4788` n `8`; equity avg `0.4651` n `197`; fx avg `0.1104` n `6`; index avg `-0.0298` n `27`; metal avg `0.2963` n `21`; unknown avg `1.0139` n `1097`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1324`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1229`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1074`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1006`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0814`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0752`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0722`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0656`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0603`, n `668`, weak_sample_signal
