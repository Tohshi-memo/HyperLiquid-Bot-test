# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T17:22:35.118872+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.

## Class Returns

- 15m: commodity avg `0.0132` n `13`; crypto_alt avg `-0.1468` n `240`; crypto_major avg `-0.0884` n `8`; equity avg `-0.0366` n `206`; fx avg `0.0007` n `6`; index avg `-0.0057` n `27`; metal avg `-0.0018` n `21`; unknown avg `3.286` n `1373`
- 1h: commodity avg `-0.0297` n `13`; crypto_alt avg `-0.2935` n `240`; crypto_major avg `-0.1121` n `8`; equity avg `-0.0627` n `206`; fx avg `0.0111` n `6`; index avg `-0.0057` n `27`; metal avg `-0.0152` n `21`; unknown avg `3.3467` n `1333`
- 4h: commodity avg `0.0008` n `13`; crypto_alt avg `-0.2361` n `240`; crypto_major avg `0.008` n `8`; equity avg `-0.0456` n `206`; fx avg `-0.0146` n `6`; index avg `-0.0025` n `27`; metal avg `0.0331` n `21`; unknown avg `3.4585` n `1313`
- 24h: commodity avg `-0.0618` n `13`; crypto_alt avg `0.0297` n `240`; crypto_major avg `0.1145` n `8`; equity avg `0.3189` n `206`; fx avg `-0.0365` n `6`; index avg `0.0172` n `27`; metal avg `0.0773` n `21`; unknown avg `8.6153` n `1041`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1164`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0994`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0961`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0957`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0853`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0851`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0811`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0773`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.077`, n `668`, weak_sample_signal
