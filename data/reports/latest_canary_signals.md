# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T15:22:31.013313+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.

## Class Returns

- 15m: commodity avg `-0.0002` n `13`; crypto_alt avg `0.097` n `240`; crypto_major avg `0.1401` n `8`; equity avg `0.0137` n `206`; fx avg `0.0` n `6`; index avg `0.0008` n `27`; metal avg `0.0046` n `21`; unknown avg `-0.1409` n `1369`
- 1h: commodity avg `-0.0604` n `13`; crypto_alt avg `0.0284` n `240`; crypto_major avg `0.1472` n `8`; equity avg `0.0766` n `206`; fx avg `-0.0057` n `6`; index avg `0.0106` n `27`; metal avg `0.0079` n `21`; unknown avg `0.6352` n `1347`
- 4h: commodity avg `0.0174` n `13`; crypto_alt avg `-0.0771` n `240`; crypto_major avg `0.0511` n `8`; equity avg `0.1984` n `206`; fx avg `-0.0133` n `6`; index avg `0.007` n `27`; metal avg `0.0204` n `21`; unknown avg `1.8982` n `1329`
- 24h: commodity avg `-0.0369` n `13`; crypto_alt avg `-0.1143` n `240`; crypto_major avg `-0.0145` n `8`; equity avg `0.5109` n `203`; fx avg `-0.0435` n `6`; index avg `0.0211` n `27`; metal avg `0.0553` n `21`; unknown avg `155.5504` n `1051`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1142`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0938`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0932`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0905`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0889`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0836`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0832`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0818`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
