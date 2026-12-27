# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T16:22:29.360320+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.

## Class Returns

- 15m: commodity avg `0.0171` n `13`; crypto_alt avg `-0.04` n `240`; crypto_major avg `-0.0491` n `8`; equity avg `-0.0215` n `206`; fx avg `-0.0031` n `6`; index avg `-0.0031` n `27`; metal avg `0.0025` n `21`; unknown avg `-0.1354` n `1375`
- 1h: commodity avg `0.0201` n `13`; crypto_alt avg `0.1912` n `240`; crypto_major avg `0.1312` n `8`; equity avg `-0.0298` n `206`; fx avg `0.0013` n `6`; index avg `-0.0027` n `27`; metal avg `0.0355` n `21`; unknown avg `0.8067` n `1331`
- 4h: commodity avg `0.0337` n `13`; crypto_alt avg `0.1417` n `240`; crypto_major avg `0.2441` n `8`; equity avg `0.0343` n `206`; fx avg `-0.0269` n `6`; index avg `0.0009` n `27`; metal avg `0.0488` n `21`; unknown avg `4.5015` n `1329`
- 24h: commodity avg `-0.0303` n `13`; crypto_alt avg `0.3402` n `240`; crypto_major avg `0.2197` n `8`; equity avg `0.3444` n `203`; fx avg `-0.0461` n `6`; index avg `0.0235` n `27`; metal avg `0.0893` n `21`; unknown avg `227.2339` n `1051`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1144`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0987`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0906`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0904`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0893`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0889`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0821`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0821`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0784`, n `668`, weak_sample_signal
