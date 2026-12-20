# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T21:37:34.869711+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_index_leads_crypto: score `1.2756` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0014` n `13`; crypto_alt avg `-0.709` n `240`; crypto_major avg `-0.8287` n `8`; equity avg `-0.1487` n `170`; fx avg `-0.002` n `6`; index avg `-0.016` n `27`; metal avg `-0.006` n `21`; unknown avg `1.4963` n `1283`
- 1h: commodity avg `-0.0015` n `13`; crypto_alt avg `-1.2509` n `240`; crypto_major avg `-1.3061` n `8`; equity avg `-0.3014` n `170`; fx avg `-0.012` n `6`; index avg `-0.0305` n `27`; metal avg `-0.0182` n `21`; unknown avg `213.1717` n `1135`
- 4h: commodity avg `-0.059` n `13`; crypto_alt avg `-1.0664` n `240`; crypto_major avg `-0.8493` n `8`; equity avg `-0.0908` n `170`; fx avg `-0.0072` n `6`; index avg `-0.0118` n `27`; metal avg `-0.0043` n `21`; unknown avg `216.0207` n `1113`
- 24h: commodity avg `-0.012` n `13`; crypto_alt avg `-2.0671` n `240`; crypto_major avg `-1.3944` n `8`; equity avg `-0.5174` n `170`; fx avg `-0.0126` n `6`; index avg `-0.0349` n `27`; metal avg `-0.0228` n `21`; unknown avg `0.5024` n `1032`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0853`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0732`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0694`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0682`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0654`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0586`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0568`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0558`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0545`, n `668`, weak_sample_signal
