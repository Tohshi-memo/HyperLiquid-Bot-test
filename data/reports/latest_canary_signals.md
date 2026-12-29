# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T20:52:38.842555+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0437` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0239` n `13`; crypto_alt avg `-0.0431` n `240`; crypto_major avg `0.043` n `8`; equity avg `-0.2629` n `206`; fx avg `0.0011` n `6`; index avg `-0.0191` n `27`; metal avg `0.0026` n `21`; unknown avg `0.8025` n `1486`
- 1h: commodity avg `0.0392` n `13`; crypto_alt avg `0.0978` n `240`; crypto_major avg `0.3336` n `8`; equity avg `-0.0695` n `206`; fx avg `0.0044` n `6`; index avg `-0.0077` n `27`; metal avg `0.0335` n `21`; unknown avg `13.7938` n `1446`
- 4h: commodity avg `-0.2893` n `13`; crypto_alt avg `-0.7865` n `240`; crypto_major avg `-1.1025` n `8`; equity avg `-0.8333` n `206`; fx avg `-0.0368` n `6`; index avg `-0.0588` n `27`; metal avg `-0.1648` n `21`; unknown avg `24.189` n `1336`
- 24h: commodity avg `-0.4029` n `13`; crypto_alt avg `0.1736` n `240`; crypto_major avg `-1.673` n `8`; equity avg `-1.1749` n `206`; fx avg `-0.1967` n `6`; index avg `-0.1045` n `27`; metal avg `-0.2599` n `21`; unknown avg `1.0944` n `1116`

## Correlations

- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1369`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1359`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1202`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1186`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1138`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1014`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0893`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.0868`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0868`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.083`, n `668`, weak_sample_signal
