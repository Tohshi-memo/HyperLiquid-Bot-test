# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T08:37:26.567309+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0389` n `13`; crypto_alt avg `0.0965` n `239`; crypto_major avg `0.0497` n `8`; equity avg `0.0544` n `168`; fx avg `0.0031` n `6`; index avg `0.0041` n `27`; metal avg `-0.009` n `21`; unknown avg `0.1231` n `1265`
- 1h: commodity avg `0.0542` n `13`; crypto_alt avg `0.0257` n `239`; crypto_major avg `-0.0562` n `8`; equity avg `-0.0886` n `168`; fx avg `-0.0226` n `6`; index avg `-0.0129` n `27`; metal avg `-0.0928` n `21`; unknown avg `0.034` n `1201`
- 4h: commodity avg `-0.0347` n `13`; crypto_alt avg `-0.1083` n `239`; crypto_major avg `-0.5102` n `8`; equity avg `0.2408` n `168`; fx avg `-0.0274` n `6`; index avg `0.0774` n `27`; metal avg `-0.217` n `21`; unknown avg `0.9031` n `1183`
- 24h: commodity avg `0.1658` n `13`; crypto_alt avg `1.7422` n `239`; crypto_major avg `2.3885` n `8`; equity avg `2.4275` n `168`; fx avg `-0.124` n `6`; index avg `0.3559` n `27`; metal avg `0.0012` n `20`; unknown avg `193.7168` n `936`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.144`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1334`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1158`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1131`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0791`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0756`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.069`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0673`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0672`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0634`, n `668`, weak_sample_signal
