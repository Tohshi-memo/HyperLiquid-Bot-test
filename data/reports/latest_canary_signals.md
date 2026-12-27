# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T21:52:53.500995+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.

## Class Returns

- 15m: commodity avg `-0.0038` n `13`; crypto_alt avg `-0.0577` n `240`; crypto_major avg `0.1001` n `8`; equity avg `-0.0061` n `206`; fx avg `-0.0007` n `6`; index avg `0.0116` n `27`; metal avg `0.0008` n `21`; unknown avg `0.3225` n `1371`
- 1h: commodity avg `-0.0112` n `13`; crypto_alt avg `-0.3513` n `240`; crypto_major avg `-0.3784` n `8`; equity avg `0.138` n `206`; fx avg `0.0147` n `6`; index avg `0.0352` n `27`; metal avg `-0.0373` n `21`; unknown avg `1.5842` n `1269`
- 4h: commodity avg `-0.018` n `13`; crypto_alt avg `-0.8597` n `240`; crypto_major avg `-0.6636` n `8`; equity avg `0.0746` n `206`; fx avg `0.0244` n `6`; index avg `0.0415` n `27`; metal avg `-0.0164` n `21`; unknown avg `3.1368` n `1223`
- 24h: commodity avg `-0.0754` n `13`; crypto_alt avg `-0.3176` n `240`; crypto_major avg `0.0866` n `8`; equity avg `0.3285` n `206`; fx avg `-0.0017` n `6`; index avg `0.0526` n `27`; metal avg `0.0746` n `21`; unknown avg `167.0161` n `1035`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1198`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0996`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.099`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0937`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0923`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.092`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0919`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0798`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.076`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0757`, n `668`, weak_sample_signal
