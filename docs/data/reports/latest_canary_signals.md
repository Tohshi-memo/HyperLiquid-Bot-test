# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T04:52:29.388655+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0343` n `13`; crypto_alt avg `-0.0686` n `239`; crypto_major avg `-0.0747` n `8`; equity avg `-0.0305` n `168`; fx avg `0.0003` n `6`; index avg `0.0037` n `27`; metal avg `0.0339` n `21`; unknown avg `1.2152` n `1265`
- 1h: commodity avg `-0.0109` n `13`; crypto_alt avg `-0.2509` n `239`; crypto_major avg `-0.1507` n `8`; equity avg `0.0119` n `168`; fx avg `-0.003` n `6`; index avg `0.0075` n `27`; metal avg `0.0709` n `21`; unknown avg `161.4302` n `1247`
- 4h: commodity avg `0.3201` n `13`; crypto_alt avg `1.6785` n `239`; crypto_major avg `1.6724` n `8`; equity avg `0.5533` n `168`; fx avg `0.0271` n `6`; index avg `0.1157` n `27`; metal avg `0.2648` n `21`; unknown avg `2.3524` n `1241`
- 24h: commodity avg `-0.3038` n `13`; crypto_alt avg `2.5614` n `239`; crypto_major avg `1.6159` n `8`; equity avg `2.1451` n `168`; fx avg `-0.1441` n `6`; index avg `0.2362` n `27`; metal avg `-0.4076` n `21`; unknown avg `53.242` n `1045`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0995`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0783`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.061`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0548`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0518`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0489`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0458`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0431`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0408`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0406`, n `668`, weak_sample_signal
