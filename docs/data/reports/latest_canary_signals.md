# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T02:37:24.325684+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0034` n `13`; crypto_alt avg `-0.2131` n `239`; crypto_major avg `-0.1796` n `8`; equity avg `-0.0675` n `168`; fx avg `-0.0001` n `6`; index avg `-0.003` n `27`; metal avg `-0.0348` n `20`; unknown avg `0.2803` n `1264`
- 1h: commodity avg `0.0049` n `13`; crypto_alt avg `-0.0955` n `239`; crypto_major avg `0.0252` n `8`; equity avg `0.1061` n `168`; fx avg `0.0008` n `6`; index avg `0.0171` n `27`; metal avg `0.0013` n `20`; unknown avg `0.4421` n `1264`
- 4h: commodity avg `-0.063` n `13`; crypto_alt avg `-0.53` n `239`; crypto_major avg `-0.4583` n `8`; equity avg `0.1402` n `168`; fx avg `0.0028` n `6`; index avg `0.0201` n `27`; metal avg `-0.0141` n `20`; unknown avg `1.2033` n `1226`
- 24h: commodity avg `0.0981` n `13`; crypto_alt avg `-3.4618` n `239`; crypto_major avg `-1.6255` n `8`; equity avg `-0.0607` n `168`; fx avg `0.0051` n `6`; index avg `-0.0177` n `27`; metal avg `-0.0326` n `20`; unknown avg `0.9753` n `1063`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.167`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1507`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1334`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1305`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0992`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0986`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0791`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.073`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0667`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0582`, n `668`, weak_sample_signal
