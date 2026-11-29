# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T04:52:29.194831+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `74.5` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `0.0065` n `13`; crypto_alt avg `0.0533` n `239`; crypto_major avg `0.0946` n `8`; equity avg `0.0371` n `168`; fx avg `0.0` n `6`; index avg `0.0058` n `27`; metal avg `0.0069` n `20`; unknown avg `1.3341` n `1262`
- 1h: commodity avg `0.0078` n `13`; crypto_alt avg `-0.053` n `239`; crypto_major avg `-0.1078` n `8`; equity avg `-0.0305` n `168`; fx avg `-0.005` n `6`; index avg `-0.0003` n `27`; metal avg `0.0082` n `20`; unknown avg `1.7912` n `1246`
- 4h: commodity avg `-0.0741` n `13`; crypto_alt avg `0.0201` n `239`; crypto_major avg `0.0243` n `8`; equity avg `0.3976` n `168`; fx avg `0.0076` n `6`; index avg `0.0439` n `27`; metal avg `0.0271` n `20`; unknown avg `1.5603` n `1242`
- 24h: commodity avg `0.0965` n `13`; crypto_alt avg `-2.8158` n `239`; crypto_major avg `-1.4117` n `8`; equity avg `0.1811` n `168`; fx avg `-0.0058` n `6`; index avg `0.0153` n `27`; metal avg `0.0306` n `20`; unknown avg `1.2501` n `1057`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1679`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1505`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1374`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1334`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1004`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0981`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0761`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0713`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0663`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0583`, n `668`, weak_sample_signal
