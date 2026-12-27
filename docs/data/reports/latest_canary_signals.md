# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T00:07:30.385939+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0081` n `13`; crypto_alt avg `-0.0687` n `240`; crypto_major avg `0.0249` n `8`; equity avg `0.0103` n `206`; fx avg `-0.043` n `6`; index avg `0.0009` n `27`; metal avg `-0.0137` n `21`; unknown avg `1.2308` n `1339`
- 1h: commodity avg `-0.0342` n `13`; crypto_alt avg `-0.0` n `240`; crypto_major avg `0.0639` n `8`; equity avg `-0.019` n `206`; fx avg `-0.0335` n `6`; index avg `-0.0016` n `27`; metal avg `-0.0184` n `21`; unknown avg `0.6512` n `1341`
- 4h: commodity avg `-0.0683` n `13`; crypto_alt avg `-0.2534` n `240`; crypto_major avg `-0.3067` n `8`; equity avg `0.189` n `206`; fx avg `-0.0326` n `6`; index avg `-0.0045` n `27`; metal avg `-0.0199` n `21`; unknown avg `0.5784` n `1241`
- 24h: commodity avg `-0.0958` n `13`; crypto_alt avg `-1.115` n `240`; crypto_major avg `-1.1372` n `8`; equity avg `0.23` n `203`; fx avg `-0.0172` n `6`; index avg `-0.0154` n `27`; metal avg `-0.0105` n `21`; unknown avg `102.0742` n `1081`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.115`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.098`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.097`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0917`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0842`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0792`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0776`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0759`, n `668`, weak_sample_signal
