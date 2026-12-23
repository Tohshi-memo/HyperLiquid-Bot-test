# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T20:07:43.720001+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0328` n `13`; crypto_alt avg `0.0071` n `240`; crypto_major avg `-0.0522` n `8`; equity avg `0.0911` n `196`; fx avg `0.0015` n `6`; index avg `0.0093` n `27`; metal avg `0.0058` n `21`; unknown avg `0.3822` n `1334`
- 1h: commodity avg `0.1667` n `13`; crypto_alt avg `0.0335` n `240`; crypto_major avg `-0.1106` n `8`; equity avg `0.1894` n `196`; fx avg `0.0004` n `6`; index avg `0.0209` n `27`; metal avg `0.0095` n `21`; unknown avg `0.7338` n `1336`
- 4h: commodity avg `-0.006` n `13`; crypto_alt avg `0.8891` n `240`; crypto_major avg `1.2584` n `8`; equity avg `1.1711` n `196`; fx avg `-0.0067` n `6`; index avg `0.1038` n `27`; metal avg `0.2982` n `21`; unknown avg `3.4436` n `1330`
- 24h: commodity avg `-0.7789` n `13`; crypto_alt avg `2.3344` n `240`; crypto_major avg `2.3292` n `8`; equity avg `1.6676` n `194`; fx avg `-0.0819` n `6`; index avg `0.1718` n `27`; metal avg `0.3295` n `21`; unknown avg `4.2119` n `1112`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1482`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1015`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.097`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0916`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0907`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0797`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0763`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0751`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0744`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0607`, n `668`, weak_sample_signal
