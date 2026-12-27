# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T22:22:39.661931+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.

## Class Returns

- 15m: commodity avg `0.0051` n `13`; crypto_alt avg `-0.0947` n `240`; crypto_major avg `-0.0252` n `8`; equity avg `0.0329` n `206`; fx avg `0.0078` n `6`; index avg `0.0025` n `27`; metal avg `0.0023` n `21`; unknown avg `0.137` n `1351`
- 1h: commodity avg `-0.0266` n `13`; crypto_alt avg `0.008` n `240`; crypto_major avg `0.3281` n `8`; equity avg `0.2204` n `206`; fx avg `0.0021` n `6`; index avg `0.0319` n `27`; metal avg `-0.0125` n `21`; unknown avg `0.14` n `1321`
- 4h: commodity avg `-0.0147` n `13`; crypto_alt avg `-1.0057` n `240`; crypto_major avg `-0.7343` n `8`; equity avg `0.0616` n `206`; fx avg `0.0128` n `6`; index avg `0.0332` n `27`; metal avg `-0.0232` n `21`; unknown avg `2.8385` n `1195`
- 24h: commodity avg `-0.0774` n `13`; crypto_alt avg `-0.1028` n `240`; crypto_major avg `0.7301` n `8`; equity avg `0.4004` n `206`; fx avg `-0.0116` n `6`; index avg `0.0549` n `27`; metal avg `0.0866` n `21`; unknown avg `171.1571` n `1013`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1186`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0991`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0986`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0944`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0906`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0876`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.087`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0834`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0795`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0794`, n `668`, weak_sample_signal
