# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T14:07:33.657055+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.

## Class Returns

- 15m: commodity avg `0.0003` n `13`; crypto_alt avg `0.1745` n `240`; crypto_major avg `0.3157` n `8`; equity avg `0.0465` n `206`; fx avg `0.0` n `6`; index avg `0.0021` n `27`; metal avg `0.0069` n `21`; unknown avg `0.0662` n `1349`
- 1h: commodity avg `0.0014` n `13`; crypto_alt avg `-0.3551` n `240`; crypto_major avg `-0.2964` n `8`; equity avg `-0.0783` n `206`; fx avg `-0.0146` n `6`; index avg `-0.0116` n `27`; metal avg `0.0021` n `21`; unknown avg `1.4864` n `1347`
- 4h: commodity avg `0.0298` n `13`; crypto_alt avg `-0.3439` n `240`; crypto_major avg `-0.0754` n `8`; equity avg `-0.0531` n `206`; fx avg `-0.0033` n `6`; index avg `-0.0073` n `27`; metal avg `0.0098` n `21`; unknown avg `0.3746` n `1331`
- 24h: commodity avg `-0.0251` n `13`; crypto_alt avg `-0.2128` n `240`; crypto_major avg `-0.2021` n `8`; equity avg `0.3914` n `203`; fx avg `-0.0257` n `6`; index avg `0.002` n `27`; metal avg `0.0494` n `21`; unknown avg `153.8564` n `1053`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1148`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0938`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0922`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.09`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0841`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0808`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.08`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0773`, n `668`, weak_sample_signal
