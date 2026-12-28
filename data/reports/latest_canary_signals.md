# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T14:22:32.198553+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.95` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.1109` n `13`; crypto_alt avg `-0.0761` n `240`; crypto_major avg `-0.3189` n `8`; equity avg `0.0105` n `206`; fx avg `0.0025` n `6`; index avg `0.0069` n `27`; metal avg `0.0279` n `21`; unknown avg `0.7728` n `1376`
- 1h: commodity avg `-0.1779` n `13`; crypto_alt avg `-0.1324` n `240`; crypto_major avg `-0.3533` n `8`; equity avg `0.1328` n `206`; fx avg `-0.0304` n `6`; index avg `0.0178` n `27`; metal avg `0.1544` n `21`; unknown avg `0.8263` n `1350`
- 4h: commodity avg `-0.2689` n `13`; crypto_alt avg `0.0774` n `240`; crypto_major avg `0.0076` n `8`; equity avg `0.241` n `206`; fx avg `-0.0441` n `6`; index avg `0.0238` n `27`; metal avg `0.0431` n `21`; unknown avg `249.5238` n `1264`
- 24h: commodity avg `-0.6365` n `13`; crypto_alt avg `-3.2119` n `240`; crypto_major avg `-2.5631` n `8`; equity avg `-1.9213` n `206`; fx avg `0.1006` n `6`; index avg `-0.1179` n `27`; metal avg `-0.3358` n `21`; unknown avg `315.879` n `991`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1175`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1091`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1041`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0921`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0844`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0837`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0831`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0776`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0674`, n `668`, weak_sample_signal
