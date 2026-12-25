# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T02:37:33.346081+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.01` n `13`; crypto_alt avg `0.0308` n `240`; crypto_major avg `0.087` n `8`; equity avg `-0.0217` n `198`; fx avg `-0.0044` n `6`; index avg `-0.0017` n `27`; metal avg `-0.0037` n `21`; unknown avg `-0.0184` n `1366`
- 1h: commodity avg `-0.0238` n `13`; crypto_alt avg `0.2078` n `240`; crypto_major avg `0.2671` n `8`; equity avg `-0.1116` n `198`; fx avg `-0.0135` n `6`; index avg `-0.0078` n `27`; metal avg `-0.0015` n `21`; unknown avg `-0.023` n `1346`
- 4h: commodity avg `-0.0519` n `13`; crypto_alt avg `0.07` n `240`; crypto_major avg `0.4414` n `8`; equity avg `-0.0511` n `198`; fx avg `-0.0221` n `6`; index avg `0.0011` n `27`; metal avg `-0.0125` n `21`; unknown avg `1.5084` n `1334`
- 24h: commodity avg `-0.5186` n `13`; crypto_alt avg `2.2988` n `240`; crypto_major avg `2.9166` n `8`; equity avg `0.8637` n `197`; fx avg `0.0333` n `6`; index avg `0.0292` n `27`; metal avg `0.2476` n `21`; unknown avg `5.1181` n `1088`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1346`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1196`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1133`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.098`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0868`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0778`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0718`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0714`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0601`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0584`, n `668`, weak_sample_signal
